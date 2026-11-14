# DB 설계 — ER 구조와 설계 결정

[[기술적-의사결정]] · [[PostgreSQL-선택]] · [[DB-이원화-Firestore]] · [[인덱스-EXPLAIN-검증]]

> PostgreSQL 19개 테이블(엔티티 17 + 컬렉션 보조 2)과 Firestore 1종 컬렉션이다. 스키마는 `V1__init_schema.sql` 기준이다.

---

## 1. ER 다이어그램

```mermaid
erDiagram
    members ||--o| user_stats : "1:1"
    members ||--o{ todos : has
    members ||--o{ reward_history : has
    members ||--o{ chat_sessions : has
    chat_sessions ||--o{ chat_messages : contains
    members ||--o{ user_math_progress : tracks
    math_step ||--o{ user_math_progress : for_step
    user_math_progress ||--o{ user_math_progress_cycles : cycles
    members ||--o{ user_korean_progress : tracks
    korean_step ||--o{ user_korean_progress : for_step
    user_korean_progress ||--o{ user_korean_progress_cycles : cycles
    members ||--o{ learning_attempt : attempts
    members ||--o{ member_interests : interests
    members ||--o{ member_items : onboarding_gift
    members ||--o{ member_shop_items : purchased
    shop_items ||--o{ member_shop_items : catalog
    members ||--o{ weekly_report : growth
    members ||--o{ weekly_safety_report : safety

    members { bigint id PK string email UK string provider_id UK int grade }
    user_stats { bigint member_id FK int level int total_pool_earned int available_pool int streak_days }
    todos { bigint member_id FK date assigned_date string type string status string source }
    reward_history { bigint member_id FK string source int amount }
    chat_sessions { string session_key UK bigint member_id FK string status }
    chat_messages { bigint session_id FK bigint member_id string role text content }
    weekly_report { bigint member_id FK date week_start text sections_json }
    weekly_safety_report { bigint member_id FK date week_start string safety_signal int score }
```

Firestore: `users/{memberId}/mindSessions/{setId}`, `users/{memberId}.learnedExpressions`(배열)

## 2. 테이블 그룹

| 그룹 | 테이블 | 설명 |
|---|---|---|
| 회원 | `members`, `member_interests`, `member_items` | 계정, 관심사, 온보딩 선물 |
| 홈·보상 | `user_stats`, `todos`, `reward_history` | 레벨·풀·연속 출석, 오늘의 할 일, 보상 이력 |
| 상점 | `shop_items`, `member_shop_items` | 카탈로그와 구매 내역 |
| 학습 | `math_step`, `korean_step`, `user_*_progress`(+`_cycles`), `learning_attempt` | 학년·단계별 콘텐츠, 진행률, 문제 시도 |
| 채팅 | `chat_sessions`, `chat_messages` | Leo 대화 세션과 메시지 |
| 리포트 | `weekly_report`, `weekly_safety_report` | AI가 만든 주간 리포트와 안전 신호 |

## 3. 설계 결정

### ① 누적 포인트와 사용 가능 포인트를 분리했다

`user_stats`의 `total_pool_earned`(누적, 감소 없음, 레벨 계산용)와 `available_pool`(상점 소비로 차감)을 분리했다. 한 컬럼이면 상점에서 쓰고 나서 레벨이 내려가는 이상한 일이 생긴다. 레벨은 학습의 기록이기 때문이다. 보상 지급 이력(`reward_history`)은 수정 없이 추가만 하는 로그로 설계했다. → [[보상-레벨-시스템]]

### ② 비즈니스 규칙을 복합 UNIQUE로 DB에 둔다

| 제약 | 보장하는 규칙 |
|---|---|
| `UNIQUE (member_id, week_start)` (weekly_report) | 한 아동은 한 주에 리포트 하나 |
| `UNIQUE (member_id, math_step_id)` (user_math_progress) | 같은 단계 진행 중복 불가 |
| `UNIQUE (grade, step_number)` (math_step) | 학년당 단계 번호 유일 |

앱 코드만 믿으면 동시 요청에서 중복이 생길 수 있어서, 최종 방어선을 DB에 둔다.

### ③ `chat_messages.member_id`를 일부러 중복 저장했다 (비정규화)

