# 회원 가입 성공인데 클라이언트에 500이 반환되는 버그 (#12)

> `AFTER_COMMIT` 리스너에서 예외가 터지면 회원은 DB에 저장됐지만  
> 클라이언트는 실패로 인식해 재시도 → "이미 가입된 계정" 에러가 발생하던 버그.

| | |
|---|---|
| **이슈** | [#12](https://github.com/quad-S-BIFriends/bifriends-be/issues/12) |
| **수정 파일** | `MemberRegistrationEventListener.kt` |
| **구분** | 잠재 장애 (UX 최악) |

[[트러블슈팅-및-이슈]] · [[도메인-이벤트-설계]]

> 후속: 이 `try/catch`는 **예외가 나는 경로**를 막는다. 예외 없이 저장이 사라지는 별개 문제(`REQUIRED` 전파)는 이후 통합 테스트에서 발견했다 → [[회원가입-할-일-유실-테스트]]

---

## 먼저 알아야 할 것

### 왜 회원 가입 시 할 일을 생성하는가?

앱 첫 화면에 오늘의 할 일 목록이 보여야 한다.  
할 일은 매일 자정 스케줄러가 생성하지만, **가입 당일은 자정이 이미 지난 상태**라  
스케줄러가 당일 할 일을 만들어주지 않는다.

그래서 회원 가입 시 당일 할 일 3개를 자동 생성하도록 설계했다.

```
회원 가입 완료
  → MemberRegisteredEvent 발행
  → [AFTER_COMMIT] MemberRegistrationEventListener
  → generateDailyTodos()   ← 가입 당일 할 일 3개 자동 생성
```

### AFTER_COMMIT이 뭔가?

Spring의 `@TransactionalEventListener(phase = AFTER_COMMIT)`은  
**트랜잭션이 완전히 커밋된 이후에 리스너를 실행**하는 방식이다.

왜 AFTER_COMMIT을 쓰는가?  
할 일 생성을 회원 가입 트랜잭션 **안**에서 하면 두 작업이 묶인다.  
할 일 생성 실패 → 회원 가입 롤백이라는 원치 않는 상황이 생긴다.  
AFTER_COMMIT을 쓰면 회원 가입은 독립적으로 완료되고, 할 일 생성은 부가 작업이 된다.

---

## STAR

### Situation

AFTER_COMMIT은 커밋 이후에 실행되지만, Spring은 여전히  
**같은 HTTP 요청 스레드**에서 리스너를 실행한다.

```
클라이언트              서버
    │
    │  POST /api/v1/auth/register
    │ ──────────────────────────────▶
    │                                1. memberRepository.save() 
    │                                2. publishEvent(MemberRegisteredEvent)
    │                                3. 커밋 완료 ✅ (회원 DB에 저장됨)
    │                                4. [AFTER_COMMIT] onMemberRegistered() 실행
    │                                5.   generateDailyTodos() ← 예외 발생!
    │                                6. Spring: 예외를 DispatcherServlet까지 전파
    │  ◀──────────────────────────────
    │  500 Internal Server Error ← 회원은 저장됐는데 500을 받음
```

```kotlin
// 수정 전
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
fun onMemberRegistered(event: MemberRegisteredEvent) {
    val today = LocalDate.now(ZoneId.of("Asia/Seoul"))
    todoService.generateDailyTodos(event.member, today)  // 예외 터지면?
}
```

### Task

- 할 일 생성 실패가 가입 API 응답(200)에 영향을 주지 않을 것
- 실패 시 로그로 추적 가능할 것

### Action

`try-catch`로 감싸 예외가 HTTP 응답으로 올라가지 않도록 격리했다.

```kotlin
// 수정 후
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
fun onMemberRegistered(event: MemberRegisteredEvent) {
    try {
        val today = LocalDate.now(ZoneId.of("Asia/Seoul"))
        todoService.generateDailyTodos(event.member, today)
    } catch (e: Exception) {
        log.error("[MemberRegistration] 할 일 생성 실패 — memberId={}", event.member.id, e)
        // 예외를 삼킴 → HTTP 응답에 영향 없음
    }
}
```

### Result

```
수정 후 흐름:
  4. [AFTER_COMMIT] onMemberRegistered() 실행
  5.   generateDailyTodos() ← 예외 발생!
  6.   catch → 로그 기록, 예외 전파 안 함
  7. 클라이언트에게 200 OK 반환 ✅
```

---

## "예외를 삼키는 건 나쁜 습관 아닌가?"

일반적으로 예외를 catch하고 무시하는 것은 위험하다.  
하지만 이 경우는 다르다:

| 기준 | 이 케이스 |
|------|-----------|
| 핵심 작업이 실패했는가? | ❌ 핵심(회원 저장)은 이미 성공했다 |
| 실패를 알 수 있는가? | ✅ 로그에 남아 운영자가 확인 가능 |
| 클라이언트가 할 수 있는 게 있는가? | ❌ 재시도해도 "이미 가입된 계정" 에러만 발생 |
| 부가 작업인가? | ✅ 당일 할 일 생성은 가입의 부가 작업 |

**예외를 전파하면**: 부가 작업 실패 때문에 핵심 작업이 실패로 보이는 더 나쁜 상황  
**예외를 삼키면**: 핵심 작업(가입) 성공 + 부가 작업 실패를 로그로 추적

---

## 발생 시 최악의 UX 시나리오

```
1회차: 가입 요청 → 회원 DB 저장 성공 → 할 일 생성 실패 → 500 응답
       클라이언트: "가입 실패, 다시 시도하세요" 표시

2회차: 재시도 → 이미 가입된 이메일 → 409/400 응답
       클라이언트: "이미 가입된 계정입니다"

사용자: "방금 가입 실패했는데 이미 가입된 계정이라고??"
```

---

## 관련 파일

- `src/main/kotlin/com/bifriends/domain/home/service/MemberRegistrationEventListener.kt`
- `src/main/kotlin/com/bifriends/domain/home/service/TodoService.kt` — `generateDailyTodos()`
