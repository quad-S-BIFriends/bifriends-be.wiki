# 인덱스 설계와 EXPLAIN 검증

[[PostgreSQL-선택]] · [[DB-설계-ER]] · [[트러블슈팅-및-이슈]] · [[기술적-의사결정]]

| | |
|---|---|
| **레포 문서** | `doc/verification/index-explain-verification.md` |
| **스키마** | `db/migration/V1__init_schema.sql` (운영 Flyway) |

> 작성일: 2026-11-14 · 대상: PostgreSQL 17 (`V1__init_schema.sql`)
> 모든 수치는 로컬 Docker에서 직접 측정했다. 쿼리당 2회 실행했고, 평균이나 부하 상황의 값이 아니다.

---

## 1. 배경과 목적

### 1.1 왜 인덱스를 검증했나

인덱스는 "만들었다"만으로는 근거가 되지 않는다. 인덱스를 만들어도 컬럼 순서가 쿼리와 맞지 않거나 쿼리 모양이 달라서 DB가 쓰지 않는 경우가 있기 때문이다. "인덱스는 어떻게 설계했나요?"라는 질문에 답하려면 다음 두 가지가 필요하다.

1. **어떤 쿼리를 기준으로** 설계했는지 (설계 근거)
2. **그 쿼리가 실제로 인덱스를 타는지**와 효과가 얼마인지 (검증 근거)

BiFriends는 운영 트래픽이 없어서 쿼리 빈도를 실제 로그로 모은 것이 아니라 **코드에서 조회 패턴을 보고 예상해** 인덱스를 만들었다. 그 예상이 맞는지 `EXPLAIN`으로 확인하는 것이 이 검증의 목적이다.

### 1.2 목적

1. 핵심 조회 쿼리가 인덱스를 사용하는지 확인한다
2. 인덱스의 효과를 인덱스 없을 때와 비교해 수치로 남긴다
3. 불필요하거나 효과를 확인하지 못한 인덱스를 찾는다

---

## 2. EXPLAIN 검증이란

