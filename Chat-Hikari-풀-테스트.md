# 채팅 AI 호출 구간의 DB 커넥션 점유 — 트랜잭션 분리와 Hikari 풀 비교 테스트

[[채팅-트랜잭션-분리]] · [[트러블슈팅-및-이슈]] · [[기술적-의사결정]]

| | |
|---|---|
| **관련 이슈** | [#5](https://github.com/quad-S-BIFriends/bifriends-be/issues/5), [#7](https://github.com/quad-S-BIFriends/bifriends-be/issues/7) |
| **테스트 코드** | `ChatHikariPoolComparisonTest.kt` (`test/chat` 브랜치) |
| **레포 문서** | `doc/verification/chat-hikari-pool-test.md` |

> 작성일: 2026-11-14 · 대상: `ChatService.sendMessage()` (Leo 채팅)
> 수치는 **H2 + 실험용 풀 크기 5 + AI mock 2초** 조건에서 이전에 직접 측정한 값이다. 이 문서를 쓰는 시점에 다시 실행하지는 않았다. 코드·커밋 이력·테스트 코드는 git에서 다시 확인했다.
> 테스트 코드(`ChatHikariPoolComparisonTest`)는 현재 `main`이 아니라 `test/chat` 브랜치에만 있다.

---

## 1. 배경과 목적

### 1.1 기능 배경

앱의 Leo 채팅은 이렇게 동작한다. 아이가 메시지를 보내면 BE가 DB에 저장하고, AI 서버(`bifriends-ai`)에 HTTP로 중계하고, AI 응답을 다시 DB에 저장해 앱에 돌려준다.

```
Flutter ──▶ BE(ChatService.sendMessage) ──▶ AI 서버 (LLM 호출: 수 초~)
                │ ① 사용자 메시지 저장
                │ ② AI 호출 (대기)
                └ ③ AI 응답 저장
```

### 1.2 이 작업을 한 이유

채팅이 전반적으로 느리게 느껴진다는 반응이 있었다(본인과 팀원). 체감 문제가 **LLM이 원래 느려서인지, 구조나 코드의 문제인지** 구분하고 싶었다. 코드를 보니 구조 문제가 있었다. AI 응답을 기다리는 동안에도 DB 커넥션을 쥐고 있었다.

목적은 세 가지였다.

1. 원인을 코드 구조에서 찾는다 (AI 대기 중 DB 커넥션 점유)
2. 트랜잭션 경계를 바꿔 고친다
3. 고친 효과를 **동시 요청 조건에서 수치로** 확인한다 ("빨라진 것 같다"가 아니라 근거로)

---

## 2. 문제 상황

| 항목 | 내용 |
|---|---|
| 증상 | 동시에 채팅이 늘면 채팅뿐 아니라 **다른 API(홈, 학습 등)도 느려지거나 대기할 수 있는 구조** |
| 원인 | `sendMessage()`가 트랜잭션 안에서 AI HTTP 호출(최대 읽기 타임아웃 3분)을 기다린다. 트랜잭션이 끝날 때까지 **같은 DB 커넥션을 계속 점유**한다 |
| 왜 위험한가 | Hikari 풀은 상한이 있다. 이 프로젝트는 풀 크기를 지정하지 않아 **기본값(10)**이다. 채팅 요청 10개가 AI를 기다리면 풀이 비어 다음 요청은 커넥션을 기다린다 |
| 실제 장애로 이어졌나 | 이 문서에서는 확인하지 않았다. "풀 고갈 위험이 있는 구조"를 찾아 수치로 검증한 것이다 |

> `open-in-view: false` 설정이라 커넥션은 요청 전체가 아니라 **트랜잭션이 시작될 때** 잡힌다. 그래서 문제는 `@Transactional`의 범위였다.

---

## 코드로 보기 — 문제 코드와 수정 코드

### ① 수정 전 (커밋 `2701ab7`의 부모)

```kotlin
@Service
@Transactional(readOnly = true)                       // 클래스 기본값: 읽기 전용
class ChatService( ... ) {

    @Transactional                                    // 메서드 단위로 쓰기 허용 → 이 메서드 전체가 하나의 트랜잭션
    fun sendMessage(memberId: Long, request: ChatMessageRequest): ChatMessageResponse {
        // 1. 세션 조회 or 신규 생성
        val session = chatSessionRepository.findBySessionKey(request.sessionId) ?: run { ... save(ChatSession(...)) }

        // 2. 사용자 메시지 저장
        chatMessageRepository.save(ChatMessage(session = session, memberId = memberId, role = MessageRole.USER, content = request.message))

        // 3. AI 호출  ← 이 시간 동안 DB 커넥션을 계속 잡고 있음 (최대 3분)
        val aiResponse = aiChatClient.sendChat(AiChatRequest( ... ))

        // 4. 어시스턴트 메시지 저장
        aiResponse.reply?.let { chatMessageRepository.save(ChatMessage(session = session, ..., role = MessageRole.ASSISTANT, content = it)) }
        ...
    }
}
```

```
[커넥션 점유 시간]  획득 ─ user INSERT ─ ─ ─ AI 대기(수 초~) ─ ─ ─ assistant INSERT ─ 반환
                    └────────────────── 전체 구간 동안 커넥션 1개 점유 ──────────────────┘
```

### ② 1차 수정 (커밋 `2701ab7`, 2026-06-25) — 저장 전용 서비스 분리

```kotlin
// 새 파일: ChatMessageWriteService — DB 저장만 담당하는 짧은 트랜잭션
@Service
class ChatMessageWriteService( ... ) {
    @Transactional fun saveUserMessage(memberId: Long, sessionKey: String, content: String) { ... }
    @Transactional fun saveAssistantMessage(memberId: Long, sessionKey: String, content: String) { ... }
}

// ChatService.sendMessage — 오케스트레이션만 수행
fun sendMessage(memberId: Long, request: ChatMessageRequest): ChatMessageResponse {   // 어노테이션 없음!
    chatMessageWriteService.saveUserMessage(...)          // 짧은 트랜잭션 → 커밋 → 커넥션 반환
    val aiResponse = aiChatClient.sendChat(...)           // 트랜잭션 밖에서 AI 대기
    aiResponse.reply?.let { chatMessageWriteService.saveAssistantMessage(...) }
    ...
}
```

### ③ 1차 수정이 만든 회귀 → 2차 수정 (커밋 `961c7ac`, 2026-06-26)

1차 수정에서 `sendMessage`의 `@Transactional`을 지웠더니, **클래스 기본값 `readOnly = true`를 그대로 상속**했다. 그러자 `ChatMessageWriteService`의 `@Transactional`(기본 `REQUIRED`)이 그 **읽기 전용 트랜잭션에 합류**해 INSERT가 실패했다 (위키에는 "톡톡 전면 장애"로 기록, 이슈 #7).

```kotlin
// 최종 코드 (현재 main)
// 클래스 기본 readOnly=true 트랜잭션에 묶이면 WriteService INSERT가 실패한다.
@Transactional(propagation = Propagation.NOT_SUPPORTED)      // ← 이 한 줄 추가
fun sendMessage(memberId: Long, request: ChatMessageRequest): ChatMessageResponse {
    chatMessageWriteService.saveUserMessage(memberId, request.sessionId, request.message)
    val aiResponse = aiChatClient.sendChat(AiChatRequest( ... ))     // 트랜잭션 없음
    aiResponse.reply?.let { chatMessageWriteService.saveAssistantMessage(memberId, request.sessionId, it) }
    return ChatMessageResponse( ... )
}
```

`NOT_SUPPORTED`는 "기존 트랜잭션이 있으면 잠시 빠져나오고, 이 메서드는 트랜잭션 없이 실행한다"는 뜻이다. 그래서 `sendMessage`는 읽기 전용 트랜잭션을 상속하지 않고, 저장은 각 저장 메서드의 **쓰기 가능한 짧은 트랜잭션**에서만 일어난다.

```
[수정 후 커넥션 점유]  [획득─user INSERT─반환]   AI 대기 (커넥션 없음)   [획득─assistant INSERT─반환]
```

### ④ 동작이 바뀐 점 (의도된 트레이드오프)

| 상황 | 수정 전 | 수정 후 |
|---|---|---|
| AI 호출이 실패 | 트랜잭션 롤백 → **사용자 메시지도 사라짐** | 사용자 메시지는 이미 커밋되어 **DB에 남음** |

(2701ab7 커밋 메시지에 "동작 차이(의도)"로 기록됨.) 아이가 보낸 말이 남아 있는 편이 자연스럽다고 판단했다.

### ⑤ 수정 전 패턴을 재현한 테스트용 코드 — `LegacyChatTransactionSimulator`

실제 옛 `ChatService`를 되살린 게 아니라, **같은 구조를 흉내 낸 테스트 전용 코드**다.

```kotlin
@Transactional
fun sendMessageHoldingConnection(memberId: Long, sessionKey: String, message: String, aiDelayMs: Long, aiReply: String) {
    val session = resolveSession(memberId, sessionKey)
    chatMessageRepository.save(ChatMessage(session = session, memberId = memberId, role = MessageRole.USER, content = message))
    Thread.sleep(aiDelayMs)                                  // AI 대기를 sleep으로 대체 (트랜잭션 안)
    chatMessageRepository.save(ChatMessage(session = session, memberId = memberId, role = MessageRole.ASSISTANT, content = aiReply))
}
```

### 면접에서 코드를 따라가며 설명하는 순서

1. "원래 `sendMessage`는 하나의 `@Transactional` 안에서 저장 → AI 호출 → 저장을 했습니다(①)."
2. "트랜잭션이 끝날 때까지 DB 커넥션 1개를 점유하니, AI를 기다리는 수 초 동안 풀이 줄어듭니다."
3. "그래서 저장만 하는 짧은 서비스를 분리하고 AI 호출은 트랜잭션 밖에 뒀습니다(②)."
4. "그런데 `sendMessage`의 `@Transactional`을 지우자 클래스 기본값(`readOnly=true`)을 상속해 저장이 실패하는 회귀가 생겼고, `NOT_SUPPORTED`로 해결했습니다(③). 두 번에 걸쳐 고친 겁니다."
5. "효과는 풀 크기를 5로 줄이고 동시 12건을 보내는 테스트로 비교했습니다(⑤)."

---

## 3. 원인 분석

1. `@Transactional` 범위가 `sendMessage` 전체였다.
2. Spring은 `@Transactional`이 시작될 때 풀에서 커넥션 1개를 빌려 트랜잭션이 끝날 때까지 쥔다.
3. AI 호출은 외부 HTTP이고 읽기 타임아웃이 3분이다(`AiClientConfig`: 연결 15초, 읽기 3분). 이 시간 동안 DB는 쓰지도 않는데 커넥션만 점유한다.
4. 풀은 기본값 10이라(지정하지 않음), 동시에 AI를 기다리는 채팅이 풀 크기에 도달하면 이후 요청(채팅 외 API 포함)이 커넥션을 기다린다.

**실제 AI 응답 시간이 얼마인지는 이 문서에서 측정하지 않았다.** 그래서 테스트는 "AI가 2초 걸린다고 가정"한 실험이다.

---

## 4. 테스트 설계

### 4.1 무엇을 보려고 했나

"수정 후 채팅이 **더 빨라졌나**"가 아니라 **"AI를 기다리는 동안 다른 요청이 DB를 못 쓰고 줄 서는 일이 사라졌나"**를 보려 했다. 단일 요청의 AI 대기 시간(2초)은 수정 전후로 똑같다. 달라지는 것은 DB 커넥션을 쥐고 있는 시간이다.

### 4.2 설계 결정

| 결정 | 이유 |
|---|---|
| 풀 크기를 5로 줄인다 | 운영값이 아니라 **문제가 눈에 보이도록 만든 실험 설계**다. 풀이 10이면 더 많은 동시 요청이 있어야 같은 현상이 보인다 |
| 동시 요청 12건 | 풀(5)보다 많아야 대기가 생긴다 |
| AI는 mock으로 2초 지연 | 네트워크·AI 서버 없이 "대기 시간"만 재현해 변수를 줄인다 |
| `ChatService`를 직접 호출 (HTTP·JWT 제외) | 병목이 DB 커넥션 점유 시간이라, 컨트롤러·JWT는 저장·트랜잭션 경계와 무관하다 |
| 수정 전은 `LegacyChatTransactionSimulator`로 재현 | 옛 코드를 되돌리지 않고도 같은 조건에서 두 패턴을 나란히 비교하려고 |
| **DB 프로브**를 따로 둔다 | 부하 중 50ms마다 `SELECT 1`을 날려, **"다른 API가 DB를 쓰려 할 때 얼마나 기다리는가"**를 잰다. 채팅 처리 시간만 보면 장애 전파를 증명할 수 없다 |
| `threadsAwaitingConnection`을 20ms마다 샘플링 | 풀이 고갈되어 줄 선 스레드 수를 직접 본다 |

### 4.3 판정 기준 (테스트 단언)

- 수정 후의 `max threadsAwaiting`이 수정 전보다 **작아야 한다**
- 수정 후의 `DB 프로브 최대 지연`이 수정 전보다 **짧아야 한다**
- 성공/실패 건수는 둘 다 12/0 (기능은 같아야 한다)

---

## 5. 테스트 환경

| 항목 | 값 |
|---|---|
| DB | **H2 인메모리 (PostgreSQL 호환 모드)** — PostgreSQL이 아니다 |
| 커넥션 풀 | HikariCP `maximum-pool-size: 5`, `minimum-idle: 5`, `connection-timeout: 5000ms` |
| 동시 요청 | 12건 (고정 스레드 풀 12) |
| AI | `@MockBean AiChatClient`, 호출마다 `Thread.sleep(2000ms)` |
| 보조 지표 | 풀 `threadsAwaitingConnection` 20ms 샘플링, DB 프로브(`SELECT 1`) 50ms 간격 |
| 앱 | Kotlin 2.1.10, Spring Boot 3.4.4, 프로파일 `chat-pool-test` (`application-chat-pool-test.yml`) |
| 검증 범위 | `ChatService` + JPA 저장, 풀 대기, 부하 중 DB 지연 |
| 검증하지 않은 범위 | HTTP 컨트롤러/JWT, 실제 AI 서버 응답 시간, PostgreSQL, 여러 번 반복한 통계, E2E |

### 운영과의 차이

| 항목 | 운영 | 이 테스트 |
|---|---|---|
| DB | PostgreSQL 17 | H2 |
| 풀 상한 | 기본값 10 (지정 안 함) | 5 (실험용) |
| AI | `bifriends-ai` HTTP | mock 2초 |

"AI 대기 중 커넥션 점유"라는 메커니즘은 같고, 풀 크기와 AI 시간이 다르다.

### 실행 방법 (`test/chat` 브랜치)

```bash
./gradlew test --tests "com.bifriends.domain.chat.ChatHikariPoolComparisonTest" -i
```

콘솔에 `[STAR]` 블록으로 결과가 출력된다.

---

## 6. 테스트 구성

| 파일 | 역할 |
|---|---|
| `ChatHikariPoolComparisonTest.kt` | LEGACY와 FIXED를 같은 조건으로 순서대로 실행하고 비교·단언 |
| `LegacyChatTransactionSimulator.kt` | 수정 전 패턴(트랜잭션 안에서 AI 대기) 재현 |
| `application-chat-pool-test.yml` | H2, 풀 5, 보안 비활성 |

두 시나리오를 같은 함수(`runScenario`)로 돌려, 풀 샘플링·프로브·12스레드 실행 방식이 같다.

---

## 7. 결과

| 지표 | 수정 전 (LEGACY) | 수정 후 (FIXED) |
|---|---|---|
| 성공 / 실패 | 12 / 0 | 12 / 0 |
| 최대 커넥션 대기 스레드 | **8** | **0** |
| 채팅 12건 처리 총 소요 | 약 6.2초 | 약 2.0초 |
| DB 프로브 최대 지연 | 약 4.2초 | 0ms |

### 숫자가 말이 되는지 점검

- **6.2초:** 풀 5개에 요청 12건이 각각 커넥션을 2초 쥐면 `12 ÷ 5 = 2.4`라 3번에 나눠 처리된다 → 약 `3 x 2초 = 6초`. 측정값 6.2초와 일치한다.
- **2.0초:** 수정 후에는 AI 대기(2초)를 모두 동시에 하고, 저장 구간만 짧게 커넥션을 쓴다 → 약 2초. 일치한다.
- **대기 스레드 8:** 풀 5개를 12건이 두고 다툴 때 `12 - 5 = 7`이 대기하는데, DB 프로브 스레드도 커넥션을 기다리므로 `7 + 1 = 8`로 보인다. 이것은 **산술적 해석**이고, 어떤 스레드가 대기했는지 직접 확인하지는 않았다.

### 해석할 때 주의

- 개선된 것은 **단일 채팅의 응답 시간이 아니라** "AI를 기다리는 동안 DB 커넥션을 쥐지 않아 동시 처리와 다른 API가 막히지 않는 것"이다. 한 요청의 AI 대기 2초는 그대로다.
- 6.2초에서 2.0초는 **12건을 동시에 처리하는 총 시간**이다.

---

## 8. 해설

### 8.1 이 사례가 보여 주는 것

- **외부 I/O는 트랜잭션 밖에 둔다.** 트랜잭션은 DB 작업만 감싸고, 기다림은 밖에서 한다.
- **고치다 회귀를 만들 수 있다.** 1차 수정에서 `@Transactional`을 지우자 클래스 기본값 `readOnly=true`를 상속해 저장이 실패했다. 트랜잭션 속성은 "어노테이션이 있는 곳"뿐 아니라 "없는 곳"에서도 결정된다.
- **효과를 증명하는 지표를 따로 설계한다.** 채팅 총 소요 시간만 봤다면 "다른 요청이 막히지 않는다"는 것을 보이지 못한다. DB 프로브가 그 역할을 한다.

### 8.2 면접 예상 질문과 답변

**Q. 왜 AI 호출을 트랜잭션 밖으로 뺐나요?**
트랜잭션은 끝날 때까지 DB 커넥션을 쥔다. AI는 수 초에서 최대 3분까지 기다릴 수 있는데 그동안 DB는 아무 일도 하지 않는다. 풀은 상한이 있어서 동시 채팅이 늘면 다른 API가 커넥션을 못 받을 수 있다.

**Q. 효과를 어떻게 확인했나요?**
풀을 5로 줄이고 동시 12건을 보내, 수정 전 패턴과 수정 후 코드를 같은 조건에서 비교했다. 커넥션 대기 스레드가 8에서 0, 12건 처리 시간이 약 6.2초에서 약 2.0초가 됐다. 부하 중 `SELECT 1`을 날려 다른 요청의 대기도 확인했다.

**Q. 풀 5는 너무 인위적이지 않나요?**
맞다. 운영값은 기본 10이고 5는 현상을 크게 보이게 한 실험 설계다. 풀이 크면 더 많은 동시 요청에서 같은 현상이 나타날 뿐 메커니즘은 같다. 이 점을 문서에 명시했다.

**Q. 고치다가 문제가 생기지 않았나요?**
1차 수정에서 `@Transactional`을 지웠더니 클래스 기본값 `readOnly=true`를 상속해 저장이 실패했다(이슈 #7). 다음 날 `NOT_SUPPORTED`를 붙여 해결했다.

**Q. 이제 문제가 없나요?**
DB 커넥션 점유는 풀렸지만 **요청을 처리하는 서블릿 스레드는 여전히 AI 응답을 기다린다.** AI가 느려지거나 멈추면 스레드가 쌓일 수 있다. 서킷 브레이커·벌크헤드·읽기 타임아웃 단축 같은 방어는 아직 없다.

**Q. AI가 실패하면?**
수정 후에는 사용자 메시지가 DB에 남는다. 예외는 호출자에게 전파된다(`AiChatClient`는 예외를 삼키지 않는다). AI 연동이 꺼져 있으면(`AI_SERVICE_ENABLED=false`) `reply: null`을 반환한다.

---

## 9. 한계와 향후 과제

| 항목 | 내용 |
|---|---|
| 재현 환경 | H2, 풀 5, AI mock이다. PostgreSQL과 실제 AI 지연에서의 수치는 측정하지 않았다 |
| 수정 전 코드 | 옛 `ChatService`를 직접 실행한 것이 아니라 시뮬레이터로 같은 구조를 재현했다 |
| 반복 | 이 문서의 수치는 1회 실행값이다. 평균이나 분포는 없다 |
| 재실행 | 이 문서를 쓰는 시점에 다시 실행하지 않았다 (이전 측정값을 사용) |
| 코드 위치 | 테스트가 `test/chat` 브랜치에만 있고 `main`에는 없다 |
| 서블릿 스레드 | AI 대기 중 요청 스레드는 여전히 점유된다. 최대 3분 읽기 타임아웃이 길다 |
| 장애 격리 | 서킷 브레이커, 벌크헤드, 재시도, Rate Limiter가 없다 |
| 풀 설정 | `maximum-pool-size`를 명시하지 않고 기본값에 의존한다 |
| 후속 | 실제 PostgreSQL과 AI 응답 시간으로 재측정, 타임아웃 단축, 서킷 브레이커 도입, 풀 크기 명시와 모니터링 |

## 10. 관련 파일

- `src/main/kotlin/com/bifriends/domain/chat/service/ChatService.kt`, `ChatMessageWriteService.kt`
- `src/main/kotlin/com/bifriends/infrastructure/ai/AiClientConfig.kt`, `AiChatClient.kt`
- `test/chat` 브랜치: `ChatHikariPoolComparisonTest.kt`, `LegacyChatTransactionSimulator.kt`, `application-chat-pool-test.yml`, `doc/chat/hikari_pool_test.md`
- 커밋: `2701ab7`(1차), `961c7ac`(2차), `4b08bd3`·`c4ae818`(테스트)
- 위키: `채팅-트랜잭션-분리`, `Chat-Hikari-풀-테스트`