`chat_sessions`를 JOIN하지 않고 회원+기간으로 메시지를 바로 조회하기 위해서다(AI 주간 배치가 이 조회를 쓴다). 정규화는 위반하지만 읽기 단순성과 성능을 위해 선택했다. 인덱스 `(member_id, created_at)`가 이 조회를 받친다.

### ④ 할 일은 지우지 않고 날짜로 구분한다

기능명세 원안은 매일 지우고 새로 만드는 방식이었다. 그러면 지난 이력이 사라져 성장일기나 학습 통계에 쓸 데이터가 없다. 그래서 `assigned_date` 컬럼으로 날짜를 구분해 이력을 보존했고, 스케줄러는 "오늘 할 일이 이미 있으면 건너뛰는" 방식으로 멱등하게 만들었다. → [[스케줄러-설계]]

### ⑤ JSON 콘텐츠는 `TEXT`로 저장한다

`math_step.content_json`, `weekly_report.sections_json`은 필드 단위 쿼리가 필요 없는 MVP 단계라 `TEXT` + 앱 직렬화(`@Convert`)로 저장한다. 코드 어디에서도 SQL로 JSON 내부를 질의하지 않는다. JSONB 전환은 향후 과제다. (`WeeklyReport.kt`의 주석은 "JSONB"라고 적혀 있지만 실제 컬럼은 `TEXT`다.)

### ⑥ 정답은 서버에만 둔다

학습 콘텐츠의 `answer`, `explanation`은 DB에만 저장하고 콘텐츠 조회 응답에서 제거한다. 앱 분석(APK)으로 정답이 노출되는 것을 막으려는 것이고, 문제당 요청이 한 번 늘어나는 비용을 감수했다.

### ⑦ 회원 탈퇴는 삭제 순서를 코드로 명시한다

`cascade = REMOVE` 대신 자식 테이블부터 `DELETE WHERE member_id = ?`를 테이블당 쿼리 1개로 실행한다. cascade는 엔티티마다 SELECT 후 DELETE(N+1 DELETE)가 되고 삭제 순서가 보이지 않는다. → [[기타-설계-결정]]

### ⑧ 마음 세션은 Firestore에 둔다

비정형 JSON이고 JOIN이 필요 없으며 회원별로 독립이라서다(문서화된 근거). 이유와 약점, 도입 시점은 [[DB-이원화-Firestore]]에 있다. 설계상 알아 둘 것은 두 가지다.

- `learnedExpressions`는 세션 전체를 스캔하지 않도록 user 문서의 **배열 필드**에 두고 단건으로 조회한다. 배열이 비어 있을 때만 세션을 스캔해 채운다(backfill). → [[LearnedExpressions-리팩터]]
- Firestore와 PostgreSQL 사이에는 트랜잭션이 없다.

## 4. 인덱스

쿼리별 인덱스 정의와 EXPLAIN 검증 결과(180만 행에서 Seq Scan 56.7ms → Index Scan 0.043ms)는 [[인덱스-EXPLAIN-검증]]에 있다. 검증하며 `weekly_report`와 `chat_sessions`에서 같은 역할의 인덱스가 중복 선언된 것도 확인했다.

## 5. 스키마 관리

- 운영: Flyway `V1`(전체 스키마), `V2`(상점 시드), `V3`(학습 시드)
- 개발: `ddl-auto: update`
- **약점:** 두 경로의 스키마가 어긋날 수 있다. 엔티티의 `@Index`와 V1의 `CREATE INDEX`를 따로 관리한다.

## 6. 한계와 다음에 바꿀 것

| 항목 | 내용 |
|---|---|
| 이중 저장소 | PostgreSQL과 Firestore 사이 원자성 없음 |
| JSON 컬럼 | `TEXT`라 필드 단위 조회 불가. 필요해지면 JSONB 전환 |
| 중복 인덱스 | `weekly_report`, `chat_sessions` 정리 필요 |
| 개발/운영 스키마 | `ddl-auto`와 Flyway가 이중 경로. 개발도 Flyway로 통일하는 편이 안전 |
| 규모 | 스케줄러가 `findAll()`로 전체 회원을 메모리에 올린다. 회원이 늘면 청크 처리(Spring Batch)로 전환해야 한다 |