`EXPLAIN`은 PostgreSQL에 **"이 쿼리를 어떻게 실행할 계획이야?"**를 묻는 명령이다. `EXPLAIN ANALYZE`는 쿼리를 **실제로 실행**하고 실행 계획과 걸린 시간을 함께 보여 준다. `BUFFERS` 옵션을 붙이면 읽은 데이터 페이지 수(8KB 단위)도 나온다.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM todos WHERE member_id = 1500 AND assigned_date = '2026-11-14';
```

실행 계획에서 가장 먼저 볼 것은 데이터를 찾는 방식이다.

| 노드 | 의미 |
|---|---|
| `Seq Scan` | 테이블 전체를 처음부터 끝까지 훑고 조건에 맞는 행만 남긴다 (`Rows Removed by Filter`가 버린 행 수) |
| `Index Scan` | 인덱스로 필요한 행의 위치를 찾아 그 행만 읽는다 |
| `Bitmap Index Scan` + `Bitmap Heap Scan` | 인덱스로 대상 위치를 모아서 한꺼번에 읽는다 (중간 규모의 결과에 쓰임) |

**EXPLAIN 검증**은 이 계획을 보고 "내가 만든 인덱스를 실제로 쓰는가"와 "쓸 때와 안 쓸 때 차이가 얼마인가"를 확인하는 작업이다.

---

## 코드로 보기 — 인덱스 정의와 대상 쿼리

면접에서 "어떤 쿼리에 어떤 인덱스를 걸었나"를 코드로 바로 짚을 수 있도록, 인덱스 정의와 그 인덱스를 쓰는 쿼리를 짝지어 정리한다.

> 운영(prod) 프로파일은 Flyway(`db/migration/V1__init_schema.sql`)로 스키마를 만든다. 개발 프로파일은 `ddl-auto: update`로 엔티티의 `@Index`를 따른다. 두 정의는 같은 인덱스를 가리키며, 이 문서의 측정은 V1 스키마 기준이다.

### Q1. 홈 — 오늘의 할 일

인덱스 (`Todo.kt`, V1):

```kotlin
@Table(
    name = "todos",
    indexes = [
        // 홈 화면 진입 시 가장 많이 쓰는 조회: member + 날짜
        Index(name = "idx_todos_member_date", columnList = "member_id, assigned_date"),
    ]
)
```

```sql
CREATE INDEX idx_todos_member_date ON todos (member_id, assigned_date);
```

쿼리 (`TodoRepository`, 홈 API에서 `HomeService` → `TodoService.getTodayTodos()`로 호출):

```kotlin
fun findByMemberIdAndAssignedDateOrderByCreatedAtAsc(memberId: Long, assignedDate: LocalDate): List<Todo>
// → WHERE member_id = ? AND assigned_date = ? ORDER BY created_at ASC
```

- `member_id`를 앞에 두면 "이 회원의 데이터"로 먼저 좁히고, 그 안에서 `assigned_date`를 찾는다.
- 반대 순서(`assigned_date, member_id`)였다면 같은 날짜의 모든 회원 행을 먼저 거치게 된다.
- 같은 인덱스가 `existsByMemberIdAndAssignedDate`(할 일 생성의 멱등 체크)에도 쓰인다.

### Q2. 부모 리포트 목록 — 회원별 최신순

인덱스 (`WeeklyReport.kt`, V1):

```kotlin
@Table(
    name = "weekly_report",
    uniqueConstraints = [UniqueConstraint(
        name = "uk_weekly_report_member_week",
        columnNames = ["member_id", "week_start"]            // ① 회원+주 중복 방지 (UNIQUE는 인덱스를 함께 만든다)
    )],
    indexes = [Index(name = "idx_weekly_report_member", columnList = "member_id, week_start DESC")]   // ② 최신순 조회용
)
```

```sql
CREATE INDEX idx_weekly_report_member ON weekly_report (member_id, week_start DESC);
-- 그리고 UNIQUE (member_id, week_start)
```

쿼리 (`WeeklyReportRepository`):

```kotlin
fun findAllByMemberIdOrderByWeekStartDesc(memberId: Long): List<WeeklyReport>
// → WHERE member_id = ? ORDER BY week_start DESC
```

- ①과 ②는 같은 컬럼 조합이라 역할이 겹친다. 검증 결과 ②를 지워도 이 쿼리의 플랜은 바뀌지 않았다 (7.1 참고).

### Q3. Leo 기간별 메시지 조회

인덱스 (`ChatMessage.kt`, V1):

```kotlin
@Table(
    name = "chat_messages",
    indexes = [
        Index(name = "idx_chat_messages_session", columnList = "session_id"),
        Index(name = "idx_chat_messages_member_created", columnList = "member_id, created_at"),
    ]
)
```

쿼리 (`ChatMessageRepository`) — **실제 코드**:

```kotlin
/** 회원 기간별 메시지 조회 — session fetch join으로 N+1 방지 */
@Query("""
    SELECT m FROM ChatMessage m
    JOIN FETCH m.session
    WHERE m.memberId = :memberId
      AND m.createdAt BETWEEN :from AND :to
    ORDER BY m.createdAt ASC
""")
fun findByMemberIdAndCreatedAtBetweenWithSession(memberId: Long, from: LocalDateTime, to: LocalDateTime): List<ChatMessage>
```

**측정에 사용한 쿼리**는 이 쿼리에서 `JOIN FETCH m.session`과 `ORDER BY`를 뺀 단순화 버전이다 (`WHERE member_id = ? AND created_at BETWEEN ? AND ?`).

- 인덱스 `(member_id, created_at)`는 `WHERE`의 범위 조건과 `ORDER BY created_at`을 모두 뒷받침하는 모양이다.
- 그러나 `JOIN FETCH`와 정렬이 포함된 **실제 쿼리의 플랜은 측정하지 않았다.**

---

## 3. 측정 설계

### 3.1 대상 쿼리 선정 기준

**화면에서 자주 호출되고, 회원 단위로 데이터를 좁혀 읽는 조회 쿼리** 세 개를 골랐다. 앱의 핵심 화면과 대응된다.

| # | 쿼리 | 대응 코드/화면 | 선정 이유 |
|---|---|---|---|
| Q1 | `todos`에서 회원+날짜로 조회, `created_at` 정렬 | `TodoRepository.findByMemberIdAndAssignedDateOrderByCreatedAtAsc` / 홈 화면 | 앱을 열 때마다 호출되는 가장 빈번한 조회 |
| Q2 | `weekly_report`에서 회원별 최신순 조회 | `WeeklyReportRepository.findAllByMemberIdOrderByWeekStartDesc` / 부모 리포트 목록 | 정렬 방향까지 인덱스를 맞춘 쿼리라 `DESC` 효과도 확인 가능 |
| Q3 | `chat_messages`에서 회원+기간으로 조회 | `ChatMessageRepository.findByMemberIdAndCreatedAtBetweenWithSession` / Leo 기간별 메시지 | 데이터가 가장 빠르게 쌓이는 테이블 |

> Q3의 실제 쿼리는 `JOIN FETCH m.session`과 `ORDER BY m.createdAt ASC`를 포함한다. 측정에서는 이 둘을 뺀 `chat_messages` 단독 조건만 사용해 단순화했다. 조인과 정렬이 포함된 실제 쿼리의 플랜은 확인하지 않았다.

### 3.2 데이터 규모와 근거

인덱스 효과는 데이터가 적으면 보이지 않는다. 몇 십 행에서는 전체 스캔이 더 빠르기도 하다. 그래서 효과가 드러날 정도로 키우되 로컬에서 감당할 규모로 정했다.

| 테이블 | 행 수 | 구성 |
|---|---|---|
| `members` | 3,000 | |
| `todos` | 1,800,000 | 회원 x 200일 x 3개 (실제 서비스의 하루 3개 정책 반영) |
| `chat_messages` | 1,500,000 | 회원 x 500개, 12시간 간격으로 약 250일에 분산 |
| `weekly_report` | 156,000 | 회원 x 52주 (1년) |

### 3.3 비교 방법과 판정 기준

- **방법:** 같은 쿼리를 인덱스가 **있을 때** 실행하고, `DROP INDEX` 후 **없을 때** 다시 실행한 뒤 인덱스를 복구한다. 조건(데이터, 쿼리, 회원 ID 1500)은 동일하게 둔다.
- **횟수:** 쿼리마다 2회. 첫 실행은 캐시가 비어 있어 느릴 수 있어 **두 번째 값(캐시 워밍 후)**을 주 값으로 쓴다. 첫 실행 값도 함께 기록한다.
- **판정 기준(우선순위):**
  1. **플랜 노드 종류:** Seq Scan인가 Index/Bitmap Scan인가. 가장 신뢰할 수 있는 기준이다
  2. **읽은 버퍼(페이지) 수:** 실제로 얼마나 읽었는가. 시간보다 노이즈가 적다
  3. **실행 시간:** 참고값. 로컬 환경에서는 변동이 크다

시간이 아니라 플랜과 버퍼를 먼저 보는 이유는, 로컬 측정에서 시간은 캐시 상태와 다른 프로세스에 쉽게 흔들리기 때문이다.

---

## 4. 측정 환경

| 항목 | 값 |
|---|---|
| OS / 장비 | Windows 11 Home, Intel Core Ultra 7 155H (16코어/22스레드), RAM 31.6GB |
| Docker | Docker Desktop, 할당 8 vCPU / 약 15.6GiB |
| DB | PostgreSQL 17.9 (`postgres:17-alpine`), `shared_buffers` 128MB, 기본 설정 |
| 스키마 | `src/main/resources/db/migration/V1__init_schema.sql` 그대로 |
| 측정 DB | 별도 DB `bifriends_explain` (운영/개발 DB와 분리) |
| 도구 | `psql`, `EXPLAIN (ANALYZE, BUFFERS)` |

---

## 5. 재현 방법

```bash
docker exec bifriends-db psql -U bifriends -d bifriends -c "CREATE DATABASE bifriends_explain;"
docker exec -i bifriends-db psql -U bifriends -d bifriends_explain < src/main/resources/db/migration/V1__init_schema.sql
```

시드 (요약):

```sql
INSERT INTO members (email, provider_id, provider, role, notification_enabled,
                     microphone_enabled, onboarding_completed, created_at, last_login_at)
