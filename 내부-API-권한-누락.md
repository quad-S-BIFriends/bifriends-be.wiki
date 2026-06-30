# 내부 AI API 권한 누락 — JWT 사용자가 접근 가능 (#11)

> AI 서버 전용 엔드포인트에 일반 앱 사용자가 JWT만으로 접근할 수 있던 보안 취약점.

| | |
|---|---|
| **이슈** | [#11](https://github.com/quad-S-BIFriends/bifriends-be/issues/11) |
| **수정 파일** | `SecurityConfig.kt` |
| **구분** | 보안 취약점 |

[[트러블슈팅-및-이슈]] · [[인증-JWT-및-Internal-Token]]

---

## 먼저 알아야 할 것

### 이 프로젝트의 API 구조

이 서버의 API는 두 종류의 호출자가 존재한다.

```
┌─────────────┐    JWT 토큰      ┌──────────────┐
│  앱 (FE)    │ ──────────────▶ │  BE 서버      │
└─────────────┘                  │              │
                                 │              │
┌─────────────┐  X-Internal-    │              │
│  AI 서버    │  Service 헤더   │              │
│  (Leo 등)   │ ──────────────▶ │              │
└─────────────┘                  └──────────────┘
```

- **앱 사용자**: Firebase 로그인 후 발급받은 **JWT**로 인증
- **AI 서버**: Docker 내부망에서 **`X-Internal-Service` 헤더**로 인증

이 두 인증 방식은 완전히 분리돼야 한다.  
AI 서버만 호출해야 하는 API(할 일 생성, 리포트 콜백 등)를  
앱 사용자가 직접 호출할 수 없어야 한다.

### 왜 분리해야 하는가?

내부 API들은 AI 서버가 **데이터를 쓰는** 용도다:

| API | 용도 | 악용 시 |
|-----|------|---------|
| `POST /api/v1/todos` | AI가 맞춤 할 일 생성 | 사용자가 직접 원하는 할 일 주입 |
| `PATCH /api/v1/todos/*` | AI가 할 일 수정 | 다른 회원 할 일도 수정 가능 |
| `POST /api/v1/weekly-report` | AI 분석 결과 콜백 | 가짜 리포트 데이터 심기 |

### Spring Security 인증 흐름

```
요청 도착
  │
  ▼
InternalServiceAuthenticationFilter
  ├─ X-Internal-Service 헤더 있음 + 값 일치 → ROLE_INTERNAL_SERVICE 부여
  ├─ X-Internal-Service 헤더 있음 + 값 불일치 → 401 반환
  └─ X-Internal-Service 헤더 없음 → 그냥 통과 (다음 필터로)
  │
  ▼
JwtAuthenticationFilter
  └─ JWT 유효 → ROLE_USER 부여
  │
  ▼
SecurityConfig.authorizeHttpRequests
  └─ anyRequest().authenticated() ← JWT만 있으면 통과!
```

---

## STAR

### Situation

`InternalServiceAuthenticationFilter`는 `X-Internal-Service` 헤더가 없으면  
아무 처리 없이 다음 필터(`JwtAuthenticationFilter`)로 넘긴다.

```kotlin
// InternalServiceAuthenticationFilter.kt
val provided = request.getHeader(properties.headerName)
if (provided == null) {
    filterChain.doFilter(request, response)  // ← 그냥 통과
    return
}
```

`SecurityConfig`는 `anyRequest().authenticated()`만 요구하므로,  
유효한 JWT를 가진 일반 앱 사용자가 내부 API에 **아무런 제약 없이 접근 가능**했다.

```kotlin
// SecurityConfig.kt (수정 전)
.authorizeHttpRequests { auth ->
    auth
        .requestMatchers(...).permitAll()
        .anyRequest().authenticated()  // ← JWT만 있으면 모든 경로 통과
}
```

### Task

- AI 서버 전용 경로에 `ROLE_INTERNAL_SERVICE` 권한 체크 추가
- 일반 JWT 사용자가 내부 API 호출 시 403 반환

### Action

`InternalServicePaths.securityRules()`에 정의된 내부 경로를 순회해  
`hasRole(ROLE_INTERNAL_SERVICE)` 권한 체크를 `SecurityConfig`에 등록했다.

```kotlin
// SecurityConfig.kt (수정 후)
.authorizeHttpRequests { auth ->
    auth
        .requestMatchers(...).permitAll()     // 공개 경로
        .requestMatchers(...).permitAll()     // Swagger

    // AI 서버 전용 내부 경로 — ROLE_INTERNAL_SERVICE 필요
    InternalServicePaths.securityRules().forEach { (methods, pattern) ->
        methods.forEach { method ->
            auth.requestMatchers(AntPathRequestMatcher(pattern, method.name()))
                .hasRole(InternalServicePaths.ROLE)   // "INTERNAL_SERVICE"
        }
    }

    auth.anyRequest().authenticated()   // 나머지는 JWT 인증
}
```

내부 경로 목록(`InternalServicePaths`)은 별도 object로 관리하므로,  
새 내부 API가 추가될 때 한 곳만 수정하면 SecurityConfig에 자동 반영된다.

### Result

```
일반 JWT 사용자 → POST /api/v1/todos
  → InternalServiceAuthenticationFilter: X-Internal-Service 헤더 없음 → 통과
  → JwtAuthenticationFilter: JWT 유효 → ROLE_USER 부여
  → SecurityConfig: ROLE_INTERNAL_SERVICE 필요 → 403 Forbidden ✅

AI 서버 → POST /api/v1/todos (X-Internal-Service: {token})
  → InternalServiceAuthenticationFilter: 헤더 일치 → ROLE_INTERNAL_SERVICE 부여
  → SecurityConfig: ROLE_INTERNAL_SERVICE 있음 → 통과 ✅
```

---

## 설계 포인트

### MVC Matcher 대신 AntPathRequestMatcher를 쓴 이유

Spring Security에서 경로별 권한을 설정할 때 두 가지 방식이 있다.

| 방식 | 특징 |
|------|------|
| MVC Matcher | Spring MVC와 통합, 변수 경로 파싱 지원 |
| AntPathRequestMatcher | HTTP Method + URL 패턴 직접 매칭 |

기존 코드 주석에서 "MVC matcher는 JWT 401로 막히는 경우가 있음"이라는 이력이 있어  
일관성과 안정성을 위해 `AntPathRequestMatcher`를 사용했다.

---

## 관련 파일

- `src/main/kotlin/com/bifriends/global/config/SecurityConfig.kt`
- `src/main/kotlin/com/bifriends/infrastructure/security/InternalServiceAuthenticationFilter.kt`
- `src/main/kotlin/com/bifriends/infrastructure/security/InternalServicePaths.kt`
