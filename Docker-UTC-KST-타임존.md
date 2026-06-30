# Docker 컨테이너 UTC 타임존 — KST 날짜 집계 오류 (#13)

> Docker 컨테이너는 기본적으로 UTC로 실행된다.  
> `LocalDateTime.now()`가 UTC 시각을 저장해, KST 기준 날짜 집계에서  
> 최대 9시간 오차가 발생할 수 있던 버그.

| | |
|---|---|
| **이슈** | [#13](https://github.com/quad-S-BIFriends/bifriends-be/issues/13) |
| **수정 파일** | `LearningAttempt.kt`, `LearningAttemptService.kt`, `Todo.kt`, `Member.kt` |
| **구분** | 잠재 데이터 오류 (날짜 경계 근처) |

[[트러블슈팅-및-이슈]] · [[기술적-의사결정]]

---

## 먼저 알아야 할 것

### KST와 UTC의 차이

- **UTC**: 세계 표준시 (영국 그리니치 기준)
- **KST**: 한국 표준시 = UTC + 9시간

```
KST 월요일 00:00  =  UTC 일요일 15:00
KST 월요일 08:59  =  UTC 일요일 23:59
KST 월요일 09:00  =  UTC 월요일 00:00
```

즉, KST 자정 직후(00:00 ~ 08:59)에 발생한 이벤트는  
UTC 기준으로는 **전날**에 해당한다.

### Docker 컨테이너와 타임존

Docker 컨테이너는 특별한 설정이 없으면 **UTC로 실행**된다.  
JVM도 마찬가지로 OS의 기본 타임존을 따른다.  
이 프로젝트의 `docker-compose.yml`에 `TZ` 환경변수가 없었으므로  
운영 서버의 JVM은 UTC 타임존으로 동작했다.

```yaml
# docker-compose.yml (수정 전)
services:
  app:
    environment:
      DB_HOST: db
      # TZ: Asia/Seoul   ← 없음
```

### 어떤 필드가 문제인가?

단순히 "생성 시각"을 기록하는 `createdAt`, `updatedAt`은 날짜 집계에 쓰이지 않아 큰 문제가 없다.  
하지만 아래 필드들은 **날짜 범위 쿼리**에 사용되므로 KST 기준이어야 한다.

| 필드 | 테이블 | 쓰이는 곳 |
|------|--------|-----------|
| `solvedAt` | `learning_attempt` | 주간 리포트 학습 현황 집계 |
| `completedAt` | `todos` | 할 일 완료 이력 |
| `lastLoginAt` | `members` | 출석 연속(streak) 계산 |

---

## STAR

### Situation

아래 필드들이 `LocalDateTime.now()` — KST 지정 없이 — 저장되고 있었다.

```kotlin
// LearningAttempt.kt (수정 전)
fun markSolved(hintsUsed: Int) {
    this.solved = true
    this.hintsUsed = hintsUsed
    this.solvedAt = LocalDateTime.now()   // ← UTC 저장
    this.updatedAt = LocalDateTime.now()
}

// Member.kt (수정 전)
fun updateLastLogin() {
    this.lastLoginAt = LocalDateTime.now()   // ← UTC 저장
}
```

이 값들을 KST 날짜 기준으로 조회하면 오차가 생긴다.

**예시 1 — 출석 streak 오류:**
```
KST 월요일 00:30에 앱 접속
→ lastLoginAt: UTC 일요일 15:30 저장
→ streak 계산: "lastLoginAt이 일요일인데 오늘(월요일)이랑 다르다 → streak 초기화"
실제로는 연속 출석인데 streak이 끊기는 버그
```

**예시 2 — 주간 리포트 날짜 오류:**
```
KST 월요일 00:30에 문제 풀기
→ solvedAt: UTC 일요일 15:30 저장
→ 주간 리포트: "지난 주 학습"으로 집계 → 틀린 주에 합산
```

### Task

- `solvedAt`, `completedAt`, `lastLoginAt`이 KST 기준 시각으로 저장될 것
- 날짜 경계(자정 ± 9시간)에서도 올바른 날짜로 집계될 것

### Action

집계·계산에 쓰이는 비즈니스 로직 필드에만 `ZoneId.of("Asia/Seoul")`을 명시했다.  
(감사용 `createdAt`, `updatedAt`은 날짜 집계에 쓰이지 않으므로 이번에 수정하지 않음)

```kotlin
// LearningAttempt.kt (수정 후)
fun markSolved(hintsUsed: Int) {
    this.solved = true
    this.hintsUsed = hintsUsed
    this.solvedAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))   // KST 명시
    this.updatedAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))
}

// LearningAttemptService.kt (수정 후)
solvedAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))

// Todo.kt (수정 후)
fun complete() {
    status = TodoStatus.COMPLETED
    completedAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))   // KST 명시
    updatedAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))
}

// Member.kt (수정 후)
fun updateLastLogin() {
    this.lastLoginAt = LocalDateTime.now(ZoneId.of("Asia/Seoul"))   // KST 명시
}
```

### Result

KST 자정(00:00 ~ 08:59) 사이에 발생하는 이벤트도 올바른 날짜로 저장된다.  
출석 streak 계산과 주간 리포트 학습 집계가 KST 기준으로 정확해진다.

---

## 왜 docker-compose.yml의 TZ를 설정하지 않았는가?

`TZ: Asia/Seoul`을 추가하면 `LocalDateTime.now()` 자체가 KST를 반환하므로  
코드에서 `ZoneId`를 쓰지 않아도 된다.

하지만 **코드에 명시하는 방식을 선택**했다:

| 방식 | 장점 | 단점 |
|------|------|------|
| `docker-compose.yml`에 `TZ: Asia/Seoul` | 코드 수정 불필요 | 환경에 의존 — 다른 서버에서 실행 시 버그 재발 |
| 코드에 `ZoneId.of("Asia/Seoul")` | 환경 독립적, 의도가 코드에 드러남 | 모든 곳에 명시해야 함 |

코드만 보고 KST 의도가 드러나야 하고, 어떤 환경에서 실행해도 동일하게 동작해야 한다.  
이 프로젝트의 `CLAUDE.md`에도 "날짜/시간 계산 시 `ZoneId.of("Asia/Seoul")` 항상 명시" 규칙이 있다.

---

## 관련 파일

- `src/main/kotlin/com/bifriends/domain/learning/model/LearningAttempt.kt`
- `src/main/kotlin/com/bifriends/domain/learning/service/LearningAttemptService.kt`
- `src/main/kotlin/com/bifriends/domain/home/model/Todo.kt`
- `src/main/kotlin/com/bifriends/domain/member/model/Member.kt`