SELECT 'u'||g||'@t.com', 'p'||g, 'GOOGLE', 'USER', true, true, true, now(), now()
FROM generate_series(1,3000) g;

INSERT INTO todos (member_id, type, title, status, source, learning_type, assigned_date, created_at, updated_at)
SELECT m.id, t.type, 'todo', 'PENDING', 'SYSTEM', NULL, (date '2026-11-14' - d), now(), now()
FROM members m, generate_series(0,199) d, (VALUES ('CHAT'),('LEARNING'),('EMOTION')) t(type);

INSERT INTO chat_sessions (session_key, member_id, status, created_at, updated_at)
SELECT 'sess-'||id, id, 'ACTIVE', now(), now() FROM members;

INSERT INTO chat_messages (session_id, member_id, role, content, created_at)
SELECT s.id, s.member_id, CASE WHEN g%2=0 THEN 'USER' ELSE 'ASSISTANT' END, 'hello',
       (timestamp '2026-11-14 12:00' - (g * interval '12 hours'))
FROM chat_sessions s, generate_series(1,500) g;

INSERT INTO weekly_report (member_id, week_start, week_end, sections_json, mission_revealed, created_at, updated_at)
SELECT m.id, (date '2026-11-09' - w*7), (date '2026-11-09' - w*7 + 6), '{}', false, now(), now()
FROM members m, generate_series(0,51) w;

