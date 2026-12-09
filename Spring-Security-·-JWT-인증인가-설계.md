
Spring Modulith 기반 모듈러 모놀리스에서 MSA로 전환하며 변경한 인증·인가 구조와 기술적 의사결정 기록

> **담당 범위:** 회원 서비스, 공통 인증·인가 기반, 공통 모듈 구성
>
> **정리 기준일:** 2026.11.24
>
> **세미 코드:** [`modulith-final`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/modulith-final)
>
> **파이널 코드:** develop [`adbe097`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/adbe097f19a73d5e54dad1555ef7e8e597bfb23f)

## 요약

| | |
|---|---|
| 문제 | member가 발급한 JWT를 Gateway와 다른 서비스에서도 검증해야 했고, 로그아웃 후에도 Access Token을 만료 시점까지 사용할 수 있었습니다. |
| 선택 | RS256 개인키는 member만 보유하는 Gateway·서비스 이중 검증과, 블랙리스트·회원 단위 폐기 시각·인증 버전 기반 폐기를 설계했습니다. |
| 결과 | 검증 서비스가 서명 키를 보유하지 않게 됐고, 모든 기기 로그아웃과 Redis 기록에 실패한 폐기 작업의 재처리를 지원하게 됐습니다. |
| 검증 | PR #271에서 테스트 49개, PR #455에서 member 전체 테스트 287개가 통과했고 발급·폐기 동시 실행과 재처리를 통합 테스트로 검증했습니다. |
| 관련 PR | [#21](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/21) · [#271](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/271) · [#443](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/443) · [#455](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/455) |

세미 프로젝트에서는 Spring Security와 JWT를 기반으로 공통 인증·인가 구조를 설계하고 회원가입·로그인·토큰 재발급·소셜 로그인을 구현했습니다.

파이널 프로젝트에서는 서비스를 분리하면서 JWT 서명 방식과 검증 위치를 변경하고, 기존 Access Token의 폐기와 인증 관련 동시 요청 처리 등을 보완했습니다.

이 문서에서는 설계 당시의 문제, 고려한 대안, 선택한 방식과 이유, 실제 검증 내용 및 구현의 한계를 중심으로 정리합니다.

## 목차

1. [프로젝트 배경 및 인증 구조 변화](#section-1)
2. [Access Token과 Refresh Token 설계](#section-2)
3. [RS256 전환 및 JWT 이중 검증](#section-3)
4. [회원 단위 토큰 폐기와 동시성 제어](#section-4)
5. [계좌번호 암호화 및 HMAC 중복 검증](#section-5)
6. [회원 탈퇴와 카카오 연결 해제](#section-6)
7. [회원 정보 제공 방식과 Outbox 전환](#section-7)
8. [인증 정책 및 보안 강화](#section-8)
9. [구현의 한계 및 후속 개선 사항](#section-9)
10. [부록 — 인증 규격 및 구현 이력](#section-10)

---

<a name="section-1"></a>

<details>
<summary><h2>1. 프로젝트 배경 및 인증 구조 변화</h2></summary>

### 1-1. 세미 프로젝트

세미 프로젝트는 Spring Modulith 기반 모듈러 모놀리스로 구성했습니다.

하나의 애플리케이션 안에서 member · product · market · payment · settlement · notification 모듈이 동작하며, 공통 인증·인가 기능을 `common.security`에서 제공했습니다.

초기 인프라는 교육 과정에서 제공하는 AWS 리소스 범위에 맞춰 구성했습니다.

| 항목 | 초기 제공 범위 |
| --- | --- |
| EC2 | 1대, 최대 t3.large |
| EBS | gp3, 최대 50GB |
| VPC | 1개 |
| Elastic IP | 인스턴스당 1개 |
| S3 | 버킷 1개 |

PostgreSQL과 Redis는 EC2에서 Docker로 실행했습니다.

초기에는 도메인 사용이 어려워 HTTPS 미적용을 전제로 설계했으나, 실제 세미 프로젝트 배포 시에는 도메인과 HTTPS를 적용했습니다.

### 1-2. 파이널 프로젝트

기존 기능을 유지하면서 각 모듈을 독립 서비스로 분리했습니다.

서비스 분리에 따라 다음 항목을 변경하거나 새로 결정해야 했습니다.

- JWT 발급과 검증을 어느 서비스에서 수행할 것인가
- 각 서비스가 인증 정보를 어떻게 얻을 것인가
- 로그아웃·비밀번호 변경·탈퇴 이후 기존 토큰을 어떻게 폐기할 것인가
- 회원 정보와 민감 정보를 다른 서비스에 어떻게 제공할 것인가
- 서비스 간 내부 API를 어떻게 인증할 것인가

파이널 프로젝트는 [저장소의 배포 문서](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/infra/deploy.md) 기준 앱 서버(t3.large)와 데이터 서버(t3.medium) 2대로 구성했습니다.

외부 요청은 Nginx와 Spring Cloud Gateway를 거쳐 각 서비스로 전달되며, Gateway와 member는 인증 관련 Redis를 함께 사용합니다.

### 1-3. 주요 변경 사항

| 항목 | 세미 | 파이널 |
| --- | --- | --- |
| 아키텍처 | Modular Monolith | MSA |
| JWT 서명 | HS256 | RS256 |
| JWT 검증 | 단일 애플리케이션 | Gateway 1차 + 서비스 2차 |
| Refresh 저장 | 토큰 해시 → 회원 ID | 토큰 해시 → 회원 ID·인증 버전 |
| 로그아웃 | Refresh 폐기 | Refresh 폐기 + Access 블랙리스트 |
| 모든 기기 로그아웃 | 없음 | 회원 단위 폐기 |
| 회원 정보 제공 | MemberQuery | 이벤트 기반 복제본 |
| 계좌 정보 제공 | MemberQuery | 내부 API |
| 이벤트 발행 | 커밋 후 Kafka 직접 발행 | Transactional Outbox |
| 서비스 간 인증 | 모듈 내부 호출 | X-Internal-Key |

### 1-4. 설계 및 구현 담당 범위

Gateway 도입과 서비스 분리는 팀에서 결정했습니다.

그 위에서 동작하는 RS256 기반 JWT 이중 검증 구조와 토큰 폐기 방식은 직접 설계했으며, 해당 결정은 ADR 0001과 ADR 0010에 기록되어 있습니다.

이후 회원 단위 토큰 폐기 과정에서 발생할 수 있는 동시성 및 장애 복구 문제를 추가로 검토하여 ADR 0022를 작성했습니다.

회원 서비스의 토큰 발급·폐기와 공통 보안 모듈을 직접 구현했으며, Gateway 담당자는 해당 설계에 맞춰 Gateway의 1차 검증과 폐기 기록 확인을 구현했습니다.

| 구분 | 담당 범위 |
| --- | --- |
| 세미 Spring Security JWT 인증 기반 | 직접 설계·구현 |
| Access·Refresh·Signup Token 관리 | 직접 설계·구현 |
| RS256 이중 검증 구조 | 직접 설계, 팀 정책으로 확정 |
| 토큰 폐기 방식 | 직접 설계·구현 |
| 공통 보안 모듈 분리 | 직접 구현 |
| 개별 서비스의 JWT 검증 기반 | 직접 구현 |
| Gateway JWT 1차 검증 및 요청 수 제한 | Gateway 담당자 구현 |
| 계좌 정보 제공 방식 | 결제 담당자와 협의 |
| Outbox 적용 정책 | 팀 회의에서 결정 |
| 서비스별 회원 복제본 | 각 서비스 담당자 구현 |

#### 관련 기록

- [PR #21 Spring Security JWT 인증 기반 구성](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/21)
- [ADR 0001 — Gateway와 RS256 이중 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0001-scg-rs256-double-validation.md)
- [ADR 0010 — 토큰 폐기 방식](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0010-token-revocation-keys.md)
- [PR #271 common-security 분리 및 RS256 공개키 토큰 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/271)
- [PR #320 API Gateway 구성 및 JWT 1차 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/320)

</details>

---

<a name="section-2"></a>

<details>
<summary><h2>2. Access Token과 Refresh Token 설계</h2></summary>

### 2-1. 토큰의 역할 분리

일반 API 인증, 로그인 유지, 소셜 신규 회원가입에 필요한 토큰을 구분했습니다.

| 구분 | 형태 | 용도 |
| --- | --- | --- |
| Access Token | JWT | 일반 API 인증 |
| Refresh Token | 랜덤 문자열(Opaque Token) | Access Token 재발급 |
| Signup Token | JWT | 소셜 신규 회원가입 |

Access Token에는 회원 ID, 권한, 토큰 유형을 포함합니다.

Signup Token은 소셜 로그인 이후 추가 정보 입력이 필요한 신규 회원에게 발급합니다.

일반 API 인증에 사용할 수 없도록 JWT 인증 필터에서 `type == ACCESS`인 토큰만 처리하고, 소셜 회원가입 API에서 Signup Token을 별도로 검증합니다.

### 2-2. Refresh Token을 JWT로 만들지 않은 이유

Refresh Token은 일반 API에서 회원 정보와 권한을 전달하는 용도가 아니라 새로운 Access Token을 발급받기 위한 토큰입니다.

재발급에 사용한 Refresh Token을 즉시 폐기하는 Rotation 정책을 적용하려면, Refresh Token을 JWT로 구성하더라도 이미 사용했거나 폐기한 토큰인지 확인하기 위한 서버 측 상태 관리가 필요합니다.

또한 재발급 과정에서 회원의 현재 권한을 DB에서 다시 조회하므로 Refresh Token 자체에 회원 정보나 권한을 담을 필요가 없었습니다.

| 방식 | 고려 사항 |
| --- | --- |
| JWT Refresh Token | 토큰 자체의 서명 검증은 가능하지만 Rotation과 폐기 여부 확인을 위한 서버 저장소가 여전히 필요함 |
| 랜덤 문자열 Refresh Token | 서버 저장소에서 토큰의 유효 여부와 소유 회원을 직접 확인 |

따라서 토큰 자체에 Claim을 포함하는 JWT보다 랜덤 문자열을 사용하고 Redis에서 유효 여부를 관리하는 방식을 선택했습니다.

Refresh Token은 SecureRandom으로 생성한 32바이트 랜덤 값을 Base64url 형식으로 인코딩하여 사용합니다.

### 2-3. Redis 키 설계

초기 팀 가이드에서는 회원 ID와 토큰 ID를 조합하는 Redis 키 구조를 제시했습니다.

로그인 API를 구현하면서 재발급과 로그아웃 요청에 필요한 정보, Redis 조회 방식, 토큰 폐기 방법을 고려하여 다른 키 구조를 선택했습니다.

| 비교 항목 | 회원 ID + 토큰 ID | 토큰 해시 |
| --- | --- | --- |
| 키 형태 | `auth:refresh:{memberId}:{tokenId}` | `auth:refresh:{SHA256(token)}` |
| 키 조회 | 회원 ID와 토큰 ID 필요 | Refresh Token만 필요 |
| Access Token 없이 조회 | 별도 식별 방식 필요 | 가능 |
| 토큰 조회·삭제 | 회원 및 토큰 식별 이후 수행 | 해시로 키를 직접 찾아 GETDEL 가능 |
| 회원별 전체 토큰 관리 | 회원 ID를 기준으로 구성 가능 | 별도 회원별 목록 필요 |

세미 프로젝트에서는 다음 구조를 사용했습니다.

```text
Key   : auth:refresh:{SHA256(refreshToken)}
Value : memberId
TTL   : Refresh Token 유효기간
```

선택한 이유는 다음과 같습니다.

- 쿠키로 전달받은 Refresh Token을 해시하면 Redis 키를 바로 찾을 수 있습니다.
- Access Token이 없거나 만료된 상태에서도 재발급·로그아웃이 가능합니다.
- `GETDEL` 한 번으로 토큰 조회와 삭제를 수행할 수 있습니다.
- Refresh Token 원문을 Redis에 저장하지 않습니다.

기존 팀 가이드와 다른 구조를 사용한 이유를 팀에 공유했습니다.

회원 단위로 모든 로그인 세션을 폐기해야 하는 요구 사항이 생기면 회원별 Refresh Token 목록을 별도로 추가하기로 했습니다.

파이널에서는 실제로 회원 단위 토큰 폐기 기능을 구현하면서 기존 키 구조를 유지하고 회원별 Set을 추가했습니다.

```text
auth:refresh:{토큰 해시}
  → {memberId}:{인증 버전}

auth:refresh-set:{memberId}
  → Refresh Token 해시 Set
```

기존 토큰 해시 기반의 조회 방식을 유지하면서 회원 단위 토큰 관리에 필요한 정보를 추가한 형태입니다.

#### 관련 작업

- [#56 로그인 API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/56)
- [PR #443 회원별 Refresh 목록·로그아웃 Access 블랙리스트](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/443)

### 2-4. Refresh Token Rotation

동일한 Refresh Token을 반복해서 사용할 수 없도록 재발급에 사용한 토큰은 폐기하고 새로운 Refresh Token을 발급합니다.

세미 프로젝트에서는 Redis `GETDEL`을 사용해 기존 토큰의 조회와 삭제를 한 번에 처리했습니다.

```text
POST /api/v1/auth/reissue
    ↓
Refresh 쿠키에서 토큰 추출
    ↓
SHA-256 해시 계산
    ↓
Redis GETDEL
    ↓
회원 조회 및 현재 권한 확인
    ↓
새 Access Token 발급
새 Refresh Token 발급
```

조회와 삭제를 별도로 실행하면 동일한 토큰을 사용하는 두 요청이 모두 조회에 성공할 수 있습니다.

`GETDEL`은 조회와 삭제를 하나의 Redis 명령으로 처리하므로 먼저 토큰을 가져간 요청만 재발급을 진행할 수 있습니다.

파이널에서는 회원별 Refresh 목록을 추가하면서 토큰 소비와 목록 갱신을 Lua 스크립트로 함께 처리하도록 변경했습니다.

Lua 스크립트 실행 중에는 다른 Redis 명령이 개입하지 않지만, 실행 중 오류가 발생했을 때 이미 수행한 변경을 자동으로 롤백하는 것은 아닙니다.

### 2-5. 재발급 시 권한 확인

재발급에서는 기존 Access Token의 권한을 그대로 사용하지 않고 DB에서 현재 회원 권한을 조회합니다.

예를 들어 MEMBER가 판매자로 등록한 이후 토큰을 재발급하면 현재 권한인 SELLER가 새로운 Access Token에 반영됩니다.

이미 발급된 Access Token에 포함된 권한이 자동으로 변경되는 것은 아니므로, 변경된 권한을 토큰에 반영하려면 재발급 또는 재로그인이 필요합니다.

### 2-6. 토큰 전달 방식과 유효기간

| 구분 | 전달 방식 | 유효기간 |
| --- | --- | --- |
| Access Token | 응답 body → Authorization: Bearer | 30분 |
| Refresh Token | Set-Cookie → HttpOnly 쿠키 | 1일 |
| Signup Token | 소셜 콜백 URL fragment → Authorization: Bearer | 10분 |

Refresh 쿠키에는 다음 설정을 사용했습니다.

- HttpOnly
- SameSite=Lax
- Path=/api/v1/auth
- Secure는 배포 환경에 따라 설정

소셜 신규 회원의 Signup Token은 URL query가 아닌 fragment로 전달합니다.

URL fragment는 HTTP 요청 URL에 포함되지 않으므로 일반적인 서버 접근 로그에 토큰이 전달되는 것을 방지할 수 있습니다.

다만 브라우저와 프론트엔드 JavaScript에서는 fragment에 접근할 수 있으므로 모든 토큰 노출 가능성을 제거하는 방식은 아닙니다.

Refresh Token의 초기 유효기간은 3시간이었습니다.

2026.10.12 팀 회의에서 테스트 과정에서 3시간이 짧다는 의견에 따라 유효기간을 1일로 변경했습니다.

Redis TTL과 쿠키 Max-Age는 공통 상수를 사용하여 함께 관리합니다.

관련 작업: [#75 Refresh Token 만료 시간 1일로 변경](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/75)

### 2-7. 검증

#### 세미 프로젝트

로그인 성공·실패 사례의 서비스 테스트를 작성하고 Controller 동작은 curl로 확인했습니다.

토큰 재발급 및 로그아웃 구현 이후 다음 요청을 직접 확인했습니다.

| 요청 | 확인 결과 |
| --- | --- |
| 유효한 Refresh로 재발급 | 200, 새로운 Access·Refresh 발급 |
| 사용한 Refresh로 다시 재발급 | 401 INVALID_REFRESH_TOKEN |
| 쿠키 없이 재발급 | 401 |
| 로그아웃 | 200, Refresh 쿠키 만료 |
| 로그아웃한 Refresh로 재발급 | 401 INVALID_REFRESH_TOKEN |
| 쿠키 없이 로그아웃 | 200 |

Refresh Token 유효기간을 1일로 변경한 이후에는 로그인·재발급 응답의 `Max-Age=86400`과 Redis TTL이 약 86400초로 설정되는 것을 확인했습니다.

#### 파이널 프로젝트

회원별 Refresh 목록을 추가한 이후 실제 Redis를 사용하는 테스트로 다음 동작을 검증했습니다.

- Refresh 키 및 회원별 목록 저장
- Redis TTL 설정
- 동일 Refresh Token을 꺼낼 때 한 요청만 성공
- 회원별 토큰 삭제 시 다른 회원의 토큰 유지
- 목록 조회 이후 새로 발급된 토큰 유지
- 유효한 Access Token의 블랙리스트 등록
- 잘못된 Access Token으로 로그아웃을 요청해도 Refresh 폐기 가능

이후 발급과 폐기의 경쟁 상황을 검증하는 통합 테스트도 추가했습니다.

초기 동시 꺼내기 테스트는 두 요청의 시작 시점을 맞추었지만 Redis 내부 실행이 실제로 겹치는 것까지 보장하지는 않습니다.

실행 순서와 관계없이 한 요청만 토큰을 소비할 수 있는지를 확인했습니다.

#### 관련 PR

- [PR #72 토큰 재발급 API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/72)
- [PR #73 로그아웃 API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/73)
- [PR #443 회원별 Refresh 목록 및 Access 블랙리스트](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/443)

#### 테스트 코드

- [TokenReissueServiceTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/test/java/com/justcommit/backend/member/auth/application/TokenReissueServiceTest.java)
- [RefreshTokenRedisStoreTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/test/java/com/justcommit/backend/member/auth/infrastructure/redis/RefreshTokenRedisStoreTest.java)

### 2-8. 구현의 한계

Refresh 키가 만료되어도 회원별 Set의 해시가 자동으로 제거되지는 않습니다.

새로운 Refresh Token이 계속 발급되면 Set의 TTL도 갱신되므로 만료된 토큰의 해시가 장기간 남을 수 있습니다.

현재 구현에는 만료된 Refresh Token의 해시를 회원별 Set에서 주기적으로 정리하는 별도의 작업이 없습니다.

실제 회원별 Set의 크기와 메모리 사용량도 별도로 측정하지 않았습니다.

또한 현재 Lua 스크립트는 Redis 단일 인스턴스 구성을 전제로 합니다.

Redis Cluster로 전환할 경우 여러 키를 사용하는 Lua 스크립트가 동일한 해시 슬롯에서 실행될 수 있도록 키 구조와 다중 키 처리 방식을 다시 검토해야 합니다.

</details>

---

<a name="section-3"></a>

<details open>
<summary><h2>3. RS256 전환 및 JWT 이중 검증</h2></summary>

### 3-1. 기존 구조의 변경 필요성

세미 프로젝트에서는 하나의 애플리케이션에서 HS256으로 JWT를 발급하고 검증했습니다.

MSA로 전환하면서 member에서 발급한 JWT를 Gateway와 다른 서비스에서도 검증할 수 있어야 했습니다.

기존 HS256 방식을 유지하려면 JWT를 검증하는 서비스에도 동일한 비밀키를 전달해야 합니다.

이 경우 검증만 필요한 서비스도 JWT 서명에 사용할 수 있는 키를 보유하게 됩니다.

### 3-2. 고려한 대안

2026.11.02 인증 구조를 직접 설계하면서 다음 방식을 비교했습니다. 해당 결정은 ADR 0001에 기록되어 있습니다.

| 대안 | 고려 사항 |
| --- | --- |
| Gateway만 검증하고 회원 정보를 헤더로 전달 | Gateway를 우회할 수 있다면 사용자 식별 헤더를 위조할 수 있음 |
| HS256 비밀키 공유 | 모든 검증 서비스가 토큰을 발급할 수 있는 비밀키를 보유 |
| RS256 이중 검증 | member는 개인키로 발급하고 Gateway와 서비스는 공개키로 검증 |
| JWKS를 통한 공개키 제공 | 현재는 하나의 공개키를 사용하므로 환경변수로 전달하는 방식으로도 구성 가능 |

초기에는 Gateway에서만 JWT를 검증하고 회원 정보를 헤더로 전달하는 방식도 고려했습니다.

하지만 서비스 포트의 외부 노출 가능성을 완전히 배제할 수 없으므로 개별 서비스에서도 토큰을 다시 검증하도록 결정했습니다.

### 3-3. 선택한 구조

RS256을 사용하고 Gateway와 각 서비스에서 JWT를 이중 검증하는 구조를 설계했습니다.

```mermaid
flowchart TD
    M["member<br/>RS256 개인키 보유"]
    C["Client"]
    G["Gateway<br/>RS256 공개키"]
    S["Service<br/>RS256 공개키"]
    R[("Redis<br/>토큰 폐기 기록")]

    M -->|Access Token 발급| C
    C -->|Authorization Bearer JWT| G

    G --> G1["1차 검증<br/>서명 · 만료 · 토큰 유형"]
    G1 --> G2["블랙리스트 및<br/>회원 단위 폐기 확인"]
    G2 -. 조회 .-> R

    G2 -->|검증 통과 및 원본 JWT 전달| S

    S --> S1["2차 검증<br/>서명 · 만료 · 토큰 유형"]
    S1 --> S2["회원 ID 및 권한 추출"]
    S2 --> S3["SecurityContext 구성"]
```

위 그림은 인증이 필요한 일반 API 요청이 각 검증 단계를 정상적으로 통과하는 흐름을 나타낸 것입니다.

검증에 실패하면 다음 단계로 전달하지 않고 해당 인증 실패 응답을 반환합니다.

| 구분 | member | Gateway | 개별 서비스 |
| --- | --- | --- | --- |
| 개인키 | 보유 | 없음 | 없음 |
| 공개키 | 보유 | 보유 | 보유 |
| JWT 발급 | 담당 | - | - |
| JWT 검증 | 담당 | 1차 | 2차 |
| 토큰 폐기 기록 확인 | 폐기 정보 생성 및 관리 | 담당 | 수행하지 않음 |

JWT를 발급할 수 있는 개인키는 member만 보유합니다.

Gateway는 회원 ID와 권한을 별도 `X-User-*` 헤더로 전달하지 않고 검증한 원본 JWT를 그대로 전달합니다.

각 서비스는 전달받은 토큰을 다시 검증하여 인증 정보를 구성합니다.

서비스 포트가 실수로 노출되더라도 사용자 식별 헤더를 위조하거나 잘못된 서명의 JWT를 전달하는 것만으로 인증을 통과하지 못하도록 구성했습니다.

다만 블랙리스트와 회원 단위 폐기 기록은 Gateway에서만 확인합니다.

따라서 서비스의 2차 검증이 Gateway의 모든 인증 정책을 대신하는 것은 아닙니다.

유효한 서명을 가진 폐기 토큰이 Gateway를 우회하여 개별 서비스에 직접 전달된다면 2차 JWT 검증만으로 해당 토큰의 폐기 여부를 확인할 수 없습니다.

이를 방지하려면 외부 요청이 반드시 Gateway를 경유하도록 네트워크 접근을 제한해야 합니다.

### 3-4. 공통 보안 모듈 분리

Gateway는 WebFlux 기반이고 개별 Spring Boot 서비스는 Servlet 기반이므로, JWT 검증 로직이 특정 웹 스택에 의존하지 않도록 보안 공통 모듈을 분리했습니다.

| 모듈 | 역할 |
| --- | --- |
| common-security-core | JWT 검증, AuthMember, TokenException, TokenType |
| common-security-servlet | 서비스용 JWT 필터, 공통 Security 설정, 인증 실패 응답, 내부 API 키 검증 |

기존 공통 보안 코드를 이동하면서 패키지 경로를 유지하여 서비스 코드의 import 변경을 줄였습니다.

공통 모듈에는 JWT 검증과 인증 실패 처리 등 공통 기능을 두고 각 서비스는 자신의 공개 경로와 접근 권한을 정의합니다.

Controller에서는 세미 프로젝트와 동일하게 `@AuthenticationPrincipal AuthMember`를 사용합니다.

```java
Long memberId = authMember.memberId();
```

JWT 공개키는 환경변수로 주입하며, 키가 없거나 형식이 잘못됐거나 RSA 키 길이가 2048비트 미만이면 애플리케이션 시작에 실패하도록 구성했습니다.

기존 HS256 토큰은 RS256 검증에서 거절합니다.

### 3-5. 검증

#### 세미 인증 기반 — PR #21

- JwtProviderTest 8개 통과
- ModulithArchitectureTest 통과
- 토큰 없이 인증 필요 경로 호출 → 401 UNAUTHORIZED
- 잘못된 토큰으로 호출 → 401 INVALID_TOKEN

당시 권한이 필요한 URL이 아직 없었기 때문에 실제 HTTP 요청을 통한 403 검증은 이후 작업으로 남겼습니다.

#### 인증 필수 경로 전환 — PR #96

인증 기능이 머지된 이후 기본 정책을 `anyRequest().authenticated()`로 전환하고 다음 사항을 확인했습니다.

| 요청 | 확인 결과 |
| --- | --- |
| 토큰 없이 판매자 등록 | 401 |
| 토큰 없이 지갑 조회 | 401 |
| 비회원 상품·품종 조회 | 200 |
| 유효한 토큰으로 지갑 조회 | 인증 통과 후 서비스 응답 |
| 인증 실패 응답 | OAuth2 로그인 리다이렉트가 아닌 JSON 401 |

전체 테스트도 통과했습니다.

#### RS256 공통 보안 모듈 — PR #271

`./gradlew clean build`를 실행하여 테스트 49개가 통과하는 것을 확인했습니다.

보안 core 테스트 8개, servlet 테스트 15개가 포함됐으며 건너뛴 테스트는 없었습니다.

별도로 RSA 키 쌍을 생성하고 member를 실행하여 curl로 10가지 요청을 확인했습니다.

- 토큰 없음 → 401 UNAUTHORIZED
- 만료된 토큰 → 401 TOKEN_EXPIRED
- Signup Token 및 위조 토큰 → 401 INVALID_TOKEN
- 정상 Access Token → 인증 통과
- 공개 경로 → 인증 없이 접근 가능
- HTTP Basic 및 Form Login → 401
- 세션 쿠키 미발급

당시 member에는 일부 Controller가 아직 구현되지 않았으므로, 인증을 통과한 요청이 404를 반환한 경우에는 보안 필터 통과 여부까지만 확인했습니다.

403은 실제 권한 경로에 대한 HTTP 요청 대신 AccessDeniedHandler 테스트로 확인했습니다.

#### 관련 기록

- [ADR 0001 — Gateway와 RS256 이중 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0001-scg-rs256-double-validation.md)
- [PR #21 Spring Security JWT 인증 기반](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/21)
- [PR #96 인증 필수 전환](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/96)
- [PR #271 common-security 분리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/271)
- [PR #320 Gateway 구성](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/320)

### 3-6. 남은 한계

공개키는 환경변수로 전달하며 JWKS는 사용하지 않습니다.

현재 구조에서는 기존 토큰을 계속 검증하면서 새로운 키로 전환하기 위한 별도의 키 교체 절차가 구현되어 있지 않습니다.

키 교체 과정에서 기존 Access Token의 검증이 실패할 수 있으므로 회원의 재로그인이 필요할 수 있습니다.

KMS를 통한 키 관리 역시 구현 범위에서 제외했습니다.

</details>

---

<a name="section-4"></a>

<details open>
<summary><h2>4. 회원 단위 토큰 폐기와 동시성 제어</h2></summary>

### 4-1. 세미 프로젝트의 로그아웃 한계

세미 프로젝트에서는 로그아웃 시 Redis의 Refresh Token을 삭제하고 Refresh 쿠키를 만료했습니다.

이미 발급된 Access Token은 별도로 폐기하지 않았기 때문에 로그아웃 이후에도 만료 시점까지 사용할 수 있었습니다.

파이널에서는 일반 로그아웃뿐 아니라 회원 탈퇴, 비밀번호 변경, 비밀번호 재설정, 카카오 연결 해제 시 기존 인증 정보도 폐기할 필요가 있었습니다.

### 4-2. 토큰 폐기 방식 비교

2026.11.03 토큰 폐기 방식을 직접 설계했으며, 해당 결정은 ADR 0010에 기록되어 있습니다.

| 대안 | 고려 사항 |
| --- | --- |
| Access Token 만료까지 허용 | 탈퇴 이후에도 기존 Access Token이 남은 수명 동안 유효 |
| 모든 Access Token을 Redis에 저장 | 발급한 토큰 전체에 대한 저장 및 관리 필요 |
| 로그아웃한 토큰만 블랙리스트 등록 | 개별 토큰 폐기 가능 |
| 회원 단위 폐기 시각 기록 | 회원당 하나의 키로 기존 여러 기기의 Access Token을 폐기 가능 |

일반 로그아웃과 회원 단위 폐기는 요구 사항이 다르므로 두 방식을 함께 사용하도록 결정했습니다.

| 구분 | Redis 키 | 값 |
| --- | --- | --- |
| 일반 로그아웃 | `auth:blacklist:{토큰 해시}` | 1 |
| 모든 기기 로그아웃 | `auth:revoked-member:{memberId}` | 폐기 시각 |

일반 로그아웃에서는 전달받은 유효한 Access Token을 블랙리스트에 등록합니다.

블랙리스트는 해당 토큰의 남은 수명만큼 유지합니다.

회원 단위 폐기에서는 기존 Access Token의 발급 시각과 회원의 폐기 시각을 비교합니다.

```text
Access Token의 iat <= 회원 폐기 시각
→ 인증 거절
```

Gateway가 두 폐기 기록을 확인하도록 인증 정책을 정했습니다.

### 4-3. 단순 폐기 시각만으로 해결되지 않는 문제

폐기 시각을 Redis에 기록하는 구조를 결정한 이후 다음 문제가 남았습니다.

| 문제 | 발생 가능한 상황 |
| --- | --- |
| 토큰 발급과 폐기 경합 | 기존 인증 상태로 발급이 진행되는 동안 비밀번호 변경이나 탈퇴 발생 |
| 서버 간 시각 차이 | Access 발급 시각과 폐기 시각의 순서가 달라질 수 있음 |
| Redis 기록 실패 | 회원 정보는 변경됐지만 기존 Access Token이 계속 통과 |
| Refresh 삭제 실패 | 폐기된 Refresh Token이 Redis에 남음 |

이 문제를 보완하기 위해 인증 버전, 회원 행 잠금, DB 시각 및 폐기 작업 재처리를 추가로 설계했습니다.

세부 결정 사항은 2026.11.15 ADR 0022에 정리했습니다.

### 4-4. 인증 버전

회원의 `token_version`을 Refresh Token 저장 값에 함께 기록합니다.

비밀번호 변경이나 탈퇴 등 인증 정보를 폐기해야 하는 작업에서는 인증 버전을 증가시킵니다.

```text
폐기 전

DB token_version = 3
Refresh Token    = memberId:3

폐기 후

DB token_version = 4
기존 Refresh     = memberId:3

→ 인증 버전 불일치로 재발급 거절
```

기존 Refresh Token 삭제에 실패하더라도 재발급 과정에서 DB의 현재 인증 버전을 확인하므로 이전 버전으로 재발급할 수 없습니다.

JPA의 `@Version`을 인증 버전으로 사용하는 방식은 채택하지 않았습니다.

인증과 무관한 회원 정보 수정까지 버전이 증가하면 Refresh Token이 불필요하게 무효화될 수 있기 때문입니다.

### 4-5. 회원 행 잠금과 DB 시각

로그인, 기존 소셜 회원 로그인, 재발급 및 인증 폐기가 같은 회원 행을 잠그도록 구성했습니다.

회원 행 잠금은 발급과 폐기의 처리 순서를 정하는 데 사용합니다.

Access Token 발급 시각과 폐기 시각은 서로 다른 앱 서버의 시계가 아니라 DB의 `clock_timestamp()`를 사용합니다.

| 고려한 방식 | 선택하지 않은 이유 |
| --- | --- |
| 애플리케이션 서버 시각 사용 | 서버 간 시계 차이가 발급·폐기 순서 비교에 영향을 줄 수 있음 |
| 인증과 무관한 작업까지 JPA Version 공유 | 불필요한 인증 버전 증가 |
| 폐기 시 회원의 Refresh 전부 삭제 | 폐기 이후 새로 로그인해 발급받은 정상 토큰까지 삭제할 수 있음 |

회원 행 잠금 조회 대기 제한은 기본 3초이며 초과하면 `409 MEMBER_BUSY`를 반환합니다.

Refresh 삭제는 폐기된 인증 버전의 토큰을 대상으로 수행합니다.

폐기 작업이 먼저 잠금을 획득한 경우 이후 발급 과정은 변경된 회원 상태와 인증 버전을 확인합니다.

발급이 먼저 잠금을 획득한 경우에는 DB 시계가 역행하지 않는다는 전제에서 발급 시각이 폐기 시각보다 같거나 이전이 됩니다.

### 4-6. DB 변경과 Redis 폐기 기록

회원 정보 변경과 Redis 폐기 기록을 하나의 DB 트랜잭션으로 처리할 수는 없습니다.

커밋 전에 Redis에 폐기 시각을 먼저 기록하면 DB 트랜잭션이 롤백되더라도 정상 회원의 토큰이 폐기될 수 있습니다.

반대로 DB 커밋 이후 Redis 기록에 실패하면 기존 Access Token이 계속 사용될 수 있습니다.

따라서 회원 변경과 폐기 작업을 같은 DB 트랜잭션에 저장하고 커밋 이후 Redis에 폐기 시각을 기록하는 방식을 선택했습니다.

```mermaid
flowchart TD
    subgraph TX["PostgreSQL 트랜잭션"]
        A["회원 정보 변경"]
        B["인증 버전 증가"]
        C["MEMBER_TOKEN_REVOCATION 저장"]

        A --> B --> C
    end

    C --> D{"DB 커밋 결과"}

    D -->|커밋 성공| E["Redis 폐기 처리"]
    D -->|롤백 확인| X["기존 예외 전달"]
    D -->|결과 불명| Y["RevocationOutcomeUnknownException"]

    E --> F{"Redis 폐기 기록 확인"}

    F -->|확인 성공| G["COMPLETED"]
    F -->|실패 또는 미확인| H["PENDING"]

    H --> I["재처리 스케줄러"]
    I --> J{"보관 기한 경과 여부"}

    J -->|경과| G
    J -->|미경과| E
```

위 그림은 회원 변경 트랜잭션과 커밋 이후의 Redis 폐기 처리, 실패한 작업의 재처리 흐름을 나타낸 것입니다.

| 결과 | 의미 |
| --- | --- |
| COMPLETED | Redis 기록 확인 또는 보관 기한 경과 |
| PENDING | DB 변경은 커밋됐지만 Redis 기록을 확인하지 못함 |
| 롤백 | 기존 예외 전달 |
| 커밋 결과 불명 | RevocationOutcomeUnknownException |

커밋 결과를 알 수 없는 경우에는 회원 변경 작업을 자동으로 다시 실행하지 않습니다.

이미 커밋된 작업을 다시 실행하면 인증 버전이 불필요하게 증가하거나 회원 변경이 중복으로 처리될 수 있기 때문입니다.

DB 커밋 이후에는 회원 상태와 인증 버전의 변경이 반영되지만 Redis 폐기 기록까지 동시에 반영되는 것은 아닙니다.

이 시간 차이에 대한 한계는 4-9에 정리했습니다.

### 4-7. 폐기 작업 재처리

Redis 기록에 실패한 폐기 작업은 DB에 남겨 재처리합니다.

| 항목 | 기준 |
| --- | --- |
| 스케줄러 확인 주기 | 10초 |
| 재처리 후보 | 다음 시도 시각이 지난 PENDING 작업 |
| 작업 확보 | FOR UPDATE SKIP LOCKED |
| 한 번의 실행 | 최대 50건 |
| 작업 임대 | 30초 |
| 실패 후 재시도 | 10초 → 30초 → 이후 1분 |
| 보관 기한 | 폐기 시각 + Access 수명 + 60초 |

재처리 과정에서 DB 행을 잠근 상태로 Redis 응답을 기다리는 방식도 고려했습니다.

외부 저장소 호출 동안 DB 트랜잭션을 유지하지 않도록 작업을 임대한 뒤 커밋하고 트랜잭션 밖에서 Redis를 호출하도록 구성했습니다.

폐기 시각은 Lua로 비교하고 갱신하여 오래된 폐기 작업이 뒤늦게 처리되더라도 새로운 폐기 시각을 덮어쓰지 않도록 했습니다.

### 4-8. 검증

PR #455에서 member 전체 테스트 287개가 통과했으며, 이후 추가한 폐기 계약 테스트도 별도로 통과했습니다.

발급과 폐기의 동시 실행, 잠금 시간 초과, Redis 기록 실패 및 재처리를 검증했습니다.

| 검증 상황 | 확인한 내용 |
| --- | --- |
| 발급이 먼저 회원 행 잠금 획득 | 이후 폐기로 기존 Refresh 재발급 거절 |
| 폐기가 먼저 잠금 획득 | 이전 비밀번호·인증 버전으로 발급 거절 |
| 같은 Refresh 동시 재발급 | 한 요청만 성공 |
| 회원 행 잠금 대기 제한 초과 | 409 MEMBER_BUSY |
| Refresh 삭제 실패 | 인증 버전 비교로 재발급 거절 |
| DB 커밋 후 Redis 기록 실패 | DB 변경 유지, 폐기 작업 PENDING |
| PENDING 작업 재처리 | 폐기 시각 기록 |
| 과거 폐기 작업의 늦은 재처리 | 최신 폐기 시각 유지 |
| 회원 변경 중 예외 | 회원 변경·인증 버전·폐기 작업 롤백 |
| 작업 임대 중 다른 스케줄러 실행 | 동일 작업 중복 확보 방지 |

member가 실제로 Redis에 기록하는 키와 폐기 시각은 통합 테스트로 검증했습니다.

Gateway에서 폐기된 Access Token을 401로 거절하는 동작은 팀의 인증 통합 검증 시나리오 [S-A08](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/testing/scenarios.md#L19)에서 확인했습니다.

#### 관련 PR

- [PR #443 회원별 Refresh 목록 및 Access 블랙리스트](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/443)
- [PR #455 회원 단위 토큰 폐기](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/455)

#### 테스트 코드

- [TokenIssueRevocationRaceIntegrationTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/test/java/com/justcommit/backend/member/auth/application/TokenIssueRevocationRaceIntegrationTest.java)
- [TokenRevocationServiceIntegrationTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/test/java/com/justcommit/backend/member/auth/application/TokenRevocationServiceIntegrationTest.java)
- [TokenRevocationRetryIntegrationTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/test/java/com/justcommit/backend/member/auth/application/TokenRevocationRetryIntegrationTest.java)

### 4-9. 구현의 한계와 개선 진행

#### DB 커밋과 Redis 기록 사이의 시간 차이

Redis에 폐기 시각을 기록하기 전까지는 기존 Access Token이 Gateway를 통과할 수 있습니다.

반면 Refresh Token은 재발급 시 현재 회원 상태와 인증 버전을 확인하므로 Redis에 기존 토큰이 남아 있더라도 이전 인증 버전의 토큰으로 재발급할 수 없습니다.

| 구분 | DB 커밋 이후 Redis 폐기 기록이 지연되는 경우 |
| --- | --- |
| Refresh Token | 현재 인증 버전 확인으로 이전 토큰의 재발급 차단 |
| Access Token | Gateway에 폐기 기록이 반영되기 전까지 통과 가능 |

재처리 스케줄러는 기록 실패를 복구하기 위한 장치이며, DB와 Redis 사이의 원자성을 보장하는 것은 아닙니다.

#### 폐기와 같은 초에 발급되는 Access Token

Access Token의 `iat`와 폐기 시각을 초 단위로 비교하기 때문에 폐기 직후 같은 초에 발급된 새로운 Access Token도 거절될 수 있습니다.

```text
회원 폐기 시각 = T초

정상 재로그인 후 Access Token 발급
iat = T초

iat <= 폐기 시각
    ↓
Gateway 인증 거절
```

Gateway의 기존 비교 규칙을 완화하면 폐기 이전에 발급된 토큰이 다시 허용될 수 있습니다.

따라서 Gateway의 비교 규칙을 유지하고 발급하는 쪽에서 시각 조건을 충족하는 방향으로 개선했습니다.

PR #641에서 적용한 내용은 다음과 같습니다.

- 새로운 Access Token은 최근 폐기 시각보다 뒤인 초에 발급
- DB 시각을 임의로 조정하지 않음
- 발급 조건을 충족하지 못하면 트랜잭션을 롤백하여 회원 행 잠금 해제
- 트랜잭션 밖에서 대기한 뒤 회원 상태와 인증 버전, 최근 폐기 시각 재확인
- 로컬 로그인·기존 소셜 회원 로그인·재발급 경로에 공통 적용
- 최초 시도 포함 최대 2회 실행
- 재시도 이후에도 조건을 충족하지 못하면 MEMBER_BUSY 반환

PR #641은 2026.11.25에 머지되었습니다. 이 문서의 본문은 2026.11.24 구현 기준으로 작성되어, 해당 변경은 이 절에서만 다룹니다.

#### 관련 기록

- [ADR 0010 — 블랙리스트와 회원 단위 폐기 시각](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0010-token-revocation-keys.md)
- [ADR 0022 — 토큰 폐기와 재처리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0022-token-revocation-and-retry.md)
- [#409 회원 단위 토큰 폐기](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/409)
- [#546 폐기와 같은 초에 발급한 Access 거절 문제](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/546)
- [PR #641 개선 작업](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/641)

</details>

---

<a name="section-5"></a>

<details>
<summary><h2>5. 계좌번호 암호화 및 HMAC 중복 검증</h2></summary>

계좌 변경에는 로컬 회원과 소셜 회원 모두 이메일 재인증을 사용하며, 이메일 인증 이후 발급하는 일회용 계좌 변경 토큰은 회원 ID와 인증 버전에 연결하고 유효기간은 10분입니다.

기존 Access Token만으로는 계좌를 변경할 수 없으며, 별도로 발급한 계좌 변경 전용 토큰을 함께 제출해야 합니다.

변경 요청은 회원 행을 잠근 뒤 회원 상태와 인증 버전을 확인하고, 이후 Redis GETDEL로 변경 토큰을 소비합니다.

Redis의 토큰 소비는 DB 트랜잭션과 함께 롤백되지 않으므로 토큰 소비 이후의 실패는 다시 재인증해야 합니다.

- Java 암호화 API에서 알고리즘 이름만 지정하면 Provider의 기본 모드에 의존할 수 있으므로 GCM 모드를 명시했습니다. GCM은 암호화와 함께 암호문의 무결성을 검증할 수 있는 인증 암호화 모드입니다.
- 계좌 암호화 키 설정([#47](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/47) · [PR #48](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/48))과 실제 계좌 저장·조회 구현([#51](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/51) · [PR #52](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/52))은 별도 작업으로 진행했습니다.
- 초기에는 계좌 정보도 Kafka 이벤트로 payment에 복제하는 방안을 고려했으나, 정산금은 지갑으로 지급되고 계좌 정보가 필요한 시점은 실제 인출 신청 시점이므로 계좌 복제 대신 내부 API 조회 방식으로 변경했습니다([ADR 0015 — 계좌 내부 API 조회](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0015-member-topics-two-account-api.md)).
- payment는 인출을 신청할 때 member의 내부 API에서 계좌 정보를 조회하고 해당 인출 건의 계좌 정보로 암호화하여 저장하며, 계좌가 변경되더라도 이미 생성된 인출 건의 계좌 정보는 별도의 스냅샷으로 관리합니다.
- 정산 대기금이나 진행 중 인출이 있다는 이유로 계좌 변경을 제한하지 않기로 했습니다.

자세한 내용은 [[계좌 변경 및 HMAC 기반 중복 검증]] 문서를 참고하세요.

</details>

---

<a name="section-6"></a>

<details>
<summary><h2>6. 회원 탈퇴와 카카오 연결 해제</h2></summary>

Access Token만 가진 사람이 추가 확인 없이 계정 탈퇴와 카카오 연결 해제를 요청할 수 없도록 본인 재확인을 추가했습니다.

외부 호출은 회원 잠금 밖에서 수행하고 최종 처리 시 회원 행을 잠가 회원 상태와 인증 버전을 다시 확인합니다.

카카오 연결 해제를 확인한 이후에는 회원 상태 변경과 회원 단위 토큰 폐기 작업을 수행하며, DB 커밋 이후 Redis 토큰 폐기에 실패하면 4-7의 재처리 구조를 이용합니다.

Refresh Token은 현재 회원 상태와 인증 버전을 확인하여 재발급을 차단하지만, Access Token은 Redis 폐기 기록이 Gateway에 반영되기 전까지 기존 토큰이 통과할 가능성이 남아 있습니다.

- 카카오 연결 해제 웹훅 요청 안에서 탈퇴 가능 여부 확인과 실제 회원 탈퇴를 모두 처리하면 외부 호출 및 회원 잠금 대기로 카카오의 3초 응답 제한을 넘길 수 있어, 수신 기록을 DB에 저장하고 응답한 뒤 실제 회원 처리는 별도의 스케줄러에서 독립적으로 진행합니다.
- 연결 해제 사유 중 `ACCOUNT_DELETE` · `FORCED_ACCOUNT_DELETE` · `UNLINK_FROM_APPS`는 자동 탈퇴 대상, `UNLINK_FROM_ADMIN`은 INACTIVE 처리, `INCOMPLETE_SIGN_UP`은 기록만 저장합니다.
- `UNLINK_FROM_ADMIN`은 CS로 인한 연결 해제 처리로 사용자의 회원 탈퇴 의사를 직접 확인할 수 없으므로 개인정보 익명화와 30일 재가입 제한을 즉시 적용하지 않습니다.
- 카카오 웹훅에도 고유 ID와 발생 시각이 없으므로 연결 해제와 재연결의 순서를 완벽하게 구분할 수는 없습니다.
- 2026.11.21 운영 검증에서 다른 서비스의 응답 실패에 따른 탈퇴 보류·재시도와 중복 웹훅, 재로그인 간 경쟁 상황은 별도로 재현하지 않았으며 통합 테스트로 검증했습니다.
- Slack 운영 알림 발생·해소와 Loki 복구 로그는 운영 환경에서 확인하지 않았습니다.
- 카카오 연결 해제 웹훅의 수신·재처리 구조는 [[카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록]]에 별도로 정리했습니다.

자세한 내용은 [[회원 탈퇴 및 개인정보 익명화 · 재가입 제한]] 문서를 참고하세요.

</details>

---

<a name="section-7"></a>

<details>
<summary><h2>7. 회원 정보 제공 방식과 Outbox 전환</h2></summary>

### 7-1. MemberQuery에서 서비스별 복제본으로

세미 프로젝트에서는 다른 모듈이 회원 엔티티나 Repository를 직접 참조하지 않도록 `MemberQuery`를 공개했습니다.

MSA 전환 이후에는 회원 정보를 사용하는 서비스가 필요한 회원 정보를 자신의 DB에 저장하도록 변경했습니다.

| 기존 제공 기능 | 파이널 |
| --- | --- |
| 회원 닉네임 및 판매자 여부 | 회원 이벤트 기반 복제본 |
| 계좌 정보 | member 내부 API |
| 판매자 출고지 | 암호화된 배송지 이벤트 기반 복제본 |
| 시스템 계정 ID | payment가 시스템 지갑 직접 관리 |

세미에서 주문용 배송지 조회 메서드도 제공했으나 실제 주문 요청은 배송지 내용을 직접 받는 방식으로 구현되어 있었습니다.

### 7-2. Kafka 직접 발행의 문제

세미에서는 DB 커밋 이후 회원 생성 이벤트를 Kafka로 직접 발행했습니다.

이 방식은 DB 커밋 이후 Kafka 발행 전에 애플리케이션이 종료되거나 발행이 실패하면 이벤트가 유실될 수 있습니다.

회원은 정상적으로 생성되었지만 다른 모듈이나 서비스에서 해당 회원의 생성 사실을 전달받지 못하는 상황이 발생할 수 있습니다.

### 7-3. 고려한 대안과 결정

ADR 0002에서 이벤트 종류에 따라 발행 방식을 구분할지, 모든 이벤트에 Outbox를 사용할지 팀 회의를 통해 결정했습니다.

| 대안 | 고려 사항 |
| --- | --- |
| 중요한 이벤트만 Outbox 적용 | 직접 발행과 Outbox 발행 두 경로를 관리해야 함 |
| 모든 이벤트에 Outbox 적용 | 이벤트 발행 경로 통일 및 실패 작업 재처리 가능 |
| 소비 서비스별 Inbox 테이블 | 별도 중복 수신 기록 및 정리 작업 필요 |
| 업무 키 기반 멱등 처리 | 기존 업무 제약 조건과 갱신 조건 활용 |

알림 이벤트를 포함한 모든 이벤트에 Outbox를 적용하고 별도 Inbox 테이블 없이 소비 서비스가 업무 키를 기준으로 멱등 처리하도록 결정했습니다.

### 7-4. 회원 이벤트 구성

| 토픽 | 이벤트 |
| --- | --- |
| member.events.v1 | MemberCreated |
| member.events.v1 | MemberUpdated |
| member.events.v1 | MemberWithdrawn |
| member.address.events.v1 | MemberAddressChanged |

회원 생성·변경·탈퇴 및 판매자 배송지 변경 이벤트를 업무 트랜잭션 안에서 Outbox에 저장합니다.

커밋 이후 Kafka 발행을 시도하며 실패한 건은 공통 Outbox 스케줄러에서 재전송합니다.

회원 복제본 소비 측에서는 `occurredAt`을 비교하여 오래된 이벤트나 중복 이벤트로 인해 최신 회원 정보가 이전 상태로 변경되는 것을 방지하도록 구성했습니다.

### 7-5. 검증

공통 Outbox 모듈의 정상 발행과 장애 복구 동작을 확인하기 위해 member의 닉네임 변경 이벤트를 사용하여 로컬 실험을 진행했습니다.

| 상황 | 닉네임 변경 API | Outbox 결과 |
| --- | --- | --- |
| 정상 발행 1회차 | 200, 약 345ms | PUBLISHED 기록까지 약 364ms |
| 정상 발행 2회차 | 200, 약 28ms | PUBLISHED 기록까지 약 44ms |
| Kafka 중단 중 닉네임 변경 | 200, 약 40ms | PENDING |
| Kafka 재시작 | - | 시작 명령 이후 약 6초 뒤 PUBLISHED |

첫 번째 정상 발행은 애플리케이션 재시작 직후의 요청이므로 Kafka 연결 준비 시간이 포함됐을 수 있습니다.

Kafka 중단 상태에서도 닉네임 변경 요청이 성공하고 Outbox 이벤트가 PENDING 상태로 남는 것을 확인했습니다.

Kafka를 재시작한 이후 이벤트가 PUBLISHED로 전환됐으며 토픽에서 해당 이벤트 ID가 한 건 확인됐습니다.

장애 발생 중 이벤트 생성부터 최종 발행 기록까지의 전체 시간은 약 1분 42초였습니다.

이는 Kafka가 중단되어 있던 시간도 포함한 값입니다.

따라서 약 6초는 Kafka 재시작 명령 이후 PUBLISHED 상태를 확인하기까지의 시간이며, 전체 장애 복구 소요 시간과는 구분합니다.

상세 실험 과정은 [[공통 Outbox 모듈 멘토링 코드 리뷰]]에 정리했습니다.

### 7-6. 구현의 한계

위 결과는 단건 로컬 실험입니다.

예상 운영 트래픽에서의 처리량이나 소비 서비스의 최종 복제본 반영 시간까지 측정한 것은 아닙니다.

또한 해당 실험에서 이벤트 ID가 한 번 확인됐다는 결과가 모든 상황에서 중복 발행이 발생하지 않는다는 의미는 아닙니다.

Outbox 재전송 과정에서는 중복 전달이 발생할 수 있으므로 소비 서비스의 멱등 처리가 필요합니다.

#### 관련 기록

- [ADR 0002 — 모든 이벤트 Outbox 적용 및 Inbox 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0002-outbox-all-events-no-inbox.md)
- [PR #346 공통 Outbox 모듈](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346)
- [Kafka 토픽 및 이벤트 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/kafka-topics.md)

</details>

---

<a name="section-8"></a>

<details>
<summary><h2>8. 인증 정책 및 보안 강화</h2></summary>

### 8-1. Spring Security 기본 정책

초기에는 다른 모듈의 개발이 인증 기반 구현에 의해 차단되지 않도록 `anyRequest().permitAll()`을 임시로 사용했습니다.

로그인·재발급·소셜 로그인 구현 이후에는 공개 경로만 명시하고 나머지 모든 요청에 인증을 요구하도록 전환했습니다.

```java
anyRequest().authenticated()
```

관리자 전용 API는 `/api/v1/admin/**`에 ADMIN 권한을 요구하도록 설정했습니다.

#### 상품 등록 권한을 서비스에서 확인한 이유

2026.10.13 상품 담당자와 판매자 전용 기능의 인가 방식을 협의했습니다.

| 방식 | 고려 사항 |
| --- | --- |
| SecurityConfig에서 SELLER 권한 제한 | URL 단위에서 권한을 제한하지만 ADMIN의 상품 등록도 별도로 고려해야 함 |
| SecurityConfig에서는 로그인 여부 확인, 상품 모듈에서 판매자 검사 | 실제 상품 등록에 필요한 판매자 조건을 상품 모듈에서 확인 |

당시 ADMIN도 상품 등록을 허용하기로 했으며 판매자 검사는 상품 모듈에서 유지하기로 했습니다.

이에 따라 상품 등록 경로는 인증 필수로 두고 `hasRole("SELLER")`를 별도로 추가하지 않았습니다.

상품 등록에 필요한 판매자 조건은 상품 모듈의 서비스 코드에서 확인합니다.

### 8-2. 이메일 인증 목적 분리

세미에서는 회원가입에만 이메일 인증을 사용했습니다.

파이널에서는 동일한 인증 기능을 여러 회원 기능에서 사용하게 되면서 인증 목적을 구분하는 `purpose`를 추가했습니다.

| 인증 목적 | 사용 기능 |
| --- | --- |
| 회원가입 | 신규 회원가입 |
| 비밀번호 재설정 | 비밀번호 분실 |
| 계좌 변경 | 계좌 변경 전 본인 재확인 |
| 회원 탈퇴 | 카카오 회원의 탈퇴 재확인 |

다른 목적으로 발급받은 인증번호나 인증 기록을 사용할 수 없도록 분리했습니다.

계좌 변경과 회원 탈퇴에서 사용하는 이메일 인증은 로그인한 회원의 DB에 등록된 이메일을 기준으로 처리합니다.

비밀번호 재설정과 가입 계정 안내처럼 비로그인 상태에서 사용하는 기능은 요청 이메일의 가입 여부나 가입 유형이 응답을 통해 노출되지 않도록 별도의 정책을 적용합니다.

### 8-3. 요청 및 인증 시도 제한

| 항목 | 제한 기준 |
| --- | --- |
| Gateway 로그인·인증번호 발송·가입 계정 안내 | IP 기준 연속 5회, 12초마다 1회분 회복 |
| 인증번호 검증 | 5회 오답 시 인증번호 폐기 |
| 이메일 재발송 | 동일 이메일 기준 60초 |
| 이메일 일일 발송 | 첫 예약부터 24시간 동안 용도별 5회 |
| 현재 비밀번호 확인 | 같은 인증 버전에서 5회 오답 이후 제한 |

이메일 인증번호 저장·검증·오답 횟수 변경에는 Redis Lua를 사용합니다.

일일 발송 제한은 요청 식별자 Set으로 관리하며 메일 발송에 실패하면 해당 요청이 만든 예약만 정리합니다.

인증 메일과 가입 계정 안내 메일은 비동기 발송으로 변경했습니다.

메일 작업 제출이 성공하면 HTTP 요청은 SMTP 처리 완료를 기다리지 않고 응답합니다.

실제 SMTP 발송 실패와 작업 제출 자체의 실패는 서로 다른 경로에서 처리합니다.

현재 로그인에 대한 계정 단위 잠금은 구현하지 않았으며 Gateway의 요청 수 제한은 IP 기준입니다.

인증 메일 발송과 실패 처리의 상세 설계는 [[인증 메일 비동기 발송 설계 및 구현]]에 정리했습니다.

### 8-4. 서비스 간 내부 API 인증

다른 서비스의 내부 API에는 `X-Internal-Key`를 사용합니다.

- Gateway에서 내부 API 경로 라우팅 차단
- 개별 서비스 포트 외부 미개방
- 서비스에서 내부 키 검증
- 공통 ApiResponse 사용

내부 API 클라이언트는 `@HttpExchange` 기반 HTTP Service Client 그룹을 사용합니다.

| 항목 | 설정 |
| --- | --- |
| 연결 타임아웃 | 1초 |
| 응답 타임아웃 | 3초 |
| 연결 실패 재시도 | 200ms 후 1회 |
| 재시도 구현 | Resilience4j Retry |
| 4xx·503 응답 | 자동 재시도하지 않음 |
| 응답 타임아웃 | 자동 재시도하지 않음 |
| Circuit Breaker | 사용하지 않음 |

계좌 정보를 제공하는 내부 API의 전송 구간 보호 방식은 추가 협의 사항으로 남았습니다.

### 8-5. 카카오 로그인 및 CORS

카카오 소셜 로그인에서는 OAuth2 인가 요청 정보를 세션 대신 서명된 쿠키에 저장합니다.

기존 회원과 신규 회원을 구분하고 신규 회원은 Signup Token으로 추가 정보 입력을 완료합니다.

초기에는 콜백 결과를 JSON으로 반환했으나 프론트엔드 연동 이후 리다이렉트 방식으로 변경했습니다.

프론트 연동 작업인 #102에는 CORS 설정도 포함되어 있었지만, 세미 최종 코드의 SecurityConfig에는 별도 CORS 설정이 없습니다.

세미에서는 Vite 프록시와 Nginx를 통해 프론트엔드와 백엔드를 동일 출처로 구성했습니다.

파이널에서는 Gateway에서 CORS 설정을 관리합니다.

#### MSA 전환 이후 카카오 Redirect URI 문제

운영 환경에서는 member가 생성한 Redirect URI에 외부 HTTPS 주소 대신 내부 서비스 주소가 포함되는 문제가 발생했습니다.

Spring Cloud Gateway 5의 신뢰할 수 있는 프록시 설정이 누락되어 Nginx에서 전달한 `X-Forwarded-*` 헤더가 member까지 전달되지 않는 것이 원인이었습니다.

member의 OAuth2 로그인 설정과 카카오 콘솔 Redirect URI 등록은 직접 담당했습니다.

전달 헤더 문제의 원인 분석, Gateway 설정 수정 및 관련 통합 테스트는 Gateway 담당자가 수행했습니다.

관련 작업은 [PR #551](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/551)에 기록되어 있습니다.

카카오 로그인, OAuth2 인가 요청 쿠키, Redirect URI 및 운영 웹훅 설정은 [[카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록]]에 정리했습니다.

#### 관련 기록

- [#78 인증 필수 전환](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/78)
- [PR #96 인증 필수 경로 전환 및 관리자 권한 설정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/96)
- [#83 OAuth2 설정 및 state 쿠키 저장소](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/83)
- [#102 프론트 연동 및 카카오 콜백 리다이렉트](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/102)
- [#421 인증 메일 비동기 발송](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/421)
- [PR #501](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/501)
- [#550 카카오 Redirect URI 문제](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/550)
- [PR #551 Gateway 전달 헤더 처리 수정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/551)
- [ADR 0011 — Circuit Breaker 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0011-no-circuit-breaker.md)

</details>

---

<a name="section-9"></a>

<details>
<summary><h2>9. 구현의 한계 및 후속 개선 사항</h2></summary>

2026.11.24 기준으로 구현 이후에도 남아 있는 기술적 한계와 미구현 사항을 정리했습니다.

| 항목 | 현재 상태 및 개선 방향 |
| --- | --- |
| Access 발급·폐기 시각 충돌 | 같은 초에 발급된 정상 토큰도 거절될 수 있었음. PR #641로 해결(2026.11.25 머지) |
| Redis 폐기 기록 반영 지연 | DB 커밋과 Redis 기록 사이 기존 Access Token 허용 가능 |
| 회원별 Refresh 목록 | 만료된 토큰 해시가 장기간 남을 수 있으며 별도 정리 작업 미구현 |
| Redis Cluster 전환 | 다중 키 Lua 처리 및 키 구조 재검토 필요 |
| 회원 탈퇴 정합성 | 다른 서비스 확인과 최종 저장 사이 업무 상태 변경 가능 |
| 탈퇴 통합 성능 | 전체 탈퇴 흐름에 대한 통합 성능 측정 미수행 |
| 재가입 제한 | 추가 정보 입력 이후 제한 여부 확인. 가입 초기 단계 안내는 개선 과제로 분리 |
| 카카오 재연결 | 연결 해제 이후 재로그인 시 화면을 통한 계정 복구 안내 미구현 |
| JWT 키 교체 | 기존 토큰과의 호환성을 유지하는 별도 교체 절차 미구현 |
| 키 관리 | KMS는 구현 범위에서 제외 |
| 계좌 소유 확인 | 외부 계좌 인증 API 미사용 |
| 계좌 내부 API | 전송 구간 보호 방식 추가 협의 필요 |
| 네이버 로그인 | 일정상 미구현 |
| 관리자 계정 | 일반 가입 이후 SQL로 권한 변경하는 방식 유지 |
| 판매자 등록 동의 문구 | 비회원 공개 전환 논의, 기준 코드에는 미반영 |

위 항목은 현재 구현에서 해결하지 못한 문제 또는 별도로 관리하는 개선 과제입니다.

이슈가 등록되어 있거나 개선 방향을 정했다는 사실이 실제 구현 및 운영 반영까지 완료되었다는 의미는 아닙니다.

#### 관련 이슈

- [#546 Access 발급·폐기 시각 충돌](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/546)
- [PR #641](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/641)
- [#531 탈퇴 최종 통합 성능 측정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/531)
- [#611 재가입 제한 사전 안내](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/611)
- [#616 카카오 재로그인 안내](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/616)
- [#577 Sprint 4 회원 탈퇴·토큰 폐기 마무리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/577)

</details>

---

<a name="section-10"></a>

<details>
<summary><h2>10. 부록 — 인증 규격 및 구현 이력</h2></summary>

### 10-1. 토큰 규격

| 구분 | 세미 최종 설계 | 파이널 | 유효기간 |
| --- | --- | --- | --- |
| Access Token | HS256 | RS256 | 30분 |
| Refresh Token | 랜덤 문자열 | 랜덤 문자열 | 1일 |
| Signup Token | HS256 | RS256 | 10분 |
| 비밀번호 재설정 토큰 | - | 랜덤 문자열 | 30분 |
| 계좌 변경 토큰 | - | 랜덤 문자열 | 10분 |
| 탈퇴 토큰 | - | 랜덤 문자열 | 10분 |

Refresh Token의 초기 유효기간은 3시간이었으나 2026.10.12 팀 회의에서 테스트 편의를 위해 1일로 변경했습니다.

관련 작업: [#75 Refresh Token 만료 시간 변경](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/75)

### 10-2. 주요 인증 API

아래 경로는 `/api/v1` 기준입니다.

| 기능 | Method | 경로 |
| --- | --- | --- |
| 이메일 인증번호 발송 | POST | auth/email/send |
| 이메일 인증번호 확인 | POST | auth/email/verify |
| 회원가입 | POST | users |
| 로그인 | POST | auth/login |
| 재발급 | POST | auth/reissue |
| 로그아웃 | POST | auth/logout |
| 소셜 회원가입 | POST | users/social |
| 내 정보 조회 | GET | users/me |
| 비밀번호 재설정 | POST | auth/passwordResets |
| 가입 계정 안내 | POST | auth/accountReminders |
| 비밀번호 변경 | PATCH | users/me/password |
| 계좌 변경 인증번호 발송 | POST | users/me/account/verifications |
| 계좌 변경 토큰 발급 | POST | users/me/account/changeTokens |
| 계좌 변경 | PATCH | users/me/account |
| 탈퇴 가능 여부 | GET | users/me/withdrawal |
| 탈퇴 인증번호 발송 | POST | users/me/withdrawal/verifications |
| 회원 탈퇴 | POST | users/me/withdrawal |
| 카카오 연결 해제 웹훅 | GET · POST | webhooks/kakao/unlink |

위 표는 주요 인증 및 회원 관련 API를 정리한 것으로, 전체 API 명세는 저장소의 기술 문서를 참고합니다.

### 10-3. 주요 에러 코드

| HTTP | Code | 의미 |
| --- | --- | --- |
| 401 | UNAUTHORIZED | 인증 정보 없음 |
| 401 | TOKEN_EXPIRED | Access Token 만료 |
| 401 | INVALID_TOKEN | 토큰 검증 실패 |
| 401 | INVALID_REFRESH_TOKEN | Refresh Token 유효하지 않음 |
| 401 | LOGIN_FAILED | 로그인 실패 |
| 403 | FORBIDDEN | 권한 부족 |
| 409 | MEMBER_BUSY | 회원 행 잠금 조회 대기 초과 등 |
| 409 | DUPLICATE_ACCOUNT | 중복 계좌 |
| 409 | WITHDRAWAL_BLOCKED | 탈퇴 조건 미충족 |
| 409 | REJOIN_RESTRICTED | 재가입 제한 |
| 429 | TOO_MANY_REQUESTS | Gateway 요청 수 제한 |
| 429 | EMAIL_SEND_COOLDOWN | 인증 메일 재발송 제한 |
| 429 | EMAIL_SEND_DAILY_LIMIT | 이메일 일일 발송 제한 |
| 429 | PASSWORD_CHANGE_LOCKED | 현재 비밀번호 확인 제한 |
| 503 | WITHDRAWAL_CHECK_UNAVAILABLE | 탈퇴 가능 여부 확인 실패 |

### 10-4. 인증 관련 Redis 키

| 키 | 값 | TTL |
| --- | --- | --- |
| `auth:refresh:{토큰 해시}` | memberId:인증 버전 | 1일 |
| `auth:refresh-set:{memberId}` | Refresh 해시 Set | 1일 |
| `auth:blacklist:{토큰 해시}` | 1 | Access 남은 수명 |
| `auth:revoked-member:{memberId}` | 폐기 시각 | 폐기 시각 + 31분까지 |
| `auth:email:{목적}:{email}` | 요청 식별자·인증번호·묶음 정보 | 5분 |
| `auth:email:attempts:{목적}:{email}` | 오답 횟수 | 5분 |
| `auth:email:verified:{목적}:{email}` | 가입 인증 완료 표시 | 30분 |
| `auth:email:cooldown:{email}` | 요청 식별자 | 60초 |
| `auth:email:daily:{용도}:{email}` | 요청 식별자 Set | 첫 예약부터 1일 |
| `auth:password-reset:{토큰 해시}` | memberId:인증 버전 | 30분 |
| `auth:account-change:{토큰 해시}` | memberId:인증 버전 | 10분 |
| `auth:withdrawal:{토큰 해시}` | memberId:인증 버전 | 10분 |
| `auth:password:failures:{memberId}` | 인증 버전:오답 횟수 | 첫 오답부터 1일 |

### 10-5. 주요 환경변수

환경변수의 실제 값은 포함하지 않습니다.

| 환경변수 | 용도 |
| --- | --- |
| `JWT_PRIVATE_KEY` | RS256 개인키 |
| `JWT_PUBLIC_KEY` | RS256 공개키 |
| `OAUTH2_STATE_SECRET` | OAuth2 state 서명 |
| `INTERNAL_API_KEY` | 내부 API 인증 |
| `ACCOUNT_ENCRYPTION_KEY` | 계좌번호 암호화 |
| `MEMBER_HMAC_KEY` | 계좌 중복 검증 및 재가입 제한 |
| `MEMBER_ADDRESS_EVENT_KEY` | 판매자 배송지 이벤트 암호화 |
| `KAKAO_CLIENT_ID` | 카카오 로그인 |
| `KAKAO_CLIENT_SECRET` | 카카오 로그인 |
| `KAKAO_ADMIN_KEY` | 카카오 연결 해제 및 웹훅 인증 |
| `KAKAO_APP_ID` | 카카오 애플리케이션 식별 |
| `MAIL_USERNAME` | SMTP 계정 |
| `MAIL_PASSWORD` | SMTP 앱 비밀번호 |
| `FRONTEND_BASE_URL` | 프론트 리다이렉트 |
| `COOKIE_SECURE` | 쿠키 Secure 설정 |

### 10-6. 세미 프로젝트 주요 구현 이력

| 작업 | 관련 이슈 · PR |
| --- | --- |
| Spring Security JWT 인증·인가 공통 기반 | [#6](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/6), [PR #21](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/21) |
| 이메일 인증번호 발송·확인 | [#22](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/22), [PR #29](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/29) |
| 회원가입 및 닉네임 중복 확인 | [#30](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/30), [PR #37](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/37) |
| 장바구니 API 인증 필수 경로 | [#38](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/38) |
| 계좌 암호화 키 설정 | [#47](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/47), [PR #48](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/48) |
| AES-256-GCM 계좌 저장 및 조회 | [#51](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/51), [PR #52](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/52) |
| 가입 시 기본 배송지 저장 및 조회 | [#53](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/53), [PR #55](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/55) |
| 로그인 | [#56](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/56) |
| 판매자 등록 | [#61](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/61), [PR #62](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/62) |
| 토큰 재발급 | [#63](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/63), [PR #72](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/72) |
| 로그아웃 | [#64](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/64), [PR #73](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/73) |
| 카카오 OAuth2 Client 설정 | [#67](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/67), [PR #77](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/77) |
| 카카오 소셜 로그인 | [#68](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/68), [PR #93](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/93) |
| Refresh Token 유효기간 변경 | [#75](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/75) |
| 인증 필수 전환 및 경로 권한 설정 | [#78](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/78), [PR #96](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/96) |
| OAuth2 state 쿠키 저장소 | [#83](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/83), [PR #88](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/88) |
| 소셜 추가정보 입력 및 가입 | [#92](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/92), [PR #95](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/95) |
| 내 정보 조회 | [#97](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/97) |
| 시스템 계정 생성 | [#99](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/99) |
| 배송지 관리 | [#100](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/100) |
| 프론트 연동 및 카카오 콜백 리다이렉트 | [#102](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/102) |
| 회원 생성 이벤트 발행 | [#111](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/111) |
| 판매자 여부·닉네임 조회 | [#116](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/116) |
| 휴대폰 번호 중복 확인 | [PR #135](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/135) |
| 내 정보 조회 가입일 추가 | [#153](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/153) |

### 10-7. 상세 기술 명세

전체 API 및 인증 정책, Redis 키, 서비스 구성 등은 프로젝트 저장소의 명세를 참고합니다.

- [인증·인가 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/conventions/auth.md)
- [member 서비스 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/services/member.md)
- [Gateway 설계 문서](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/services/gateway.md)
- [Redis 키 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/redis-keys.md)
- [이벤트 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/conventions/events.md)
- [AWS 인프라 구성](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/infra/aws.md)
- [서비스 배포 구성](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/infra/deploy.md)

</details>
