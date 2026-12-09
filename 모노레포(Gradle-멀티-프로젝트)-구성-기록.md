모노레포(Gradle 멀티 프로젝트) 구성 기록

> **기준:** 2026.11.09 / develop `91411e8`
>
> Spring Modulith 모놀리스를 MSA 모노레포로 전환하면서 작성한 서비스 이전·공통 모듈 가이드를 바탕으로, 선택한 프로젝트 구조와 그 이유를 정리한 기록입니다.
>
> 당시의 프로젝트 구조와 작업 진행 상황을 기준으로 작성했으며, 최종 구현 상태와는 차이가 있을 수 있습니다.
>
> **설계 규칙은 `docs/`가 기준입니다.**
>
> - `docs/conventions/common-modules.md`
> - `docs/conventions/internal-api.md`
> - `docs/conventions/auth.md`
> - `docs/infra/database.md`
>
> 기존 모놀리스의 최종 코드는 `modulith-final` 태그에서 확인할 수 있습니다.

## 요약

| | |
|---|---|
| 문제 | 모놀리스를 서비스별 애플리케이션으로 나누면서 다른 서비스 클래스 직접 참조와 공유 DB 사용을 끊어야 했습니다. |
| 선택 | common 4개 모듈과 services 6개 앱으로 Gradle 멀티 프로젝트를 구성하고 서비스 간 호출은 내부 REST API로 제한했습니다. |
| 결과 | 11월 9일 기준 member·product·market 코드 이전과 서비스별 DB 권한 분리, RS256 공개키 검증을 적용했습니다. |
| 검증 | 서비스별·전체 Gradle 빌드와 Testcontainers PostgreSQL 테스트로 확인하고 중요한 제약은 별도 통합 테스트로 검증합니다. |
| 관련 PR | [#261](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/261) · [#263](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/263) · [#269](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/269) · [#271](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/271) · [#311](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/311) · [#312](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/312) |

## 목차

1. [프로젝트 구조](#section-1)
2. [서비스 분리 원칙](#section-2)
3. [서비스별 DB와 Flyway](#section-3)
4. [JWT 인증 구성](#section-4)
5. [서비스 간 내부 API 호출](#section-5)
6. [공통 모듈 구성 규칙](#section-6)
7. [남은 한계](#section-7)
8. [참고](#references)

---

<a name="section-1"></a>

<details>
<summary><h2>1. 프로젝트 구조</h2></summary>

### 1-1. 디렉터리 구성

```text
beadv8_8_JustCommit_BE/
├── settings.gradle
├── build.gradle
├── common/
│   ├── common-core/
│   ├── common-web/
│   ├── common-security-core/
│   └── common-security-servlet/
├── services/
│   ├── member/
│   ├── product/
│   ├── market/
│   ├── payment/
│   ├── settlement/
│   └── notification/
├── docker/
├── docs/
└── src/                  # 기존 모놀리스 코드
```

각 서비스는 독립적인 Spring Boot 애플리케이션으로 빌드·실행합니다. 서비스끼리 Gradle 프로젝트 의존성을 추가하지 않고 공통 코드는 `common/`을 통해 사용합니다.

루트 프로젝트는 실행 앱에서 제외했습니다. 루트 `src/`는 이전 작업을 위한 원본 코드로만 남겨 더 이상 빌드하지 않으며, 코드 이동(`git mv`) 외에는 수정하지 않습니다.

### 1-2. 공통 모듈 역할

| 모듈 | 담당 기능 |
| --- | --- |
| `common-core` | ApiResponse, ErrorCode 등 공통 타입 |
| `common-web` | 공통 예외 처리, 페이징, 내부 API 호출 |
| `common-security-core` | JWT 공개키 검증, AuthMember 등 |
| `common-security-servlet` | JWT 인증 필터, 401/403 처리, 보안 기본 설정 |

Gateway용 WebFlux 보안 모듈과 common-messaging은 별도 작업으로 남겨 두었습니다.

### 1-3. 서비스 이전 현황

11월 9일 문서 기준입니다.

| 서비스 | 진행 상태 |
| --- | --- |
| member | 코드 이전 · RS256 발급 · V1 완료 (PR #312) |
| product | 코드 이전 · 보안 연결 완료 (PR #308), V1 별도 작업 |
| market | 코드 이전 · V1 · 내부 API 클라이언트 적용 |
| settlement | 이전 진행 중 (PR #310) |
| payment | 이전 예정 |
| notification | 이전 예정 |

선행 작업: common-core 분리 PR #261, common-web 분리 PR #263·#266, 서비스 골격·DB 설정 PR #269, 공통 보안 PR #271, 팀 설계 문서 `docs/` 반영 #305.

</details>

---

<a name="section-2"></a>

<details>
<summary><h2>2. 서비스 분리 원칙</h2></summary>

### 2-1. 패키지 구조를 유지한 이동

기존 패키지 구조를 유지한 채 `services/` 아래로 옮겼습니다.

```text
이전
src/main/java/com/justcommit/backend/member/

이후
services/member/src/main/java/com/justcommit/backend/member/
```

이동과 코드 수정을 별도 커밋으로 나누어, 리뷰에서 무엇이 옮겨졌고 무엇이 바뀌었는지 구분할 수 있게 했습니다.

### 2-2. 서비스 단위로 독립시킨 것

- 기존 Spring Modulith의 `@ApplicationModule` 선언 제거
- 다른 서비스의 Entity·Repository·Service 직접 참조 제거
- `SecurityConfig`, `JpaAuditingConfig`, `OpenApiConfig`는 서비스마다 구성
- `BaseTimeEntity`는 서비스별로 관리
- 의존성은 `modulith-final`의 루트 `build.gradle`을 참고하되, 서비스에서 실제로 사용하는 것만 추가

### 2-3. 서비스 간 호출 방식

다른 서비스의 Java 클래스를 직접 호출할 수 없으므로 호출 성격에 따라 방식을 나눴습니다.

- 즉시 결과가 필요한 호출 → 내부 REST API (`common-web`)
- 비동기 처리가 가능한 작업 → Kafka 이벤트 (common-messaging 적용 후)

다른 서비스 코드를 복사해서 해결하지 않는 것을 원칙으로 했습니다.

</details>

---

<a name="section-3"></a>

<details>
<summary><h2>3. 서비스별 DB와 Flyway</h2></summary>

### 3-1. 서비스별 DB 분리

서비스마다 전용 DB(`member_db`, `product_db` 등)와 전용 계정을 두고, 서비스 계정이 다른 서비스 DB에 접속할 수 없도록 권한을 분리했습니다. 기존 `justcommit` DB는 기존 권한을 유지합니다.

### 3-2. Flyway 규칙

마이그레이션은 서비스별 `src/main/resources/db/migration/`에 두고 서비스마다 V1부터 시작합니다.

- 현재 엔티티를 기준으로 테이블·PK·UNIQUE·NOT NULL·인덱스 생성
- FK는 동일 서비스 DB 안에서만 사용
- 다른 환경에 적용된 마이그레이션 파일은 수정하지 않고 새 버전 추가
- 제약 이름으로 예외를 구분하는 코드(중복 가입 등)가 있다면 SQL에도 동일한 제약 이름 사용

스키마 변경은 Flyway가 적용하고, Hibernate는 `ddl-auto: validate`로 검사만 합니다. 그래서 엔티티가 있는 서비스는 V1을 함께 작성하는 것을 기본으로 했고, V1 없이 먼저 PR을 올리는 경우에는 임시 설정과 후속 이슈를 남기도록 했습니다.

### 3-3. 테스트 전략

테스트는 Testcontainers PostgreSQL(`@Container` + `@ServiceConnection`)과 `test` 프로필 전용 설정을 사용합니다.

`./gradlew build`가 성공해도 데이터 제약이나 중복 가입 처리까지 모두 검증된 것은 아니므로, 업무상 중요한 제약은 별도 통합 테스트로 확인하도록 했습니다.

</details>

---

<a name="section-4"></a>

<details>
<summary><h2>4. JWT 인증 구성</h2></summary>

### 4-1. 모듈 연결

서비스는 `common-security-servlet`만 의존성에 추가하면 `common-security-core`와 필요한 Spring Security 의존성이 함께 연결되도록 구성했습니다.

### 4-2. 공개키 검증 구조

- member가 RSA 개인키로 Access Token을 발급합니다(RS256).
- Gateway와 각 서비스는 공개키(`jwt.public-key`)로 검증합니다.
- 개인키(`JWT_PRIVATE_KEY`)는 member에만 둡니다.
- JWT 키에는 개발용 기본값을 넣지 않습니다.

### 4-3. SecurityConfig 책임 분리

공통 동작과 서비스별 정책을 나눴습니다.

- `CommonSecurityConfigurer.apply(http)`: JWT 필터, 401/403 JSON 응답, Stateless 설정 등 공통 동작
- 서비스의 `SecurityConfig`: 공개 경로와 권한 정책을 서비스 API 명세에 맞게 직접 정의

member는 추가로 카카오 `oauth2Login` 설정을 사용합니다.

### 4-4. 인증 오류 응답

| 상황 | HTTP 상태 | 에러 코드 |
| --- | --- | --- |
| 토큰 없음 | 401 | `UNAUTHORIZED` |
| 토큰 만료 | 401 | `TOKEN_EXPIRED` |
| 잘못된 토큰·Signup Token | 401 | `INVALID_TOKEN` |
| 권한 없음 | 403 | `FORBIDDEN` |

서비스에서는 JWT 서명·만료·타입까지만 검증하고, 블랙리스트와 회원 단위 토큰 폐기는 Gateway 작업(#229)으로 넘겼습니다.

</details>

---

<a name="section-5"></a>

<details>
<summary><h2>5. 서비스 간 내부 API 호출</h2></summary>

Spring Boot 4의 HTTP Service Client 그룹을 `common-web`에서 공통 처리하는 방식으로 구성했습니다. 실제 적용 사례는 market의 PR #311입니다.

### 5-1. 인터페이스 기반 클라이언트

호출할 API를 인터페이스로 선언합니다. 아래는 설명용 예시입니다.

```java
@HttpExchange("/internal/v1/payments")
public interface PaymentClient {

    @PostExchange("/orders/{orderId}")
    ApiResponse<PaymentResult> pay(
            @PathVariable Long orderId,
            @RequestHeader(InternalApiHeaders.IDEMPOTENCY_KEY)
            String idempotencyKey,
            @RequestBody PaymentRequest request
    );
}
```

### 5-2. 클라이언트 그룹 등록

클라이언트는 `@ImportHttpServices(group = "payment", types = PaymentClient.class)`로 그룹 단위로 등록하고, 같은 그룹 이름을 최상위 `internal-api.groups`와 `spring.http.serviceclient.<그룹>.base-url` 설정에 맞춥니다.

내부 키는 `${INTERNAL_API_KEY:}`처럼 빈 기본값으로 받고, 내부 그룹의 키가 비어 있으면 애플리케이션 시작 시 실패하도록 처리했습니다.

### 5-3. common-web이 처리하는 것

| 항목 | 동작 |
| --- | --- |
| `X-Internal-Key` | 내부 API 그룹에만 전달 |
| `Authorization` | 사용자 요청에서 호출하면 JWT 전달 |
| 타임아웃 | 연결 1초, 응답 3초 기본값 |
| 재시도 | 연결 실패 시 1회 재시도 |
| 예외 처리 | 내부 호출 실패를 공통 예외로 변환 |

외부 API(토스 등)는 내부 그룹에 등록하지 않습니다. `Idempotency-Key`는 자동 생성하지 않고, 주문 ID 등 업무 기준으로 정한 값을 호출하는 쪽에서 전달합니다.

### 5-4. 실패 처리

| 상황 | 예외 | 기본 응답 |
| --- | --- | --- |
| 연결 실패 | `InternalApiUnavailableException` | 503 |
| 상대 서비스가 503 응답 | `InternalApiErrorException` | 503 |
| 응답 시간 초과·연결 중단 | `InternalApiResultUnknownException` | 504 |
| 기타 HTTP 오류 | `InternalApiErrorException` | 공통 처리 또는 업무 예외 변환 |

응답 시간 초과는 요청이 실제로 처리됐을 수도 있는 상태이므로 별도 예외로 구분했습니다. 결제·환불 같은 작업에서는 이 경우를 실패로 확정하고 바로 재시도하지 않아야 합니다.

</details>

---

<a name="section-6"></a>

<details>
<summary><h2>6. 공통 모듈 구성 규칙</h2></summary>

### 6-1. 라이브러리 모듈

공통 모듈은 `common/` 아래에 두고 `settings.gradle`에 등록하며, 사용하는 서비스만 프로젝트 의존성으로 추가합니다. 실행 애플리케이션이 아니므로 `java-library`를 사용하고 Spring Boot 플러그인은 적용하지 않습니다.

### 6-2. 의존성 구분

| 선언 | 사용 기준 |
| --- | --- |
| `api` | 공통 모듈의 공개 타입이 다른 의존성의 클래스를 사용하는 경우 |
| `implementation` | 모듈 내부 구현에서만 필요한 경우 |
| `compileOnly` | 컴파일 시에만 필요한 경우 |
| `runtimeOnly` | 실행 시에만 필요한 경우 |
| `testImplementation` | 테스트에서 필요한 경우 |
| `testRuntimeOnly` | 테스트 실행기에 필요한 경우 |

### 6-3. 자동 설정

서비스가 별도 설정 없이 공통 기능을 사용해야 하는 경우 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`에 `@AutoConfiguration` 클래스를 등록합니다. 설정 기본값을 애플리케이션 초기 단계에 등록해야 한다면 `EnvironmentPostProcessor`를 검토합니다.

### 6-4. 검증 범위

공통 모듈 변경은 여러 서비스에 영향을 줄 수 있으므로 해당 모듈 빌드에서 끝내지 않고 전체 프로젝트 빌드·테스트(`./gradlew clean build`)까지 확인하도록 했습니다.

</details>

---

<a name="section-7"></a>

<details>
<summary><h2>7. 남은 한계</h2></summary>

문서 기준 시점에 남아 있던 구조적 한계입니다.

- 받는 서비스에 `/internal/**` 내부 키 검증 필터가 없어, 스케줄러나 Kafka 리스너가 사용자 토큰 없이 내부 API를 호출하면 401이 발생할 수 있었습니다.
- 내부 키 환경변수 검증이 충분하지 않았고, 응답 본문을 읽는 중 발생한 오류는 공통 예외로 변환되지 않아 호출 서비스에서 추가 처리했습니다.
- Gateway(#229)의 JWT 1차 검증, 블랙리스트, 회원 단위 토큰 폐기, RateLimiter는 아직 적용 전이었습니다.
- common-messaging(EventEnvelope · Outbox · DLT · 토픽 상수)이 없어 Kafka 이벤트 기반 연동은 후속 작업이었습니다.
- 팀 문서(ADR 0011)의 Resilience4j 미사용 결정과 common-web의 Retry 구현이 달라 구현 또는 문서 정리가 필요했습니다.
- 반복되는 Gradle 설정은 공통화하지 않았고, 루트 `src/`는 서비스 이전 완료 후 제거할 예정이었습니다.

</details>

---

<a name="references"></a>

<details>
<summary><h2>참고</h2></summary>

- **설계·정책:** `docs/`
- **기존 모놀리스:** `modulith-final`
- **서비스 이전 예시:** member PR #312
- **내부 API 클라이언트 사용 예시:** market PR #311
- **환경변수 목록:** `docs/reference/env-vars.md`

</details>