ANALYZE;
```

측정 쿼리:

```sql
-- Q1
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM todos
 WHERE member_id=1500 AND assigned_date='2026-11-14' ORDER BY created_at;
-- Q2
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM weekly_report
 WHERE member_id=1500 ORDER BY week_start DESC;
-- Q3
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM chat_messages
 WHERE member_id=1500 AND created_at BETWEEN '2026-11-01' AND '2026-11-14 23:59:59';
```

인덱스 제거/복구:

```sql
DROP INDEX idx_todos_member_date;
CREATE INDEX idx_todos_member_date ON todos (member_id, assigned_date);   -- 복구 후 ANALYZE
```

---

## 6. 결과

### 6.1 비교 (두 번째 실행 기준)

| 쿼리 | 인덱스 있음 | 인덱스 없음 | 차이 |
|---|---|---|---|
| Q1 `todos` 회원+날짜 | **0.043ms** · Index Scan · 버퍼 4 | **56.7ms** · Parallel Seq Scan · 버퍼 약 22,800 · 행 180만 건을 훑음 | 약 1,300배 |
| Q3 `chat_messages` 회원+기간 | **0.088ms** · Bitmap Index Scan · 버퍼 30 | **37.5ms** · Parallel Seq Scan · 버퍼 약 14,000 | 약 430배 |
| Q2 `weekly_report` 회원별 최신순 | **0.145ms** · Bitmap Index Scan · 버퍼 55 | **5.1ms** · Seq Scan · 버퍼 1,458 | 약 35배 |

### 6.2 첫 실행 값 (캐시 비어 있음)

| 쿼리 | 인덱스 있음 | 인덱스 없음 |
|---|---|---|
| Q1 | 0.400ms | 48.4ms |
| Q2 | 0.367ms | 7.4ms |
| Q3 | 0.265ms | 41.2ms |

### 6.3 해석

- 세 쿼리 모두 **인덱스를 제거하면 Seq Scan으로 바뀌었다.** 회원 한 명의 행(3개, 52개, 27개)을 찾으려고 수십만~수백만 행을 읽고 버렸다.
- 읽은 버퍼 수가 수천~수만 배 차이 났다(예: Q1은 4 → 약 22,800). 시간 차이보다 이 수치가 더 신뢰할 수 있는 근거다.
- 이 규모에서는 인덱스 없이도 응답이 수십 ms라 사용자가 체감하기는 어렵다. 하지만 데이터가 늘수록 Seq Scan 비용은 행 수에 비례해 커지고 인덱스 비용은 거의 일정하다.

---

## 7. 검증 중 알게 된 것

### 7.1 같은 역할의 인덱스가 두 개 있었다 (`weekly_report`)

`weekly_report`에는 다음이 함께 있다.

- `UNIQUE (member_id, week_start)` (`uk_weekly_report_member_week`)
- `INDEX (member_id, week_start DESC)` (`idx_weekly_report_member`)

후자만 제거하고 Q2를 다시 실행했더니 **플랜이 같은 모양(Bitmap Index Scan 후 Sort)이었고 실행 시간도 0.2~0.3ms로 차이가 없었다.** UNIQUE 인덱스가 이미 같은 조회를 처리하고 있었다.

| 상태 | Q2 실행 시간 |
|---|---|
| 인덱스 2개 | 0.145ms |
| UNIQUE만 남김 | 0.212ms(첫 실행), 0.287ms(두 번째) |
| 인덱스 없음 | 5.1ms |

0.145ms와 0.287ms의 차이는 단일 실행값이라 노이즈 범위로 본다. **확인한 것은 "제거해도 플랜이 바뀌지 않는다"까지다.**

- 확인하지 않은 것: 중복 인덱스 제거 시 쓰기(INSERT/UPDATE) 성능 변화, 다른 쿼리에 미치는 영향
- 중복 인덱스는 쓰기마다 갱신 비용만 더한다. 같은 패턴이 `chat_sessions`에도 있다. V1 DDL에서 `session_key VARCHAR(100) NOT NULL UNIQUE`와 `CREATE INDEX idx_chat_sessions_key ON chat_sessions (session_key)`가 **둘 다 선언된 것을 확인했다.** 다만 **EXPLAIN으로 제거 효과를 확인하지는 않았다.** 후보로만 기록한다.

### 7.2 `DESC` 정렬 인덱스의 효과를 확인하지 못했다

리포트 목록은 최신순 정렬이라 `week_start DESC` 인덱스를 만들었다. 그러나 플랜에는 여전히 `Sort` 노드가 있었다. 회원당 행이 52개로 적어서 플래너가 정렬을 생략하는 인덱스 스캔 대신 비트맵 스캔 후 정렬을 선택했다. **이 규모에서는 `DESC` 옵션이 의도한 효과(정렬 생략)를 내지 못했다.** 행이 훨씬 많아지면 달라질 수 있지만 그 구간은 측정하지 않았다.

---

## 8. 해설

### 8.1 인덱스를 설계한 기준

- 화면별로 자주 호출되는 쿼리의 `WHERE`와 `ORDER BY`에 쓰이는 컬럼을 인덱스로 만들었다
- 복합 인덱스는 **`member_id`를 앞에** 두었다. 회원 한 명의 데이터로 먼저 좁힌 뒤 날짜로 범위를 줄이는 구조다. 모든 조회가 "내 데이터"를 읽는다는 앱 특성과 맞는다
- 한계: 운영 로그로 쿼리 빈도를 측정한 것이 아니라 코드의 조회 패턴으로 예상했다

### 8.2 면접 예상 질문과 답변

**Q. 인덱스는 어떻게 설계했나요?**
화면에서 자주 호출되는 쿼리의 조건 컬럼으로 만들었다. 복합 인덱스는 `member_id`를 앞에 두었다. 다만 운영 트래픽이 없어 쿼리 빈도는 코드로 예상했다.

**Q. 효과는 확인했나요?**
`EXPLAIN ANALYZE`로 확인했다. 180만 건 `todos`에서 인덱스가 없으면 Seq Scan으로 56ms, 있으면 Index Scan으로 0.04ms였다. 다만 로컬 환경이고 쿼리당 2회 실행값이다.

**Q. 인덱스를 많이 만들면 안 되나요?**
쓰기 때마다 모든 인덱스를 갱신해야 해서 비용이 든다. `weekly_report`에서 UNIQUE 인덱스와 같은 역할의 인덱스를 하나 더 둔 것이 그 예다.

**Q. `EXPLAIN`에서 무엇을 보나요?**
데이터를 찾는 방식(Seq Scan인지 Index Scan인지), 읽은 버퍼 수, 정렬(Sort) 유무, 실제 시간을 본다. 시간은 환경에 흔들려서 플랜과 버퍼를 우선한다.

**Q. 인덱스가 있는데 안 타는 경우는요?**
컬럼 순서가 쿼리와 맞지 않을 때, 조건 컬럼에 함수나 형 변환이 걸릴 때, 조회 결과가 테이블의 큰 비율이라 전체 스캔이 더 싸다고 플래너가 판단할 때가 있다.

---

## 9. 한계와 향후 과제

| 항목 | 내용 |
|---|---|
| 측정 횟수 | 쿼리당 2회. 반복 평균이나 분포(p95)는 측정하지 않음 |
| 대상 회원 | 회원 ID 1500 한 명 기준. 데이터 분포가 균일한 합성 데이터라 실제 편차는 반영하지 않음 |
| 환경 | 로컬 Docker, 기본 설정 PostgreSQL. 운영 환경과 다름 |
| 쿼리 | Q3는 조인 없이 단순화. 실제 서비스의 조인 쿼리 전체는 미확인 |
| 인덱스 범위 | 세 테이블의 핵심 인덱스만 검증. 나머지 인덱스는 미검증 |
| 후속 | 실제 호출 로그로 쿼리 빈도 수집, 중복 인덱스 정리 마이그레이션, 데이터가 더 큰 상태에서 `DESC` 인덱스 재확인, `chat_sessions` 중복 인덱스 확인 |

## 10. 관련 파일

- `src/main/resources/db/migration/V1__init_schema.sql`
- `src/main/kotlin/com/bifriends/domain/home/repository/TodoRepository.kt`
- `src/main/kotlin/com/bifriends/domain/report/repository/WeeklyReportRepository.kt`
- `src/main/kotlin/com/bifriends/domain/chat/repository/ChatMessageRepository.kt`
