# DB 이원화: PostgreSQL + Firestore

[[기술적-의사결정]] · [[PostgreSQL-선택]]

---

## 왜 두 가지 DB를 쓰는가

감정 학습(친구랑) 세션 데이터는 성격이 다릅니다.

- 시나리오 1세트당 **이미지 URL + 감정 표현 + 선택 이력**을 묶어 저장
- AI가 동적으로 생성하는 비정형 JSON
- 세션 간 관계 조회(JOIN)가 필요 없음 — 회원별 독립 컬렉션

이 데이터를 PostgreSQL에 넣으면 가변 필드를 JSONB로 처리하거나
매 시나리오 업데이트마다 스키마 변경이 필요합니다.
Firestore의 도큐먼트 모델이 자연스럽게 맞습니다.

---

## 저장소 분리 기준

| 기준 | PostgreSQL | Firestore |
|------|-----------|-----------|
| 다른 테이블과 JOIN 필요 | ✅ | ❌ |
| 집계·통계 쿼리 | ✅ | ❌ |
| 스키마 고정 | ✅ | — |
| 가변 JSON, 이미지 URL 묶음 | — | ✅ |
| 단건 조회 위주 | — | ✅ |
| ACID 트랜잭션 필요 | ✅ | ❌ |

### 데이터별 저장소

| 데이터 | 저장소 | 이유 |
|--------|--------|------|
| 채팅 메시지, 세션 | PostgreSQL | 기간별 집계, AI 리포트 JOIN |
| 학습 시도, 진행률 | PostgreSQL | 주간 통계, 레벨업 연산 |
| 주간 리포트, 안전 신호 | PostgreSQL | 부모 리포트 조회 |
| 상점, 보상 이력 | PostgreSQL | 포인트 트랜잭션 |
| 친구랑 완료 세션 | Firestore | 비정형 JSON, JOIN 불필요 |
| `learnedExpressions` | Firestore | 세션에서 파생, 빠른 단건 조회 |

---

## Firestore 경로 구조

```
users/{memberId}/mindSessions/{setId}
users/{memberId}.learnedExpressions   ← 배열 필드 (중복 시나리오 방지)
```

---

## 중간 이탈 방지 설계

```
POST /api/v1/mind/scenario   → AI에서 시나리오 생성 (Firestore 저장 X)
POST /api/v1/mind/sessions   → 완료 시에만 Firestore 저장
```

시나리오를 받아 중간에 이탈해도 DB 오염이 없습니다.
완료 시에만 저장하므로 미완 데이터가 쌓이는 문제를 원천 차단했습니다.

---

## Firestore 장애 격리

```kotlin
fun verifyConnectivity() {
    try {
        db.collection("_connectivity").document("probe").get().get()
    } catch (e: Throwable) {
        log.warn("[Firestore] connectivity check failed — ...")
        // 예외를 삼킴: 앱 기동은 계속
    }
}
```

Firestore 연결 실패가 앱 전체 기동을 막아선 안 됩니다.
PostgreSQL 기반 핵심 기능(채팅, 학습, 리포트)은 Firestore와 무관하게 동작해야 합니다.
스타트업 헬스체크에서 경고만 남기고 기동을 계속하도록 했습니다.

---

## 트레이드오프

| 항목 | 내용 |
|------|------|
| 운영 복잡도 | DB가 두 개 → 모니터링 포인트 증가 |
| 트랜잭션 경계 | PostgreSQL ↔ Firestore 간 원자성 보장 불가 |
| 비용 | Firestore 읽기/쓰기 과금 (소규모에서는 무시 가능) |
| 친구랑 세션 집계 | SQL로 불가 — 필요 시 PostgreSQL에 요약 컬럼 추가 고려 |

---

## 도입 시점과 이 문서의 성격 (사후 정리)

| 사실 | 근거 |
|---|---|
| Firebase Admin SDK는 **2026-04-27**에 의존성으로 추가됐다 | 로그인(ID Token 검증) 용도. 커밋 `243976f` |
| Firestore·Firebase Storage 코드는 **2026-06-02** 감정(친구랑) 시나리오 API와 함께 처음 들어왔다 | 커밋 `16a9fe0` |
| 다음 날 named DB 연동 안정화, 6월 26일 운영 `(default)` DB 연결 수정이 이어졌다 | 커밋 `b2301a5`, `d81b459`, [[Firestore-DB-ID-장애]] |
| 선택 당시 Firestore와 다른 NoSQL(MongoDB 등)을 비교한 기록은 찾지 못했다 | 커밋 메시지, README, `doc/` 확인 |

위 "데이터 성격" 설명(비정형 JSON, JOIN 불필요, 회원별 독립)은 이 기능의 데이터에 실제로 들어맞는 근거이지만 선택 당시의 이유를 기록한 것은 아니다. 또한 PostgreSQL의 `TEXT`/`JSONB`로도 저장할 수 있었다. 실제로 `weekly_report.sections_json`은 그렇게 저장한다. 즉 Firestore가 유일한 선택지는 아니었다. 이미 Firebase 프로젝트를 로그인과 이미지 저장에 쓰고 있었다는 점이 선택에 영향을 줬을 가능성은 있으나 기록으로 확인되지는 않는다.
