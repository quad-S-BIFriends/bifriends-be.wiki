# readOnly 트랜잭션 안에서 save()가 무시되는 버그 (#10)

> `getUserStats()`가 신규 회원의 `user_stats` 행을 생성하려 했지만,  
> readOnly 트랜잭션 안에서 실행돼 INSERT가 조용히 사라지던 잠재 버그.

| | |
|---|---|
| **이슈** | [#10](https://github.com/quad-S-BIFriends/bifriends-be/issues/10) |
| **수정 파일** | `UserStatsService.kt` |
| **구분** | 잠재 장애 (신규 회원 첫 홈 진입 시) |

[[트러블슈팅-및-이슈]] · [[기술적-의사결정]]

---

## 먼저 알아야 할 것

### user_stats 테이블이 뭔가?

```
members 테이블            user_stats 테이블
┌──────────────────┐      ┌──────────────────────────────┐
│ id: 42           │ 1:1  │ member_id: 42                │
│ email: ...       │ ───▶ │ level: 3                     │
│ nickname: 뽀뇨   │      │ available_pool: 15           │
└──────────────────┘      │ total_pool_earned: 40        │
                          │ streak_days: 5               │
                          └──────────────────────────────┘
```

회원 가입 시 `members` 행은 생기지만 `user_stats` 행은 **홈 화면 첫 진입 시** 생성된다.  
`getUserStats()`는 이름만 보면 "조회"처럼 보이지만, 신규 회원에게는 **쓰기도 한다.**

```
getUserStats() 실제 동작:
  1. user_stats에서 해당 회원 조회
  2. 있으면 → 반환 (읽기)
  3. 없으면 → 새 행 INSERT 후 반환 (쓰기) ← 신규 회원은 여기
```

### @Transactional(readOnly=true)가 뭔가?

Spring에서 트랜잭션을 "읽기 전용"으로 선언하는 방법이다.  
DB에서 읽기만 할 메서드에 붙이면, Hibernate가 **"어차피 쓸 게 없으니 flush(DB 반영)를 건너뛰어도 된다"**고 판단해 성능을 최적화한다.

문제는 이 "flush 건너뜀"이 `save()`를 호출해도 INSERT SQL이 실행되지 않는다는 뜻이라는 것이다.

### 트랜잭션 전파(Propagation)가 뭔가?

Spring `@Transactional`의 기본 전파 방식은 `REQUIRED`:  
**"이미 트랜잭션이 있으면 거기 합류(join), 없으면 새로 시작."**

합류하면 **기존 트랜잭션의 readOnly 속성도 그대로 따른다.**

---

## STAR

### Situation

`UserStatsService` 클래스에 `@Transactional(readOnly=true)`가 선언돼 있다.  
`getUserStats()`는 별도 어노테이션이 없어 클래스 레벨 `readOnly=true`를 상속한다.  
내부에서 `getOrCreate()`를 호출하는데, `getOrCreate()`의 `@Transactional(REQUIRED)`는  
이미 실행 중인 readOnly 트랜잭션에 **합류**한다.

```kotlin
@Service
@Transactional(readOnly = true)   // 클래스 전체 기본값
class UserStatsService {

    // 별도 어노테이션 없음 → readOnly=true 상속
    fun getUserStats(memberId: Long): UserStatsResponse {
        val stats = getOrCreate(memberId)   // ← 여기서 문제
        return UserStatsResponse.from(stats)
    }

    @Transactional   // REQUIRED → readOnly 트랜잭션에 합류
    fun getOrCreate(memberId: Long): UserStats {
        return userStatsRepository.findByMemberId(memberId)
            ?: run {
                val member = memberRepository.findById(memberId).orElseThrow()
                userStatsRepository.save(UserStats(member = member))  // ← INSERT 실행 안 됨!
            }
    }
}
```

Hibernate는 readOnly 트랜잭션에서 `FlushMode=MANUAL`을 적용한다.  
`save()`는 영속성 컨텍스트(메모리)에만 등록되고, 트랜잭션 커밋 시 **INSERT SQL이 실행되지 않는다.**

### Task

- 신규 회원 첫 홈 진입 시 `user_stats` 행이 DB에 정상 저장될 것
- `getUserStats()`가 쓰기 가능한 트랜잭션에서 실행될 것

### Action

`getUserStats()`에 `@Transactional` 어노테이션을 명시했다.

```kotlin
// Before
fun getUserStats(memberId: Long): UserStatsResponse {

// After
@Transactional   // 쓰기 가능한 트랜잭션 시작
fun getUserStats(memberId: Long): UserStatsResponse {
```

이제 `getUserStats()`가 readOnly가 아닌 쓰기 가능 트랜잭션으로 시작되고,  
`getOrCreate()`의 `REQUIRED`가 이 트랜잭션에 합류해 `save()` → INSERT가 정상 실행된다.

### Result

신규 회원 첫 홈 진입 시 `user_stats` 행이 DB에 정상 저장된다.  
이후 보상 지급(`earnReward`), 출석 처리(`recordAttendance`)에서 `user_stats`를 정상적으로 찾는다.

---

## 이 버그가 즉시 장애로 이어지지 않은 이유

현재 앱의 정상 흐름:
```
홈 첫 진입 → homeService.getHome() → recordAttendance()
```
`recordAttendance()`는 자체 `@Transactional`(쓰기 가능)을 가지며,  
내부에서 `getOrCreate()`를 호출해 `user_stats`를 정상 생성한다.

즉, 실제 앱에서는 `getUserStats()`가 독립적으로 첫 호출되는 일이 거의 없었다.  
하지만 코드 구조상 `getUserStats()`가 첫 진입점이 될 수 있어 잠재 버그로 존재했다.

---

## 핵심 교훈

> **"이름이 조회처럼 보여도, 실제로는 쓰기를 할 수 있다"** → `readOnly=true` 신중하게.

클래스 레벨 `@Transactional(readOnly=true)`는 실제로 쓰기를 하는 메서드에  
개별 `@Transactional`을 붙이는 걸 강제하는 구조다.  
이를 누락하면 **예외도 발생하지 않고 INSERT가 조용히 사라진다.**

---

## 관련 파일

- `src/main/kotlin/com/bifriends/domain/home/service/UserStatsService.kt`
