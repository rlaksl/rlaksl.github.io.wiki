
이메일 재인증과 일회용 토큰을 활용한 계좌 변경, AES-256-GCM 암호화 및 HMAC-SHA256 기반 중복 검증 설계

> **담당 범위:** 설계 · 구현 · 테스트
>
> **관련 이슈:** [#413 계좌 변경](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/413)
>
> **관련 PR:** [#489 계좌 변경 및 HMAC 중복 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489)
>
> **초기 구현 기준:** develop `306fbbb`
>
> **작업 브랜치:** `rlaksl/member-413-account-change` · 최종 커밋 `56feebb`
>
> **머지 커밋:** `3597dd5`
>
> **정리 기준일:** 2026.11.24

## 요약

| | |
|---|---|
| 문제 | 계좌는 환급·정산금 인출에 쓰이는 민감정보인데 변경 기능이 없었고, 동일 계좌를 여러 회원이 등록하는 것도 막지 못했습니다. |
| 선택 | AES-256-GCM 암호문은 nonce 때문에 비교할 수 없어 HMAC-SHA256을 따로 저장하고, 동시 등록은 DB UNIQUE로 최종 차단했습니다. |
| 결과 | 이메일 재인증과 10분짜리 일회용 토큰으로 계좌를 변경하고, 사전 검증 이후 GETDEL로 토큰을 소비해 불필요한 재인증을 줄였습니다. |
| 검증 | PR #489 당시 로컬에서 member 전체 테스트 520개(추가 50개)를 실행해 실패 0개, 건너뜀 0개를 확인했습니다. |
| 관련 PR | [#489](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489) |

기존에는 회원가입 시 등록한 계좌를 변경할 수 없었으며, 동일한 계좌를 여러 회원이 등록하는 것도 제한하지 않았습니다.

계좌는 구매자의 환급과 판매자의 정산금 인출에 사용되는 민감정보이므로 로그인 상태만으로 변경할 수 있도록 허용하는 것은 적절하지 않다고 판단했습니다.

이메일 재인증과 계좌 변경 전용 일회용 토큰을 추가하고, 기존 AES-256-GCM 암호화 구조에 HMAC-SHA256과 DB UNIQUE 제약을 적용하여 계좌 중복 등록을 방지하도록 구현했습니다.

이 문서에서는 계좌 정보의 저장 방식, 추가 인증 수단의 선택, 일회용 토큰의 소비 시점, 동시성 제어 및 실패 처리 정책을 중심으로 정리합니다.

#413 당시의 구현과 검증 결과를 기준으로 작성했으며, 이후 인증 메일 비동기 발송(#421)과 회원 탈퇴(#407)로 변경된 부분은 별도로 구분했습니다.

## 목차

1. [구현 배경 및 주요 변경 사항](#section-1)
2. [전체 API 처리 흐름](#section-2)
3. [계좌 저장 방식 — AES와 HMAC 분리](#section-3)
4. [회원가입 및 소셜 가입의 중복 검증](#section-4)
5. [이메일 재인증 및 인증 버전 관리](#section-5)
6. [계좌 변경 전용 일회용 토큰](#section-6)
7. [API 설계 및 요청 처리 규칙](#section-7)
8. [계좌 변경 처리 순서와 동시성 제어](#section-8)
9. [패키지 구조와 책임 분리](#section-9)
10. [테스트 및 검증](#section-10)
11. [구현의 한계 및 개선 방향](#section-11)
12. [핵심 기술적 판단 및 구현 이력](#section-12)
13. [후속 작업에 따른 변경 사항](#section-13)

---

<a name="section-1"></a>

<details>
<summary><h2>1. 구현 배경 및 주요 변경 사항</h2></summary>

### 1-1. 기존 계좌 관리의 문제

세미 프로젝트에서는 회원가입 과정에서 계좌번호를 AES-256-GCM으로 암호화하여 저장했습니다.

파이널 프로젝트에서는 회원이 등록한 계좌를 직접 변경할 수 있도록 기능을 추가해야 했습니다.

기존 계좌 저장 방식과 인증 구조를 검토하면서 다음 문제를 함께 고려했습니다.

- 로그인 상태만으로 계좌를 변경할 수 있도록 허용할 것인가
- 로컬 회원과 소셜 회원에게 동일한 재인증 수단을 제공할 수 있는가
- 암호화된 계좌번호의 중복 여부를 어떻게 판단할 것인가
- 동시에 동일한 계좌를 등록하는 요청을 어떻게 처리할 것인가
- 재인증 이후 비밀번호 변경이나 회원 탈퇴가 발생하면 기존 변경 토큰을 어떻게 처리할 것인가
- 계좌 변경에 실패한 경우 재인증을 다시 요구할 것인가

기존 JWT 발급·검증 구조를 변경하는 대신 계좌 변경에 필요한 추가 인증 절차를 별도로 구현했습니다.

### 1-2. 주요 변경 사항

| 구분 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 계좌 변경 | 기능 없음 | 이메일 재인증 이후 계좌 변경 |
| Access JWT | RS256 기반 JWT | 기존 구조 유지 |
| Refresh Token | 기존 로그인·재발급 정책 | 변경 없음 |
| 계좌 변경 인증번호 | ACCOUNT_CHANGE 목적 정의, 공개 API에서는 차단 | 로그인 전용 경로에서 활성화 |
| 계좌 변경 토큰 | 없음 | 32바이트 난수 기반 일회용 토큰 |
| 변경 토큰 유효기간 | - | 10분 |
| 토큰 저장 | 없음 | Redis에 SHA-256 해시 기반 키 저장 |
| 계좌 저장 | AES-256-GCM 암호문 | AES 암호문 + HMAC-SHA256 |
| 계좌 중복 검사 | 없음 | 사전 조회 + DB UNIQUE |
| 계좌 변경 API | 없음 | POST 2개 + PATCH 1개 |
| 동시성 제어 | 기존 MemberLocker 사용 | 계좌 변경에도 회원 행 잠금 적용 |
| 계좌 변경 이벤트 | 해당 없음 | MemberUpdated 미발행 |
| 메일 발송 실패 로그 | 이메일 원문 및 예외 객체 기록 | 이메일·예외 메시지 제거 |
| 기술 문서 | 구현 예정 | API·Redis·환경변수·서비스 정책 갱신 |

### 1-3. 인증 구조와의 관계

#413은 기존 Access Token과 Refresh Token의 발급 및 검증 구조를 변경하는 작업이 아닙니다.

기존 Access JWT는 로그인한 회원을 식별하는 용도로 그대로 사용합니다.

계좌 변경을 위해서는 Access JWT 외에 이메일 재인증을 거쳐 발급받은 계좌 변경 전용 토큰이 필요합니다.

```text
기존 로그인 인증

Access JWT
    ↓
일반 회원 기능 접근


계좌 변경 인증

Access JWT
    +
이메일 재인증
    +
계좌 변경 전용 토큰
    ↓
계좌 변경 허용
```

기존 JWT의 RS256 서명 방식, Gateway 1차 검증과 서비스 2차 검증 구조는 [[Spring Security · JWT 인증인가 설계]]에 정리했습니다.

</details>

---

<a name="section-2"></a>

<details>
<summary><h2>2. 전체 API 처리 흐름</h2></summary>

### 2-1. 처리 단계

계좌 변경은 인증번호 발송, 인증번호 검증 및 변경 토큰 발급, 실제 계좌 변경의 세 가지 API로 구성했습니다.

| 단계 | 처리 | 확인 사항 |
| --- | --- | --- |
| 1 | Access JWT 인증 | 로그인 회원 식별 |
| 2 | 이메일 인증번호 발송 요청 | 등록 이메일, 회원 ID 및 인증 버전 연결 |
| 3 | 계좌 변경 토큰 발급 | 인증번호 검증, 회원 상태 및 인증 버전 확인 |
| 4 | PATCH 계좌 변경 | 토큰 조회, 회원 잠금, 중복 검증, 토큰 소비 |
| 5 | PostgreSQL 저장 | AES 암호문, HMAC, 예금주 및 변경 시각 갱신 |

### 2-2. 전체 흐름

```text
로그인 상태 · Access JWT
    ↓
회원 식별 및 인증 확인
    ↓
이메일 인증번호 발송 요청
    ↓
회원 DB의 이메일 조회
6자리 인증번호 생성
회원 ID · 인증 버전 연결
유효기간 5분
    ↓
이메일 인증번호 확인
    ↓
회원 상태 · 인증 버전 확인
    ↓
계좌 변경 전용 토큰 발급
유효기간 10분
    ↓
PATCH 계좌 변경
    ↓
토큰 조회(find)
    ↓
회원 행 잠금
    ↓
회원 상태 · 인증 버전 확인
    ↓
HMAC 기반 중복 계좌 조회
    ↓
토큰 소비(GETDEL)
    ↓
실제 변경 여부 확인
    ├─ 동일한 계좌 정보
    │     → DB 변경 없이 200
    │
    └─ 변경된 계좌 정보
          → AES 암호화
          → HMAC 및 계좌 정보 저장
          → 200
```

계좌 변경 토큰은 이메일 인증에 성공했다는 사실만 나타내는 것이 아니라 인증 당시의 회원 ID와 인증 버전을 함께 관리합니다.

이메일 인증 이후 회원의 인증 상태가 변경되었다면 이전 인증으로 발급받은 계좌 변경 토큰은 사용할 수 없습니다.

은행 코드·계좌번호·예금주가 모두 기존 정보와 동일하면 실제 DB 변경 없이 200을 반환하지만 계좌 변경 토큰은 소비합니다.

### 2-3. 메일 발송 방식의 변경

#413 당시에는 이메일 인증번호를 발송하는 과정에 SMTP 호출이 포함되어 있었습니다.

이후 #421에서 인증 메일을 비동기로 발송하도록 변경했습니다.

현재 인증번호 발송 API의 성공 응답은 인증번호 저장과 메일 작업 제출까지 완료됐다는 의미이며, 실제 SMTP 발송 성공이나 이메일 수신까지 보장하지는 않습니다.

관련 구현은 [[인증 메일 비동기 발송 설계 및 구현]]에 별도로 정리했습니다.

</details>

---

<a name="section-3"></a>

<details open>
<summary><h2>3. 계좌 저장 방식 — AES와 HMAC 분리</h2></summary>

### 3-1. 기존 AES 암호화 구조

계좌번호는 구매자의 환급 및 판매자의 정산금 인출 과정에서 실제 값을 다시 사용해야 하는 정보입니다.

비밀번호와 달리 단방향 해시만으로 저장할 수 없습니다.

따라서 기존부터 AES-256-GCM을 사용하여 계좌번호를 암호화하고 필요한 지급 업무에서 복호화하도록 구성했습니다.

다만 AES-GCM은 암호화할 때 nonce를 사용하므로 동일한 계좌번호라도 서로 다른 암호문이 생성될 수 있습니다.

```text
동일한 계좌번호
    │
    ├─ nonce A → 암호문 A
    │
    └─ nonce B → 암호문 B
```

평문이 같더라도 암호문이 달라질 수 있기 때문에 기존 AES 암호문을 단순 비교하는 방식으로는 중복 계좌를 판단할 수 없습니다.

### 3-2. AES와 HMAC을 분리한 이유

계좌번호의 복원과 중복 검증은 서로 다른 요구사항입니다.

| 방식 | 판단 근거 |
| --- | --- |
| AES 암호문 비교 | nonce에 따라 암호문이 달라지므로 동일 계좌 판별에 적합하지 않음 |
| 일반 SHA-256 | 동일 입력에 대한 비교는 가능하지만 비밀키가 없어 계좌번호 후보를 이용한 대입 공격을 고려해야 함 |
| AES + HMAC | 계좌번호 복원과 동일 계좌 중복 판정의 목적을 분리할 수 있음 |

기존 AES-256-GCM 암호화 방식을 유지하고 HMAC-SHA256을 추가하는 구조를 선택했습니다.

| 목적 | 사용 방식 |
| --- | --- |
| 계좌번호 암호화 및 복원 | AES-256-GCM |
| 동일 계좌 여부 확인 | HMAC-SHA256 |
| 동시 요청의 최종 중복 방지 | PostgreSQL UNIQUE |

```text
계좌번호
    ↓
AES-256-GCM
    ↓
account_no_enc
    ↓
실제 지급 업무에서 복호화


은행 코드 + 계좌번호
    ↓
HMAC-SHA256
    ↓
account_hash
    ↓
중복 계좌 검증
    ↓
UNIQUE 제약
```

HMAC은 같은 키와 같은 입력에 대해 동일한 결과를 생성하므로 계좌번호 원문을 복호화하지 않고도 동일 계좌 여부를 확인할 수 있습니다.

HMAC 결과는 암호문을 대신하는 값이 아니라 중복 검증을 위한 별도의 값으로 사용합니다.

### 3-3. DB 스키마 변경

기존 계좌 관련 컬럼을 유지하면서 `account_hash`를 추가했습니다.

| 컬럼 | 역할 |
| --- | --- |
| bank_code | 은행 코드 |
| account_no_enc | AES-256-GCM으로 암호화한 계좌번호 |
| account_holder | 예금주 |
| account_updated_at | 실제 계좌 변경 시각 |
| account_hash | HMAC-SHA256 기반 중복 검증 값 |

추가 파일:

`services/member/src/main/resources/db/migration/V6__add_member_account_hash.sql`

```sql
ALTER TABLE member
    ADD COLUMN account_hash VARCHAR(64),
    ADD CONSTRAINT uk_member_account_hash UNIQUE (account_hash);
```

HMAC 결과는 소문자 hexadecimal 문자열 64자리로 저장합니다.

`account_hash`에는 NOT NULL 제약을 추가하지 않았습니다.

기존 회원은 계좌번호의 HMAC 값이 없는 상태이므로 기존 데이터가 존재하더라도 Flyway 마이그레이션을 적용할 수 있도록 NULL을 허용했습니다.

PostgreSQL의 일반 UNIQUE 제약은 여러 개의 NULL을 허용합니다.

기존 회원의 `account_hash`를 자동으로 채우는 마이그레이션은 구현하지 않았습니다.

운영 전 회원 데이터 초기화를 전제로 했기 때문에 기존 HMAC이 없는 회원까지 포함한 중복 검증은 데이터 정리가 완료되기 전까지 보장되지 않습니다.

### 3-4. HMAC 입력 구조

HMAC 계산은 `MemberHmac`에서 담당합니다.

파일:

`services/member/src/main/java/com/justcommit/backend/member/infrastructure/crypto/MemberHmac.java`

입력 구성 예시:

```text
은행 코드: 004
계좌번호: 01234567890

HMAC 입력:
account:004:01234567890

알고리즘: HMAC-SHA256
비밀키: MEMBER_HMAC_KEY
문자 인코딩: UTF-8
결과: 소문자 hex 64자리
```

계좌번호만 사용하면 서로 다른 은행의 동일한 계좌번호가 같은 계좌로 판단될 수 있습니다.

따라서 은행 코드와 계좌번호를 함께 사용합니다.

| 비교 상황 | HMAC 결과 |
| --- | --- |
| 같은 은행, 같은 계좌번호 | 동일 |
| 다른 은행, 같은 계좌번호 | 다른 값으로 판정 |
| 같은 은행, 다른 계좌번호 | 다른 값으로 판정 |

`account:` 접두사는 다른 용도의 HMAC 입력과 구분하기 위해 사용했습니다.

이후 회원 탈퇴 기능을 구현하면서 같은 키를 사용하는 `email:`과 `phone:` 입력도 추가했습니다.

```text
account:{bankCode}:{accountNo}

email:{email}

phone:{phone}
```

| 접두사 | 용도 |
| --- | --- |
| account: | 계좌 중복 검증 |
| email: | 탈퇴 회원의 이메일 재가입 제한 |
| phone: | 탈퇴 회원의 휴대폰 번호 재가입 제한 |

### 3-5. 계좌번호 형식 및 앞자리 0 보존

은행 코드와 계좌번호는 숫자형 데이터가 아닌 문자열로 처리합니다.

계좌번호의 앞자리 0은 임의로 제거하지 않습니다.

```text
01234567890
1234567890
```

두 값은 서로 다른 문자열이며 동일한 계좌번호로 간주하지 않습니다.

은행 코드와 계좌번호의 형식은 요청 DTO에서 검증합니다.

- 은행 코드: 숫자 3자리
- 계좌번호: 숫자 10~14자리

`MemberHmac`에서는 검증된 은행 코드와 계좌번호를 다시 정규화하지 않으므로 앞자리 0이 보존됩니다.

HMAC 계산 시 `Mac` 객체는 호출마다 새로 생성하여 요청 사이에 공유하지 않습니다.

### 3-6. 암호화 키와 HMAC 키 관리

AES 암호화와 HMAC 계산에는 별도의 키를 사용합니다.

| 환경변수 | 용도 |
| --- | --- |
| ACCOUNT_ENCRYPTION_KEY | AES-256-GCM 계좌번호 암호화 |
| MEMBER_HMAC_KEY | 계좌 중복 검증 및 재가입 제한 HMAC |

`MEMBER_HMAC_KEY`는 `member.hmac-key` 설정을 통해 주입합니다.

Base64 디코딩 결과가 32바이트여야 하며, 키가 없거나 형식이 올바르지 않으면 애플리케이션 시작에 실패하도록 구성했습니다.

운영 환경의 키 생성 및 환경변수 주입은 인프라 담당자에게 요청했습니다.

HMAC 키를 변경하면 동일한 계좌번호에 대해서도 기존과 다른 HMAC 값이 생성됩니다.

따라서 기존 데이터를 재계산하거나 이관하지 않고 키만 교체하면 이전에 저장한 `account_hash`와 일치하지 않아 정상적인 중복 검증을 수행할 수 없습니다.

이후 이메일과 휴대폰 HMAC에도 같은 키를 사용하므로 키 교체는 탈퇴 회원의 재가입 제한에도 영향을 줍니다.

별도의 HMAC 키 교체 및 데이터 이관 절차는 구현하지 않았습니다.

### 3-7. Member 엔티티와 Repository 변경

#### Member 엔티티

파일: `domain/Member.java`

- `accountHash` 필드 추가
- `uk_member_account_hash` UNIQUE 제약 선언
- `Member.createLocal()`에 accountHash 인자 추가
- `Member.createSocial()`에 accountHash 인자 추가
- `Member.changeAccount()` 추가

계좌 변경 메서드의 인자 구성:

```java
changeAccount(
    bankCode,
    encryptedAccountNo,
    accountHash,
    accountHolder
);
```

회원 생성 시 AES 암호문과 HMAC 값을 함께 저장합니다.

계좌 정보가 실제로 변경되면 은행 코드, 계좌 암호문, HMAC, 예금주를 갱신하고 `accountUpdatedAt`도 변경합니다.

#### MemberRepository

파일: `infrastructure/repository/MemberRepository.java`

| 메서드 | 사용 목적 |
| --- | --- |
| existsByAccountHash(hash) | 신규 가입 시 동일 계좌 존재 여부 확인 |
| existsByAccountHashAndIdNot(hash, memberId) | 계좌 변경 시 본인을 제외한 다른 회원의 중복 계좌 확인 |

신규 회원가입에서는 전체 회원을 대상으로 중복 여부를 확인합니다.

기존 회원의 계좌 변경에서는 본인의 계좌를 중복으로 판단하지 않도록 자신의 회원 ID를 제외합니다.

#### 이후 회원 탈퇴 기능의 변경

#407에서는 `Member.withdraw()`가 회원 탈퇴 시 `accountHash`를 null로 변경하도록 추가했습니다.

따라서 탈퇴한 회원의 기존 계좌는 다른 회원이 다시 등록할 수 있습니다.

다만 다른 활동 회원이 동일한 계좌를 사용하고 있다면 중복 검증은 그대로 적용됩니다.

</details>

---

<a name="section-4"></a>

<details>
<summary><h2>4. 회원가입 및 소셜 가입의 중복 검증</h2></summary>

### 4-1. 중복 검증 적용 범위

계좌 변경 기능에만 중복 검증을 적용하면 신규 회원가입을 통해 동일한 계좌를 등록할 수 있습니다.

따라서 다음 세 가지 경로에 동일한 HMAC 기반 중복 검증을 적용했습니다.

| 경로 | 중복 검증 |
| --- | --- |
| 로컬 회원가입 | 적용 |
| 소셜 회원가입 | 적용 |
| 기존 회원 계좌 변경 | 적용 |

수정 파일:

- `member/application/SignupService.java`
- `member/application/SocialSignupService.java`
- `domain/exception/MemberErrorCode.java`

기존 이메일·닉네임·휴대폰 번호 중복 검증에 계좌 중복 확인을 추가했습니다.

```java
String accountHash = memberHmac.accountHash(
    command.bankCode(),
    command.accountNo()
);

if (memberRepository.existsByAccountHash(accountHash)) {
    throw new BusinessException(MemberErrorCode.DUPLICATE_ACCOUNT);
}
```

중복 검증에 사용한 동일한 `accountHash`를 `Member.createLocal()` 또는 `Member.createSocial()`에 전달합니다.

이미 다른 회원이 등록한 계좌라면 `409 DUPLICATE_ACCOUNT`를 반환하고 계좌 암호화 및 회원 저장으로 진행하지 않습니다.

### 4-2. 사전 조회만으로 해결되지 않는 동시성 문제

애플리케이션에서 계좌 중복 여부를 조회한 뒤 저장하는 방식만으로는 동시 요청의 중복을 방지할 수 없습니다.

서로 다른 두 회원이 동시에 같은 계좌를 등록하는 경우를 고려했습니다.

```mermaid
sequenceDiagram
    participant A as 회원 A
    participant DB as PostgreSQL
    participant B as 회원 B

    A->>DB: 중복 계좌 조회
    DB-->>A: 없음
    B->>DB: 중복 계좌 조회
    DB-->>B: 없음

    A->>DB: 계좌 저장 시도
    B->>DB: 계좌 저장 시도

    Note over A,B: DB UNIQUE 제약이 없다면<br/>두 요청 모두 저장될 가능성이 있음
```

중복 조회 시점과 실제 저장 시점이 다르므로 사전 조회만으로는 중복 등록을 완전히 방지할 수 없습니다.

### 4-3. 사전 조회와 DB UNIQUE를 함께 사용한 이유

| 방식 | 고려 사항 |
| --- | --- |
| 애플리케이션 사전 조회만 | 중복이 이미 존재하는 경우는 확인할 수 있지만 동시 요청에 취약 |
| DB UNIQUE만 | 중복 저장은 방지하지만 일반적인 중복 요청도 DB 제약 예외 처리까지 진행 |
| 사전 조회 + DB UNIQUE | 일반적인 중복은 먼저 안내하고 동시 요청은 DB에서 최종 차단 |

사전 조회와 DB UNIQUE 제약을 함께 사용하는 방식을 선택했습니다.

```text
HMAC 계산
    ↓
계좌 중복 사전 조회
    ├─ 중복 있음
    │     → 409 DUPLICATE_ACCOUNT
    │
    └─ 중복 없음
          ↓
        저장 시도
          ↓
        DB UNIQUE 확인
          ├─ 성공 → 회원 생성
          └─ 충돌 → 409 DUPLICATE_ACCOUNT
```

일반적인 중복 요청은 애플리케이션에서 조기에 거절합니다.

사전 조회 이후 다른 요청이 같은 계좌를 등록한 경우에는 DB UNIQUE 제약이 최종 중복 저장을 방지합니다.

### 4-4. UNIQUE 제약 위반 예외 처리

회원가입에서는 `saveAndFlush()`를 사용하여 저장 과정에서 발생하는 UNIQUE 제약 위반을 해당 메서드의 예외 처리 구간에서 처리합니다.

DB 제약 위반 예외의 원인 메시지에 `uk_member_account_hash`가 포함되어 있으면 `DUPLICATE_ACCOUNT`로 변환합니다.

| 제약 위반 | 응답 |
| --- | --- |
| 이메일 UNIQUE | 해당 이메일 중복 오류 |
| 닉네임 UNIQUE | 해당 닉네임 중복 오류 |
| 휴대폰 UNIQUE | 해당 휴대폰 중복 오류 |
| 계좌 HMAC UNIQUE | 409 DUPLICATE_ACCOUNT |
| 예상하지 못한 제약 오류 | 기존 예외 전파 |

예상하지 못한 DB 제약 오류까지 임의로 409로 변환하지 않습니다.

다만 현재 구현은 DB 오류 메시지에서 제약 이름을 찾는 방식이므로 DB 또는 JDBC 드라이버의 오류 메시지 형식이 달라질 경우 예외 매핑에 영향을 받을 수 있습니다.

실제 PostgreSQL을 사용하는 통합 테스트에서 제약 이름의 전달과 중복 계좌 오류 매핑을 확인했습니다.

제약 이름 판별 방식의 한계와 이후 개선 사례는 11-7에 정리했습니다.

</details>

---

<a name="section-5"></a>

<details>
<summary><h2>5. 이메일 재인증 및 인증 버전 관리</h2></summary>

### 5-1. 로그인 인증과 계좌 변경 인증 분리

계좌는 실제 환급과 정산금 인출에 사용되는 정보입니다.

Access JWT를 보유하고 있다는 이유만으로 계좌를 변경할 수 있도록 허용하지 않고 추가적인 이메일 재인증을 요구했습니다.

로컬 회원과 카카오 소셜 회원 모두 이메일 재인증을 사용합니다.

| 인증 수단 | 역할 | 유효기간 |
| --- | --- | --- |
| Access JWT | 로그인 회원 식별 및 일반 API 인증 | 30분 |
| Refresh Token | Access Token 재발급 | 기존 정책 유지 |
| 이메일 인증번호 | 등록 이메일을 통한 재인증 | 5분 |
| 계좌 변경 토큰 | 계좌 변경 요청 1회 허용 | 10분 |
| 비밀번호 재설정 토큰 | 비밀번호 재설정 요청 1회 허용 | 30분 |

JWT에 별도의 계좌 변경 권한을 추가하는 대신 기존 로그인 인증 위에 계좌 변경 전용 토큰을 추가했습니다.

Access Token만 보유하고 있는 경우에는 계좌를 변경할 수 없습니다.

### 5-2. 이메일 인증 서비스 확장

기존 이메일 인증 서비스를 재사용하되 계좌 변경 목적의 발송과 검증 메서드를 추가했습니다.

수정 파일:

`auth/application/EmailVerificationService.java`

| 메서드 | 역할 |
| --- | --- |
| sendAccountChangeCode(email, binding) | 계좌 변경 인증번호 발송 요청 |
| verifyAccountChangeCode(email, code) | 인증번호 검증 및 발송 당시 VerificationBinding 반환 |
| issueCode(email, purpose, binding) | 공통 인증번호 발송 처리 |
| requireMatched(result) | 인증번호 검증 결과에 따른 오류 처리 |

기존에 정의되어 있던 `ACCOUNT_CHANGE` 인증 목적을 로그인 전용 경로에서 활성화했습니다.

### 5-3. 인증번호 발송 및 검증 정책

| 항목 | 설정 |
| --- | --- |
| 인증번호 | 숫자 6자리 |
| 유효기간 | 5분 |
| 오답 제한 | 5회 |
| 5회 오답 시 | 인증번호 폐기 |
| 재발송 제한 | 동일 이메일 기준 60초 |
| 일일 발송 제한 | 계좌 변경 목적별 첫 발송 예약부터 24시간 동안 최대 5회 |
| 발송 제한 응답 | 429 + Retry-After |

인증번호를 받을 이메일은 클라이언트 요청으로 받지 않습니다.

로그인한 회원의 ID를 기준으로 DB에서 등록 이메일을 조회한 뒤 발송합니다.

따라서 Access Token을 보유한 사용자가 다른 이메일 주소를 지정하여 계좌 변경 인증번호를 받을 수 없습니다.

### 5-4. 비밀번호 재설정과 처리 흐름을 구분한 이유

비밀번호 재설정은 비로그인 상태에서 사용할 수 있는 기능입니다.

따라서 요청한 이메일의 가입 여부나 가입 유형이 API 응답을 통해 노출되지 않도록 별도의 정책이 적용됩니다.

반면 계좌 변경은 로그인한 회원을 대상으로 하며 이미 회원이 식별되어 있는 상태입니다.

| 구분 | 비밀번호 재설정 | 계좌 변경 |
| --- | --- | --- |
| 로그인 필요 | 없음 | 필요 |
| 이메일 | 요청에서 받음 | 회원 DB에서 조회 |
| 회원 존재 여부 노출 방지 | 필요 | 기존 인증을 통해 회원 식별 |
| 인증 목적 | 비밀번호 재설정 | 계좌 변경 |
| 토큰 유효기간 | 30분 | 10분 |

발송 제한과 인증번호 저장 구조는 공유하지만 서로 다른 보안 정책까지 하나의 처리 흐름으로 통합하지 않았습니다.

비밀번호 재설정은 `sendResetCode()`로 별도로 유지했습니다.

### 5-5. VerificationBinding 공용화

기존 비밀번호 재설정 기능에서는 인증 당시의 회원 ID와 인증 버전을 저장하기 위해 `ResetTarget`을 사용하고 있었습니다.

계좌 변경에도 동일한 정보가 필요했습니다.

| 대안 | 고려 사항 |
| --- | --- |
| 계좌 변경용 record 별도 생성 | 기존 코드 변경은 적지만 회원 ID와 인증 버전의 문자열 생성 및 파싱이 중복 |
| 공통 VerificationBinding 사용 | 동일한 인증 시점 정보와 저장 형식을 재사용 가능 |

비밀번호 재설정과 계좌 변경에서 공통으로 사용하는 정보이므로 `VerificationBinding`이라는 record로 분리했습니다.

기능 추가와 기존 코드의 구조 변경을 구분하기 위해 별도의 리팩터링 커밋으로 진행했습니다.

추가 파일:

`auth/domain/VerificationBinding.java`

```java
public record VerificationBinding(
    Long memberId,
    int tokenVersion
) {
    // toBinding() / fromBinding()
}
```

Redis 저장 형식:

```text
7:3

memberId = 7
tokenVersion = 3
```

회원 ID는 토큰의 소유 회원을 확인하는 데 사용합니다.

인증 버전은 재인증 이후 회원의 인증 상태가 변경되었는지 확인하는 데 사용합니다.

### 5-6. 재인증 이후 인증 상태 변경

이메일 인증번호가 발송된 이후에도 회원의 인증 상태는 달라질 수 있습니다.

예를 들어 인증번호를 발송한 뒤 비밀번호가 변경될 수 있습니다.

```text
인증번호 발송 시점

memberId = 7
tokenVersion = 3
    ↓
비밀번호 변경
    ↓
현재 회원 상태

memberId = 7
tokenVersion = 4
    ↓
기존 인증번호 검증 요청
    ↓
인증 버전 불일치
    ↓
계좌 변경 토큰 발급 거절
```

계좌 변경 토큰을 이미 발급받은 뒤 인증 버전이 변경되는 경우도 고려했습니다.

```text
계좌 변경 토큰 발급

tokenVersion = 3
    ↓
비밀번호 변경 또는 회원 단위 인증 폐기
    ↓
DB tokenVersion = 4
    ↓
기존 계좌 변경 토큰으로 PATCH 요청
    ↓
회원 행 잠금 안에서 인증 버전 비교
    ↓
계좌 변경 거절
```

인증 버전은 토큰 발급 시점과 실제 계좌 변경 시점에 다시 확인합니다.

이메일 인증에 성공한 이력이 있더라도 이후 인증 상태가 변경되었다면 이전 인증으로 계좌를 변경할 수 없습니다.

계좌 변경 자체는 `tokenVersion`을 증가시키지 않으며 기존 로그인 세션을 일괄 폐기하지 않습니다.

### 5-7. 계좌 변경 인증 메일

수정 파일:

`auth/infrastructure/mail/VerificationMailSender.java`

계좌 변경 목적의 인증 메일을 추가했습니다.

- 제목: `[RePlant] 계좌 변경 인증번호 안내`
- 인증번호 및 유효시간 표시
- 본인이 요청하지 않았다면 인증번호를 입력하지 않도록 안내
- 로컬 회원은 비밀번호 변경을 안내
- 소셜 회원은 소셜 계정의 보안 설정 확인을 안내

기존 회원가입 및 비밀번호 재설정 인증 메일은 유지했습니다.

### 5-8. 메일 발송 실패 로그와 개인정보 보호

기존에는 인증 메일 발송에 실패했을 때 이메일 주소와 예외 객체가 로그에 기록되었습니다.

메일 발송 과정에서 발생할 수 있는 개인정보 노출을 줄이기 위해 로그의 기록 범위를 변경했습니다.

수정 대상은 다음과 같습니다.

- `EmailVerificationService.java` — 2곳
- `AccountReminderService.java` — 1곳

변경 전:

```java
log.error("인증 메일 발송 실패: email={}", email, e);
```

변경 후:

```java
log.error(
    "인증 메일 발송 실패: purpose={}, cause={}",
    purpose,
    e.getClass().getSimpleName()
);
```

이메일 주소만 제거하는 것으로는 충분하지 않았습니다.

예외 객체를 함께 기록하면 예외 메시지나 스택 트레이스에 SMTP 응답과 수신 이메일 주소가 포함될 수 있기 때문입니다.

| 방식 | 고려 사항 |
| --- | --- |
| 이메일 원문만 제거하고 예외 객체 유지 | 상세한 장애 원인 확인은 가능하지만 예외 메시지를 통한 이메일 노출 가능 |
| 이메일 및 예외 객체 제거 | 해당 로그의 민감정보 노출 가능성을 줄일 수 있지만 상세 진단 정보 감소 |

이메일 원문과 예외 객체를 제거하고 인증 목적과 예외 종류만 기록하도록 변경했습니다.

모든 로그를 회원 ID로 변경하지 않은 이유는 회원가입 인증번호 발송 시점에는 아직 회원이 생성되지 않았기 때문입니다.

이후 #421에서 메일 비동기 발송을 적용하면서 SMTP 실패 처리 위치와 로그 수준은 변경되었지만 민감정보를 기록하지 않는 원칙은 유지했습니다.

</details>

---

<a name="section-6"></a>

<details>
<summary><h2>6. 계좌 변경 전용 일회용 토큰</h2></summary>

### 6-1. 토큰 생성 방식

계좌 변경 전용 토큰은 JWT가 아닌 랜덤 문자열을 사용합니다.

신규 파일:

- `account/application/AccountChangeService.java`
- `account/application/AccountChangeTokenResult.java`
- `account/infrastructure/AccountChangeTokenStore.java`

`AccountChangeService.newToken()`에서 SecureRandom으로 32바이트 난수를 생성합니다.

생성한 난수를 패딩 없는 Base64url 형식으로 인코딩하여 43글자의 토큰을 만듭니다.

| 항목 | 설정 |
| --- | --- |
| 난수 생성 | SecureRandom |
| 난수 크기 | 32바이트 |
| 인코딩 | Base64url |
| 패딩 | 사용하지 않음 |
| 토큰 길이 | 43글자 |
| 유효기간 | 10분 |

### 6-2. Redis 저장 구조

클라이언트에게 전달한 토큰 원문을 Redis에 그대로 저장하지 않습니다.

토큰 원문의 SHA-256 해시를 계산하여 Redis 키로 사용합니다.

```text
Key:
auth:account-change:{SHA256(token)}

Value:
{memberId}:{tokenVersion}

TTL:
600초
```

| 항목 | 값 |
| --- | --- |
| 키 | auth:account-change:{토큰 해시} |
| 값 | 회원 ID 및 인증 버전 |
| TTL | 600초 |
| 토큰 원문 저장 | 하지 않음 |
| 재사용 | 불가 |

계좌 변경 요청을 받으면 제출된 토큰 원문의 SHA-256 해시를 계산하고 Redis에서 해당 키를 조회합니다.

### 6-3. 토큰 SHA-256과 계좌 HMAC-SHA256의 차이

두 기능에서 사용하는 해시는 목적이 다릅니다.

| 구분 | 계좌 변경 토큰 | 계좌 중복 검증 |
| --- | --- | --- |
| 입력 | SecureRandom으로 생성한 랜덤 토큰 | 은행 코드 및 계좌번호 |
| 알고리즘 | SHA-256 | HMAC-SHA256 |
| 별도 비밀키 | 없음 | MEMBER_HMAC_KEY |
| 목적 | 발급한 토큰 식별 | 동일 계좌 중복 판정 |
| 원문 사용 | 토큰 제출 시 검증 | 실제 지급 업무는 AES 암호문 복호화 |

계좌 변경 토큰은 충분한 난수 공간을 가진 값이므로 SHA-256 해시를 키로 사용하는 방식이 적합합니다.

반면 계좌번호는 입력 형식과 길이가 정해져 있어 후보 값을 추정할 수 있으므로 비밀키를 사용하는 HMAC을 적용했습니다.

### 6-4. 토큰 저장소를 분리한 이유

기존 비밀번호 재설정 기능에도 일회용 토큰 저장소가 존재했습니다.

다만 비밀번호 재설정과 계좌 변경은 목적과 유효기간이 다릅니다.

| 토큰 | Redis 키 | TTL |
| --- | --- | --- |
| 비밀번호 재설정 | auth:password-reset:* | 30분 |
| 계좌 변경 | auth:account-change:* | 10분 |

회원 ID와 인증 버전을 저장하는 형식은 `VerificationBinding`을 통해 공유합니다.

토큰 저장소와 Redis 키 네임스페이스는 목적별로 분리하여 다른 기능에서 발급한 토큰이 계좌 변경에 사용되지 않도록 했습니다.

### 6-5. 토큰 조회와 소비

`AccountChangeTokenStore`는 저장, 조회, 소비를 구분합니다.

```java
save(token, binding, ttl);

find(token);

take(token);
```

| 메서드 | 역할 |
| --- | --- |
| save() | 토큰 해시와 인증 정보를 Redis에 저장 |
| find() | 토큰 정보 조회, 삭제하지 않음 |
| take() | Redis GETDEL을 사용하여 조회 및 삭제 |

`find()`와 `take()`를 분리한 이유는 토큰이 유효하더라도 실제 계좌를 변경할 수 있는 상태인지 먼저 확인해야 하기 때문입니다.

회원 잠금이나 중복 계좌 검증에 실패한 요청까지 토큰을 소비하면 사용자가 불필요하게 이메일 인증을 반복해야 합니다.

구체적인 토큰 소비 시점과 실패 처리 정책은 8절에 정리했습니다.

</details>

---

<a name="section-7"></a>

<details>
<summary><h2>7. API 설계 및 요청 처리 규칙</h2></summary>

### 7-1. 신규 API

계좌 변경에 필요한 인증번호 발송, 토큰 발급, 계좌 변경의 세 가지 API를 추가했습니다.

모든 API는 로그인 필수 경로입니다.

신규 파일:

- `account/presentation/AccountController.java`
- `account/presentation/dto/`

| Method | 경로 | 역할 |
| --- | --- | --- |
| POST | /api/v1/users/me/account/verifications | 이메일 인증번호 발송 |
| POST | /api/v1/users/me/account/changeTokens | 인증번호 검증 및 계좌 변경 토큰 발급 |
| PATCH | /api/v1/users/me/account | 실제 계좌 변경 |

### 7-2. 이메일 인증번호 발송

```http
POST /api/v1/users/me/account/verifications
Authorization: Bearer {AccessToken}
```

요청 본문은 사용하지 않습니다.

로그인한 회원의 ID로 DB에서 회원을 조회하고 등록 이메일로 인증번호 발송을 요청합니다.

성공 응답의 data:

```json
{
  "expiresIn": 300,
  "resendAvailableIn": 60
}
```

| 상황 | 응답 |
| --- | --- |
| 정상 요청 | 200 |
| 로그인하지 않은 요청 | 401 |
| 활동 중인 회원이 아님 | 404 MEMBER_NOT_FOUND |
| 이메일 발송 제한 | 429 + Retry-After |

#421 이후에는 200 응답이 인증번호 저장 및 메일 작업 제출까지 완료되었음을 의미합니다.

실제 SMTP 발송 성공이나 메일 수신 여부는 별개입니다.

### 7-3. 계좌 변경 토큰 발급

```http
POST /api/v1/users/me/account/changeTokens
Authorization: Bearer {AccessToken}
Content-Type: application/json
```

요청:

```json
{
  "code": "123456"
}
```

성공 응답의 data:

```json
{
  "accountChangeToken": "...",
  "expiresIn": 600
}
```

처리 과정:

```text
로그인 회원 확인
    ↓
회원 DB의 이메일 조회
    ↓
인증번호 검증
    ↓
인증번호 발송 당시 회원 ID 확인
    ↓
현재 인증 버전 확인
    ↓
계좌 변경 토큰 발급
```

인증번호가 올바르지 않으면 해당 이메일 인증 오류를 반환합니다.

인증번호 발송 당시와 현재 회원 상태 또는 인증 버전이 달라졌다면 `400 ACCOUNT_VERIFICATION_INVALID`를 반환합니다.

### 7-4. 계좌 변경 요청

```http
PATCH /api/v1/users/me/account
Authorization: Bearer {AccessToken}
Content-Type: application/json
```

요청:

```json
{
  "accountChangeToken": "...",
  "bankCode": "004",
  "accountNo": "01234567890",
  "accountHolder": "예금주"
}
```

성공 시 200과 계좌 변경 완료 메시지를 반환합니다.

응답에는 계좌번호 원문을 포함하지 않습니다.

실제 변경된 계좌 정보는 `GET /api/v1/users/me`를 통해 다시 조회합니다.

내 정보 조회에서는 계좌번호의 뒤 4자리만 표시합니다.

### 7-5. 요청 검증 및 민감정보 처리

회원 ID는 `@AuthenticationPrincipal AuthMember`에서 추출합니다.

회원 ID와 이메일을 요청 본문에서 받지 않습니다.

`AccountChangeRequest`는 기존 회원가입과 동일한 계좌 정보 입력 규칙을 사용합니다.

| 항목 | 검증 규칙 |
| --- | --- |
| 은행 코드 | 숫자 3자리 |
| 계좌번호 | 숫자 10~14자리 |
| 예금주 | 최대 50자 |
| 계좌 변경 토큰 | 필수 |

`AccountChangeRequest`와 `AccountChangeCommand`의 `toString()`에는 계좌번호와 토큰 원문을 마스킹하도록 구성했습니다.

계좌 변경 과정에서 요청 객체가 로그에 출력되더라도 해당 `toString()`을 통한 원문 노출을 방지하기 위한 처리입니다.

### 7-6. 공개 이메일 인증 API와 분리

기존 공개 이메일 인증 API에 `ACCOUNT_CHANGE` 목적을 허용하는 방식도 가능했습니다.

그러나 계좌 변경 인증은 항상 현재 로그인한 회원을 기준으로 처리해야 합니다.

따라서 공개 이메일 인증 API가 아닌 `users/me/account` 하위에 로그인 전용 경로를 구성했습니다.

다음 공개 경로에 `purpose: ACCOUNT_CHANGE`를 전달하더라도 허용하지 않습니다.

```text
POST /api/v1/auth/email/send

POST /api/v1/auth/email/verify
```

응답:

```text
400 EMAIL_PURPOSE_NOT_SUPPORTED
```

이메일 인증의 내부 저장·검증 구조는 재사용하되 외부에 공개되는 API의 인증 조건은 구분했습니다.

### 7-7. PATCH를 사용한 이유

계좌 변경은 회원 리소스 전체를 교체하는 작업이 아닙니다.

회원 정보 중 은행 코드, 계좌번호, 예금주에 해당하는 일부 필드만 변경합니다.

따라서 PATCH를 사용했습니다.

기존 닉네임 및 비밀번호 변경 API와도 동일한 방식입니다.

```text
PATCH /api/v1/users/me/nickname

PATCH /api/v1/users/me/password

PATCH /api/v1/users/me/account
```

### 7-8. 이메일 발송 제한 응답

`AccountController`에서 `EmailCooldownException`을 처리하여 HTTP 429 응답과 `Retry-After` 헤더를 반환합니다.

프론트엔드는 해당 값을 이용하여 인증번호를 다시 발송할 수 있는 시점을 확인할 수 있습니다.

</details>

---

<a name="section-8"></a>

<details open>
<summary><h2>8. 계좌 변경 처리 순서와 동시성 제어</h2></summary>

### 8-1. 실제 계좌 변경 처리 순서

핵심 파일:

`account/application/AccountChangeService.java`

관련 파일:

- `infrastructure/lock/MemberLocker.java`
- `infrastructure/repository/MemberRepository.java`
- `domain/Member.java`

계좌 변경은 `@Transactional`이 적용된 `changeAccount()`에서 처리합니다.

| 순서 | 실제 코드 동작 | 목적 |
| --- | --- | --- |
| 1 | @Valid 요청 검증 | 형식 오류 조기 거절 |
| 2 | 토큰 find() | 토큰을 소비하지 않고 소유 회원 확인 |
| 3 | 회원 행 잠금 | 동일 회원의 변경 요청 및 인증 폐기와 처리 순서 통일 |
| 4 | 회원 상태 및 인증 버전 확인 | 이전 인증 상태에서 발급한 토큰 거절 |
| 5 | HMAC 중복 조회 | 다른 회원의 계좌와 중복되면 조기 거절 |
| 6 | 토큰 take() | GETDEL로 일회용 토큰 소비 |
| 7 | 동일 계좌 정보 확인 | 실제 변경이 필요한지 판단 |
| 8 | AES 암호화 및 Member.changeAccount() | 계좌 정보 갱신 |
| 9 | flush() | DB UNIQUE 제약 충돌 확인 |

이메일 인증번호 발송 과정은 실제 계좌 변경 DB 트랜잭션에 포함하지 않습니다.

계좌 변경 중에는 다른 서비스의 API를 호출하지 않습니다.

### 8-2. GETDEL을 어느 시점에 수행할 것인가

계좌 변경 토큰은 일회용이므로 사용한 토큰은 다시 사용할 수 없어야 합니다.

다만 요청이 들어왔다는 이유만으로 토큰을 즉시 삭제하면 실제 계좌 변경 가능 여부와 관계없이 토큰이 소비됩니다.

| 대안 | 장단점 |
| --- | --- |
| 요청 시작 시 바로 GETDEL | 구현은 단순하지만 회원 잠금 실패나 중복 계좌 입력에도 토큰이 소모됨 |
| 사전 검증 후 GETDEL | 실제 변경 가능한 조건을 먼저 확인하여 불필요한 재인증을 줄일 수 있음 |

사전 검증 이후 GETDEL을 수행하는 방식을 선택했습니다.

```text
토큰 조회(find)
    ↓
회원 행 잠금
    ↓
회원 상태 · 인증 버전 확인
    ↓
다른 회원의 계좌 중복 확인
    ↓
토큰 소비(GETDEL)
    ↓
실제 DB 저장
```

형식 오류, 회원 잠금 대기 실패, 이미 다른 회원이 등록한 계좌와의 중복 등은 토큰을 소비하기 전에 확인합니다.

이 경우 유효한 토큰을 다시 사용할 수 있으므로 사용자가 이메일 인증을 처음부터 반복할 필요가 없습니다.

### 8-3. GETDEL을 이용한 일회용 처리

토큰 조회와 삭제를 별도의 Redis 명령으로 실행하면 동일한 토큰을 사용하는 여러 요청이 모두 조회에 성공할 수 있습니다.

GETDEL은 Redis에서 값을 읽고 삭제하는 작업을 하나의 명령으로 수행합니다.

```mermaid
sequenceDiagram
    participant A as 요청 A
    participant R as Redis
    participant B as 요청 B

    Note over A,B: 동일한 토큰을 제출한 두 요청

    A->>R: GETDEL
    R-->>A: 저장된 VerificationBinding 반환
    Note over A: 변경 진행

    B->>R: GETDEL
    R-->>B: null
    Note over B: 토큰 오류
```

먼저 실행된 GETDEL만 기존 토큰 값을 얻을 수 있습니다.

`take()`의 반환 값은 앞서 `find()`에서 조회한 `VerificationBinding`과도 비교합니다.

토큰이 이미 소비되었거나 조회한 정보와 일치하지 않으면 실제 DB 변경을 진행하지 않습니다.

회원 행 잠금은 같은 회원의 변경 요청을 순서대로 처리하는 장치이고, GETDEL은 토큰의 일회용 소비를 보장하는 장치입니다.

두 기능의 책임을 구분했습니다.

### 8-4. 실패 시점별 토큰 처리 정책

| 상황 | HTTP 응답 | 토큰 상태 |
| --- | --- | --- |
| 요청 형식 오류 | 400 | 유지 |
| 회원 행 잠금 조회 대기 초과 | 409 MEMBER_BUSY | 유지 |
| 다른 회원의 계좌와 중복 — 사전 조회 | 409 DUPLICATE_ACCOUNT | 유지 |
| 토큰 없음·만료·이미 사용 | 400 INVALID_ACCOUNT_CHANGE_TOKEN | 재사용 불가 |
| 다른 회원의 토큰 제출 | 400 INVALID_ACCOUNT_CHANGE_TOKEN | 소비하지 않음 |
| 토큰 발급 이후 인증 버전 변경 | 400 INVALID_ACCOUNT_CHANGE_TOKEN | 남아 있더라도 사용 불가 |
| 실제 계좌 변경 성공 | 200 | 소비 |
| 본인의 기존 계좌 정보와 동일 | 200, DB 변경 없음 | 소비 |
| GETDEL 직전에 다른 요청이 토큰 소비 | 400 INVALID_ACCOUNT_CHANGE_TOKEN | 이미 소비됨 |
| GETDEL 이후 DB UNIQUE 충돌 | 409 DUPLICATE_ACCOUNT | 소비 |
| GETDEL 이후 DB 저장 실패 | 서버 오류 | 소비 |

토큰이 유효한 상태에서 입력값이나 일시적인 잠금 문제가 발생한 경우에는 토큰을 유지합니다.

반면 GETDEL 이후 발생한 실패는 이미 토큰이 소비된 상태이므로 다시 이메일 인증을 받아야 합니다.

### 8-5. 다른 회원의 토큰을 소비하지 않는 이유

다른 회원에게 발급된 계좌 변경 토큰을 제출하는 경우도 고려했습니다.

토큰의 존재 여부를 확인했다고 해서 해당 요청이 토큰을 사용할 권한을 가진 것은 아닙니다.

```text
로그인 회원 ID = 10

토큰 소유 회원 ID = 7
    ↓
find()에서 회원 ID 불일치 확인
    ↓
INVALID_ACCOUNT_CHANGE_TOKEN
    ↓
GETDEL 실행하지 않음
```

토큰 소유권이 일치하지 않는 요청은 GETDEL 전에 거절합니다.

따라서 잘못된 회원이 토큰을 제출하더라도 원래 소유자의 토큰을 임의로 소비하지 않습니다.

원래 소유자는 유효기간과 인증 버전 등의 조건이 충족되면 해당 토큰을 사용할 수 있습니다.

### 8-6. Redis와 PostgreSQL의 트랜잭션 구분

Redis GETDEL과 PostgreSQL의 DB 트랜잭션은 하나의 원자적 트랜잭션이 아닙니다.

```text
Redis GETDEL 성공
    ↓
계좌 변경 토큰 삭제
    ↓
PostgreSQL 저장 시도
    ↓
DB UNIQUE 충돌 또는 저장 실패
    ↓
DB 트랜잭션 롤백
```

이 경우 DB 변경은 롤백되지만 Redis에서 삭제한 토큰은 자동으로 복구되지 않습니다.

토큰을 복구하는 방식은 일회용 토큰의 사용 상태를 다시 관리해야 하고 중복 사용 가능성도 고려해야 합니다.

DB 저장 실패 이후에도 소비한 토큰을 되살리지 않는 방식을 선택했습니다.

이 경우 사용자는 이메일 인증부터 다시 진행해야 합니다.

사용자 편의를 위해 토큰을 복구하는 것보다 토큰의 일회용 사용을 유지하는 방향으로 결정했습니다.

### 8-7. 회원 행 잠금의 역할

기존 `MemberLocker`를 재사용하여 계좌 변경 시 회원 행을 잠급니다.

PostgreSQL의 `SELECT ... FOR UPDATE`를 사용합니다.

회원 행 잠금이 필요한 이유는 계좌 변경 과정에 다음과 같은 다른 회원 변경 작업이 함께 발생할 수 있기 때문입니다.

- 같은 회원의 추가 계좌 변경 요청
- 비밀번호 변경
- 회원 단위 인증 정보 폐기
- 회원 탈퇴

회원 행 잠금을 확보한 이후 현재 회원 상태와 인증 버전을 다시 확인합니다.

| 항목 | 처리 |
| --- | --- |
| 잠금 대상 | 해당 회원의 DB 행 |
| 잠금 방식 | SELECT ... FOR UPDATE |
| 잠금 조회 대기 제한 | 기본 3초 |
| 대기 제한 초과 | 409 MEMBER_BUSY |
| 잠금 실패 시 토큰 | 유지 |

회원 행 잠금 조회에 성공하면 이전 `lock_timeout` 설정으로 복구합니다.

따라서 회원 행 잠금 조회의 3초 제한이 이후 모든 DB 작업에 동일하게 적용되는 것은 아닙니다.

### 8-8. 회원 행 잠금과 DB UNIQUE의 차이

회원 행 잠금은 동일한 회원에 대한 변경 요청을 순서대로 처리합니다.

그러나 서로 다른 회원이 같은 계좌를 등록하는 경우에는 각자 다른 회원 행을 잠급니다.

```mermaid
sequenceDiagram
    participant A as 회원 A
    participant DB as PostgreSQL
    participant B as 회원 B

    A->>DB: 회원 A 행 잠금
    B->>DB: 회원 B 행 잠금

    A->>DB: 동일 계좌 등록 시도
    DB-->>A: 저장 성공

    B->>DB: 동일 계좌 등록 시도
    Note over DB,B: UNIQUE 충돌 여부 확정을 위해 대기

    A->>DB: 트랜잭션 커밋
    DB-->>A: 커밋 완료
    DB-->>B: UNIQUE 제약 위반

    Note over A,B: account_hash UNIQUE<br/>중복 저장 최종 차단
```

위 그림은 회원 A의 트랜잭션이 먼저 계좌 정보를 저장하고 커밋한 경우를 예시로 나타낸 것입니다.

실제 요청의 성공 순서는 트랜잭션 실행 순서와 커밋 결과에 따라 달라집니다.

따라서 회원 행 잠금만으로 서로 다른 회원의 계좌 중복 등록을 방지할 수 없습니다.

| 문제 | 해결 방식 |
| --- | --- |
| 동일 회원의 동시 변경 | 회원 행 잠금 |
| 서로 다른 회원의 동일 계좌 등록 | DB UNIQUE |
| 동일한 변경 토큰 재사용 | Redis GETDEL |
| 이전 인증 상태로 변경 시도 | 인증 버전 비교 |

각 기능이 해결하는 동시성 문제가 다르므로 함께 적용했습니다.

회원 행 잠금 조회의 3초 대기 제한은 서로 다른 회원 사이에서 발생하는 UNIQUE 제약 충돌의 대기 시간까지 제한하는 것은 아닙니다.

### 8-9. 본인의 기존 계좌로 다시 변경 요청하는 경우

계좌 변경 요청이 성공하더라도 실제 계좌 정보가 달라지지 않을 수 있습니다.

#### 은행 코드·계좌번호·예금주가 모두 동일

현재 계좌 정보와 요청 정보가 모두 동일하면 DB를 변경하지 않습니다.

- 200 응답
- 계좌 암호문 유지
- accountUpdatedAt 유지
- 계좌 변경 토큰 소비

동일한 정보라는 이유로 이미 검증된 변경 토큰을 계속 사용할 수 있도록 유지하지는 않습니다.

#### 은행 코드·계좌번호는 동일하지만 예금주만 변경

예금주가 변경된 경우는 정상적인 계좌 정보 변경으로 처리합니다.

현재 구현에서는 이 경우에도 계좌번호를 다시 AES로 암호화합니다.

따라서 계좌번호가 동일하더라도 새로운 nonce에 의해 암호문이 달라질 수 있습니다.

`accountUpdatedAt`도 갱신합니다.

#### 기존 회원의 accountHash가 NULL

기존 회원의 `account_hash`가 NULL이면 저장된 HMAC으로 동일 계좌인지 판단할 수 없습니다.

정상적인 계좌 변경 흐름을 수행하고 새로운 HMAC을 계산하여 저장합니다.

### 8-10. 프론트엔드의 오류 처리

| 응답 | 처리 방향 |
| --- | --- |
| 요청 형식 오류 | 입력 수정 후 기존 토큰으로 재시도 |
| MEMBER_BUSY | 잠시 후 기존 토큰으로 재시도 |
| DUPLICATE_ACCOUNT | 다른 계좌 입력 후 재시도. 토큰 소비 시점에 따라 재인증이 필요할 수 있음 |
| INVALID_ACCOUNT_CHANGE_TOKEN | 이메일 재인증부터 진행 |

`DUPLICATE_ACCOUNT`는 사전 조회 단계에서도 발생할 수 있고 GETDEL 이후 DB UNIQUE 충돌에서도 발생할 수 있습니다.

따라서 동일한 에러 코드라도 토큰이 소비되었는지 여부는 다를 수 있습니다.

### 8-11. 계좌 변경 이벤트를 발행하지 않은 이유

다른 서비스에서 사용하는 회원 복제본에는 계좌 정보를 포함하지 않습니다.

계좌 정보는 지급 업무에 필요한 시점에 member 내부 API를 통해 조회합니다.

따라서 계좌 변경 시 다른 서비스의 회원 복제본을 갱신하기 위해 `MemberUpdated` 이벤트를 발행할 필요가 없습니다.

계좌 변경 과정에서 다른 서비스의 API 호출이나 회원 정보 변경 이벤트 발행은 수행하지 않습니다.

계좌 정보의 내부 API 제공 방식은 결제 담당자와 협의한 정책을 따릅니다.

관련 결정:

[ADR 0015 — 회원 이벤트 및 계좌 정보 제공 방식](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0015-member-topics-two-account-api.md)

</details>

---

<a name="section-9"></a>

<details>
<summary><h2>9. 패키지 구조와 책임 분리</h2></summary>

### 9-1. 패키지 구조

기준 경로:

`services/member/src/main/java/com/justcommit/backend/member/`

```text
member/
├── account/
│   ├── application/
│   │   ├── AccountChangeService.java
│   │   ├── AccountChangeCommand.java
│   │   └── AccountChangeTokenResult.java
│   ├── infrastructure/
│   │   └── AccountChangeTokenStore.java
│   └── presentation/
│       ├── AccountController.java
│       └── dto/
│           ├── AccountChangeRequest.java
│           ├── AccountChangeTokenRequest.java
│           └── AccountChangeTokenResponse.java
│
├── auth/
│   ├── application/
│   │   ├── EmailVerificationService.java
│   │   ├── AccountReminderService.java
│   │   └── PasswordResetService.java
│   ├── domain/
│   │   └── VerificationBinding.java
│   └── infrastructure/
│       └── mail/
│           └── VerificationMailSender.java
│
├── domain/
│   └── Member.java
│
├── infrastructure/
│   ├── crypto/
│   │   └── MemberHmac.java
│   ├── repository/
│   │   └── MemberRepository.java
│   └── lock/
│       └── MemberLocker.java
│
└── member/
    └── application/
        ├── SignupService.java
        └── SocialSignupService.java
```

### 9-2. 주요 클래스의 역할

| 클래스 | 역할 |
| --- | --- |
| AccountController | HTTP 요청 처리, 입력 검증, Retry-After 응답 |
| AccountChangeService | 인증번호 발송, 토큰 발급, 계좌 변경 비즈니스 흐름 |
| AccountChangeTokenStore | Redis 토큰 저장, 조회, 소비 |
| AccountChangeRequest | PATCH 요청 값 및 형식 검증 |
| AccountChangeCommand | 계좌 변경에 필요한 값 전달 |
| AccountChangeTokenResult | 계좌 변경 토큰 발급 결과 |
| VerificationBinding | 회원 ID 및 인증 버전 저장 형식 |
| EmailVerificationService | 이메일 인증번호 발송·검증 및 목적별 정책 |
| VerificationMailSender | 인증 목적별 이메일 메시지 발송 |
| MemberHmac | 계좌 중복 검증용 HMAC 계산 |
| MemberLocker | 회원 행 잠금 |
| MemberRepository | 계좌 HMAC 중복 조회 및 회원 데이터 접근 |
| Member | 계좌 정보 변경 및 변경 시각 관리 |

### 9-3. 책임 분리 기준

HTTP 요청 처리, 이메일 인증 정책, 계좌 변경 비즈니스 로직, Redis 토큰 저장을 구분했습니다.

Controller는 요청의 형식과 인증 정보를 처리하고 실제 계좌 변경 흐름은 `AccountChangeService`에서 관리합니다.

Redis 접근은 `AccountChangeTokenStore`로 분리했습니다.

계좌 HMAC 계산은 회원가입과 계좌 변경에서 함께 사용하므로 별도의 암호화 관련 클래스인 `MemberHmac`에서 담당합니다.

이메일 인증과 계좌 변경에서 동일한 인증 시점 정보는 `VerificationBinding`으로 공유합니다.

다만 목적이 다른 인증 정책이나 토큰 저장소까지 무조건 공통화하지 않았습니다.

기존 코드의 책임을 유지하면서 필요한 공통 정보만 재사용하는 방향으로 구성했습니다.

</details>

---

<a name="section-10"></a>

<details>
<summary><h2>10. 테스트 및 검증</h2></summary>

### 10-1. 테스트 범위

계좌 변경 API의 정상 처리뿐 아니라 암호화 및 HMAC, DB 제약, 이메일 인증 정책, 일회용 토큰, 인증 버전, 회원 잠금 및 실패 이후 토큰 상태를 검증했습니다.

| 테스트 클래스 | 주요 검증 |
| --- | --- |
| MemberHmacTest | HMAC 결정성, 은행 구분, 앞자리 0 보존, 잘못된 키 처리 |
| MemberAccountHashIntegrationTest | 실제 PostgreSQL UNIQUE 제약 및 NULL 복수 허용 |
| SignupServiceTest | 로컬 가입 HMAC 저장 및 중복 계좌 처리 |
| SocialSignupServiceTest | 소셜 가입 HMAC 저장 및 중복 정책 |
| VerificationBindingTest | 회원 ID 및 인증 버전 문자열 생성·파싱 |
| EmailVerificationServiceTest | 계좌 변경 인증번호, 발송 제한, 오류 처리 |
| AccountReminderServiceTest | 메일 발송 실패 및 로그 민감정보 |
| VerificationMailSenderTest | 계좌 변경 메일 제목 및 본문 |
| AccountChangeServiceTest | 계좌 변경 처리 순서, 토큰 소비, 회원 상태 및 중복 처리 |
| AccountChangeTokenStoreTest | Redis 키, TTL, find 및 GETDEL |
| AccountChangeIntegrationTest | HTTP·PostgreSQL·Redis 통합 검증 |

### 10-2. HMAC 및 DB UNIQUE 검증

#### MemberHmacTest

다음 항목을 검증했습니다.

- 동일한 은행 코드와 계좌번호에 대한 HMAC 결과 일치
- 다른 은행의 동일한 계좌번호 구분
- 계좌번호 앞자리 0 보존
- 잘못된 HMAC 키 설정 시 실패

#### MemberAccountHashIntegrationTest

실제 PostgreSQL을 사용하는 통합 테스트에서 다음 내용을 확인했습니다.

| 검증 상황 | 결과 |
| --- | --- |
| 같은 account_hash 저장 | UNIQUE 제약 위반 |
| UNIQUE 제약 위반 시 제약 이름 | uk_member_account_hash 확인 |
| account_hash가 NULL인 회원 여러 명 저장 | 허용 |

애플리케이션의 모의 Repository만으로 DB 중복 제약을 검증하지 않고 실제 PostgreSQL의 제약 동작을 확인했습니다.

### 10-3. 회원가입 중복 검증

로컬 회원가입 및 소셜 회원가입에 HMAC 기반 계좌 검증을 추가하면서 기존 가입 서비스 테스트도 확장했습니다.

주요 검증 내용:

- 회원가입 시 accountHash 저장
- 이미 등록된 계좌에 대한 중복 오류
- 계좌 중복 시 회원 생성 중단
- DB UNIQUE 제약 위반 시 중복 오류 매핑
- 기존 회원가입 중복 검증 유지

### 10-4. 계좌 변경 서비스 테스트

`AccountChangeServiceTest` — 17개 테스트

주요 검증 항목은 다음과 같습니다.

| 검증 상황 | 확인 내용 |
| --- | --- |
| 인증번호 발송 | 회원 ID 및 인증 버전 연결 |
| 활동 중인 회원이 아님 | 인증번호 발송 차단 |
| 정상 인증번호 검증 | 계좌 변경 토큰 발급 |
| 인증번호 발송 이후 인증 버전 변경 | 토큰 발급 거절 |
| 다른 회원의 토큰 제출 | 토큰 소비 없이 거절 |
| 회원 행 잠금 대기 실패 | 토큰 유지 |
| 다른 회원의 계좌와 중복 | 토큰 유지 및 409 |
| find 이후 다른 요청이 토큰 소비 | take 결과에 따라 거절 |
| 동일 계좌 및 예금주 | DB 변경 없음, 토큰 소비 |
| 예금주만 변경 | 정상 계좌 변경 |
| DB UNIQUE 충돌 | 중복 계좌 오류로 변환 |

사전 검증에 실패하면 토큰을 소비하지 않고, GETDEL 이후에는 토큰을 다시 저장하지 않는 정책을 적용했습니다.

### 10-5. Redis 토큰 저장소 테스트

`AccountChangeTokenStoreTest`에서는 실제 토큰 저장 방식과 조회·소비 동작을 검증했습니다.

| 검증 항목 | 확인 내용 |
| --- | --- |
| 토큰 저장 | 원문 대신 SHA-256 해시 키 사용 |
| 저장 값 | 회원 ID 및 인증 버전 |
| TTL | 계좌 변경 토큰 유효기간 적용 |
| find() | 조회 이후 토큰 유지 |
| take() | GETDEL을 이용한 조회 및 삭제 |
| 재사용 | 소비된 토큰 조회 불가 |

### 10-6. 계좌 변경 API 통합 테스트

`AccountChangeIntegrationTest` — 10개 테스트

HTTP 요청과 PostgreSQL, Redis를 연동하여 계좌 변경 기능을 검증했습니다.

| 검증 상황 | 확인 결과 |
| --- | --- |
| 로그인 없이 호출 | 401 |
| 인증번호 발송 및 토큰 발급 | 정상 처리 |
| 인증번호 오답 | 인증 오류 |
| 인증번호 재발송 제한 | 429 및 Retry-After |
| 공개 이메일 인증 API에서 계좌 변경 목적 사용 | 거절 |
| 정상 계좌 변경 | 200 및 계좌 정보 갱신 |
| 변경 토큰 재사용 | 거절 |
| 형식 오류 및 사전 중복 확인 이후 재시도 | 기존 토큰 재사용 가능 |
| 토큰 발급 이후 인증 버전 변경 | 계좌 변경 거절 |
| 기존 계좌 정보와 동일한 요청 | 변경 시각 유지 |

정상 계좌 변경 이후의 응답과 테스트에서 검증한 로그에 계좌번호 및 토큰 원문이 포함되지 않는지도 확인했습니다.

### 10-7. 테스트 실행 결과

PR #489 작성 당시 CI는 비활성 상태였기 때문에 로컬에서 member 전체 테스트를 실행했습니다.

```bash
./gradlew :services:member:test
```

| 항목 | 결과 |
| --- | ---: |
| 기존 테스트 | 470개 |
| 추가 테스트 | 50개 |
| 전체 통과 | 520개 |
| 실패 | 0개 |
| 건너뜀 | 0개 |

추가한 테스트 클래스의 실행 결과 파일도 확인했습니다.

위 수치는 PR #489 당시의 로컬 테스트 실행 결과이며, 이후 인증 메일 비동기 발송, 회원 탈퇴, 카카오 연결 해제 웹훅 등의 작업을 통해 테스트가 추가되었습니다.

참고: [PR #489 테스트 실행 기록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489)

### 10-8. 관련 테스트 코드

테스트 파일 기준 경로:

`services/member/src/test/java/com/justcommit/backend/member/`

| 구분 | 파일 |
| --- | --- |
| HMAC 계산 | infrastructure/crypto/MemberHmacTest.java |
| PostgreSQL 제약 | infrastructure/repository/MemberAccountHashIntegrationTest.java |
| 일반 회원가입 | member/application/SignupServiceTest.java |
| 소셜 회원가입 | member/application/SocialSignupServiceTest.java |
| 인증 정보 저장 형식 | auth/domain/VerificationBindingTest.java |
| 이메일 인증 | auth/application/EmailVerificationServiceTest.java |
| 계좌 변경 서비스 | account/application/AccountChangeServiceTest.java |
| Redis 토큰 저장소 | account/infrastructure/AccountChangeTokenStoreTest.java |
| 계좌 변경 통합 테스트 | account/presentation/AccountChangeIntegrationTest.java |

주요 코드 및 테스트:

- [PR #489 변경 파일 및 구현 코드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489/files)
- [AccountChangeServiceTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/56feebbc67a9d4e7ef20eb02e3bb2378cb228568/services/member/src/test/java/com/justcommit/backend/member/account/application/AccountChangeServiceTest.java)
- [AccountChangeIntegrationTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/56feebbc67a9d4e7ef20eb02e3bb2378cb228568/services/member/src/test/java/com/justcommit/backend/member/account/presentation/AccountChangeIntegrationTest.java)

### 10-9. 검증의 범위

위 테스트는 계좌 변경 기능의 정상·실패 처리, 데이터 중복 방지, 인증 상태 변경 및 일회용 토큰의 동작을 확인하기 위한 테스트입니다.

운영 환경에서 실제 금융기관과의 계좌 인증이나 지급 업무를 수행한 결과는 아닙니다.

또한 대규모 동시 요청에서의 처리량과 DB UNIQUE 제약 대기 시간을 측정한 성능 테스트는 수행하지 않았습니다.

</details>

---

<a name="section-11"></a>

<details>
<summary><h2>11. 구현의 한계 및 개선 방향</h2></summary>

### 11-1. 실제 계좌 인증 미구현

현재 이메일 재인증은 회원이 등록한 이메일에 접근할 수 있는지를 확인하는 절차입니다.

등록하려는 계좌가 실제로 존재하는지, 입력한 예금주와 일치하는지, 회원 본인이 소유한 계좌인지 확인하는 절차는 아닙니다.

| 검증 항목 | 구현 여부 |
| --- | --- |
| 로그인 회원 식별 | 구현 |
| 등록 이메일 재인증 | 구현 |
| 계좌 변경 전용 토큰 | 구현 |
| 은행 코드 및 계좌번호 형식 검증 | 구현 |
| 중복 계좌 확인 | 구현 |
| 실제 계좌 존재 여부 확인 | 미구현 |
| 실제 예금주 일치 여부 확인 | 미구현 |
| 계좌 소유자 확인 | 미구현 |

외부 계좌 인증 API를 사용하지 않았으므로 화면에서도 '계좌 인증 완료'가 아닌 '계좌 변경 완료'로 표시합니다.

후속 개인 프로젝트인 Financial Identity Sandbox에서는 이와 관련된 1원 계좌 인증 및 본인확인 절차를 모의 구현할 예정입니다.

### 11-2. 계좌 소유 확인 없는 중복 검증

HMAC은 동일한 은행 코드와 계좌번호가 이미 등록되어 있는지를 확인합니다.

등록한 회원이 실제 계좌의 소유자인지는 검증하지 않습니다.

실제 소유자가 아닌 다른 회원이 계좌를 먼저 등록하면 해당 계좌의 실제 소유자가 등록하지 못하는 문제가 발생할 수 있습니다.

따라서 계좌 중복 등록 방지와 계좌 소유 확인은 서로 다른 보안 요구사항으로 구분해야 합니다.

### 11-3. 기존 회원의 account_hash 초기화

기존 회원의 `account_hash`는 NULL로 남아 있을 수 있습니다.

PostgreSQL UNIQUE 제약은 NULL을 여러 개 허용하므로 HMAC 값이 없는 기존 계좌까지 중복 판정 대상으로 포함하지는 않습니다.

프로젝트에서는 운영 전 회원 데이터 초기화를 전제로 구현했습니다.

기존 회원 정보를 유지하는 운영 시스템에 적용하려면 다음과 같은 추가 작업이 필요합니다.

- 기존 AES 암호문의 복호화
- 은행 코드 및 계좌번호 기반 HMAC 재계산
- 기존 계좌 중복 여부 확인
- 중복 데이터 처리
- HMAC 컬럼 초기화

해당 데이터 이관 작업은 이번 구현 범위에 포함하지 않았습니다.

### 11-4. HMAC 키 교체

HMAC 키를 변경하면 기존과 동일한 계좌 정보도 다른 HMAC 결과를 생성합니다.

기존 데이터와 신규 입력값 사이의 비교가 불가능해질 수 있습니다.

이후 회원 탈퇴 기능에서 이메일과 휴대폰 HMAC도 동일한 키를 사용하기 때문에 키 교체는 재가입 제한 정책에도 영향을 줍니다.

기존 데이터와의 호환성을 유지하기 위한 별도의 키 교체 및 마이그레이션 절차는 구현하지 않았습니다.

### 11-5. Redis 토큰 소비와 DB 저장의 정합성

GETDEL 이후 PostgreSQL 저장에 실패하면 계좌 정보 변경은 롤백되지만 이미 소비된 Redis 토큰은 복구되지 않습니다.

이 경우 사용자는 이메일 인증을 다시 수행해야 합니다.

이는 Redis와 PostgreSQL을 하나의 원자적 트랜잭션으로 묶지 않은 현재 구조의 한계이자 일회용 토큰 사용을 우선한 정책입니다.

또한 사전 조회 단계와 DB UNIQUE 충돌 단계에서 모두 `DUPLICATE_ACCOUNT`를 반환하므로 프론트엔드는 에러 코드만으로 토큰의 소비 여부를 구분할 수 없습니다.

### 11-6. DB 잠금 대기 시간

회원 행 잠금 조회에는 기본 3초의 대기 제한이 적용됩니다.

하지만 회원 행 잠금과 서로 다른 회원 사이에서 발생하는 UNIQUE 제약 충돌은 별개의 DB 처리 과정입니다.

회원 행 잠금 조회 이후 `lock_timeout` 설정을 복구하므로 이후 UNIQUE 제약 대기까지 3초로 제한되는 것은 아닙니다.

전체 계좌 변경 요청의 응답 시간과 동시 계좌 등록 상황의 대기 시간을 별도로 측정하지 않았습니다.

### 11-7. DB 제약 이름 판별 방식

#413에서는 DB 예외 원인 메시지에 `uk_member_account_hash`가 포함되어 있는지를 확인하여 중복 계좌 오류로 변환했습니다.

실제 PostgreSQL 통합 테스트에서 해당 제약 이름이 전달되는 것을 확인했기 때문에 당시 구현에서는 기존 방식을 유지했습니다.

다만 DB 또는 JDBC 드라이버의 예외 메시지 형식이 변경되면 문자열 비교 방식에 영향을 줄 수 있습니다.

Hibernate의 `ConstraintViolationException`에서 제약 이름을 직접 가져오는 방식을 개선 방향으로 고려했습니다.

#### 이후 리뷰 작성 기능에서 적용한 방식

2026.11.24에는 리뷰 작성 기능(#582)을 구현하면서 동일한 유형의 DB UNIQUE 충돌을 처리해야 했습니다.

이번에는 예외 메시지 문자열을 검색하지 않고 `ConstraintViolationException.getConstraintName()`을 사용하는 방식을 적용했습니다.

리뷰 작성 서비스의 구현 코드:

```java
private boolean isDuplicateSellerOrder(
    DataIntegrityViolationException e
) {
    return e.getCause()
        instanceof ConstraintViolationException violation
        && Review.UK_SELLER_ORDER_ID.equals(
            violation.getConstraintName()
        );
}
```

해당 제약 이름에 해당하는 오류만 중복 리뷰 작성 오류로 변환하고, 예상하지 못한 다른 무결성 제약 오류는 그대로 전파합니다.

#582에서는 두 요청이 모두 중복 사전 확인을 통과하도록 구성한 PostgreSQL 통합 테스트도 작성했습니다.

이 테스트에서는 다음 내용을 검증하도록 구성했습니다.

- 두 요청 모두 사전 조회에서 중복 없음으로 확인
- DB UNIQUE 제약으로 리뷰 한 건만 저장
- 실패한 요청은 Hibernate의 ConstraintViolationException 발생
- getConstraintName()으로 정확한 제약 이름 확인
- 해당 제약 위반만 409 중복 작성 오류로 변환

#413에서 남겼던 문자열 비교 방식의 한계를 후속 기능에서 다른 방식으로 개선한 사례입니다.

다만 2026.11.24 기준 #582는 진행 중인 이슈이며, 이 개선 방식이 기존 계좌 변경 코드에 반영된 것은 아닙니다.

기존 계좌 변경에도 적용하려면 실제 예외 구조와 제약 이름 전달 방식에 대한 별도의 검증이 필요합니다.

관련 기록:

- [#582 리뷰 테이블 및 작성 API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/582)
- [커밋 8589843 — 리뷰 작성 규칙과 중복 방지](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/8589843245ccaea5755844dbc602a48ea57ea38b)

### 11-8. 이메일 재인증의 보안 범위

이메일 재인증을 추가했기 때문에 Access Token만 탈취한 경우에는 계좌 변경에 추가적인 검증이 필요합니다.

그러나 회원의 로그인 정보와 이메일 계정까지 동시에 탈취되는 상황에서는 이메일 재인증만으로 모든 계좌 변경 공격을 방지할 수 없습니다.

계좌 소유 확인이나 별도의 본인확인 수단이 추가로 필요할 수 있습니다.

### 11-9. 계좌 정보의 전송 구간 보호

계좌 변경 API는 성공 응답에 계좌번호 원문을 포함하지 않습니다.

내 정보 조회에서는 계좌번호의 뒤 4자리만 표시합니다.

다만 실제 지급 업무를 위해 payment가 member 내부 API로 계좌 정보를 조회하는 과정에서는 지급에 필요한 계좌 정보가 전달됩니다.

내부 API 인증과 별개로 해당 전송 구간의 보호 방식은 추가 운영 과제로 남아 있습니다.

### 11-10. 메일 실패 로그의 진단 범위

개인정보 노출을 방지하기 위해 메일 발송 실패 로그에 이메일 주소와 예외 객체를 남기지 않습니다.

따라서 해당 로그만으로 SMTP 실패의 상세 원인을 확인하는 데에는 제한이 있습니다.

이후 메일 비동기 발송 적용으로 발송 요청의 성공과 실제 메일 수신 여부도 구분해야 합니다.

비동기 발송 과정에서 발생하는 실패와 예약 정리 방식은 [[인증 메일 비동기 발송 설계 및 구현]]에 정리했습니다.

</details>

---

<a name="section-12"></a>

<details>
<summary><h2>12. 핵심 기술적 판단 및 구현 이력</h2></summary>

### 12-1. 핵심 기술적 판단

이번 구현에서 중요하게 고려한 기술적 판단은 다음 세 가지입니다.

#### AES와 HMAC의 목적 분리

계좌번호의 복원과 중복 검증은 서로 다른 요구사항입니다.

AES-256-GCM은 실제 지급 업무에서 계좌번호를 복원하는 데 사용하고 HMAC-SHA256은 복호화 없이 동일 계좌 여부를 판단하는 데 사용합니다.

DB UNIQUE 제약을 추가하여 사전 조회만으로 해결되지 않는 동시 계좌 등록도 차단했습니다.

#### 기존 JWT와 추가 재인증 분리

기존 JWT 인증 구조를 변경하지 않고 이메일 재인증과 10분짜리 일회용 토큰을 추가했습니다.

인증번호 발송 당시 회원 ID와 인증 버전을 연결하고 토큰 발급과 실제 계좌 변경 시점에 다시 확인합니다.

이를 통해 재인증 이후 비밀번호 변경이나 회원 탈퇴 등으로 인증 상태가 변경된 경우 이전 토큰을 사용할 수 없도록 했습니다.

#### GETDEL 시점 조정

토큰을 요청 시작과 동시에 소비하지 않고 회원 잠금, 인증 버전 확인 및 계좌 중복 검증을 먼저 수행하도록 구성했습니다.

단순 입력 오류나 중복 계좌 문제로 불필요하게 이메일 인증을 반복하는 상황을 줄였습니다.

반면 GETDEL 이후 DB 저장에 실패한 경우에는 토큰을 복구하지 않아 일회용 사용을 우선했습니다.

### 12-2. 작업 커밋

계좌 변경 기능은 HMAC 계산, 데이터 저장 구조, 공통 인증 정보 리팩터링, 계좌 변경 재인증, PATCH 처리 순서로 구현했습니다.

| 단계 | 커밋 | 작업 내용 |
| --- | --- | --- |
| 1 | 8a6656a | HMAC 키 설정 및 HMAC 계산 |
| 2 | 344f479 | Flyway V6 및 회원가입 계좌 중복 거절 |
| 리팩터링 | e8c31de | VerificationBinding 공통 record 추출 |
| 3 | f84da78 | 이메일 인증번호 및 계좌 변경 토큰 발급 |
| 4 | 17c466e | PATCH 계좌 변경, GETDEL, 회원 잠금 |
| 5 | 97c8278 | API·정책·Redis·환경변수 문서 반영 |
| 문서 | 58193e3 | CHANGELOG에 PR 번호 반영 |
| 브랜치 동기화 | fa9970f | develop 반영 및 CHANGELOG 충돌 해결 |
| 개인정보 보호 | 56feebb | 메일 발송 실패 로그 민감정보 제거 |
| 머지 | 3597dd5 | PR #489 develop squash merge |

관련 작업:

- [#413 계좌 변경](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/413)
- [PR #489](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489)
- [PR #489 커밋 이력](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/489/commits)

### 12-3. 관련 기술 문서 변경

PR #489에는 구현 코드뿐 아니라 변경된 API, 인증 정책 및 환경변수 문서도 포함했습니다.

| 문서 | 반영 내용 |
| --- | --- |
| docs/reference/external-apis.md | 계좌 변경 API 3개, 요청·응답, 실패 및 토큰 정책 |
| docs/services/member.md | 계좌 HMAC, 회원 잠금, 재인증 및 외부 계좌 인증 관련 정책 |
| docs/reference/redis-keys.md | auth:account-change:* 키, TTL, GETDEL |
| docs/reference/env-vars.md | MEMBER_HMAC_KEY 및 ACCOUNT_ENCRYPTION_KEY |
| docs/CHANGELOG.md | 2026.11.17 계좌 변경 구현 기록 |

</details>

---

<a name="section-13"></a>

<details>
<summary><h2>13. 후속 작업에 따른 변경 사항</h2></summary>

#413 이후 인증 메일 비동기 발송과 회원 탈퇴 기능을 구현하면서 계좌 변경에서 사용하던 이메일 인증 및 HMAC 관련 코드도 일부 변경되었습니다.

계좌 변경의 핵심 인증·저장 흐름은 유지했습니다.

아래는 2026.11.23까지의 후속 변경 사항입니다.

### 13-1. 인증 메일 비동기 발송

관련 작업:

- [#421 인증 메일 비동기 발송](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/421)
- [PR #501](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/501)

기존에는 인증번호 발송 요청 과정에서 실제 SMTP 발송을 수행했습니다.

#421 이후에는 인증번호 발송 요청과 SMTP 발송을 분리했습니다.

| 항목 | #413 당시 | #421 이후 |
| --- | --- | --- |
| SMTP 발송 | 요청 처리 과정에서 수행 | 전용 실행기에서 비동기 처리 |
| HTTP 성공 응답 | 발송 처리 이후 응답 | 인증번호 저장 및 작업 제출 이후 응답 |
| 발송 직전 인증번호 확인 | 기존 흐름 | 현재 유효한 인증번호인지 확인 |
| SMTP 실패 처리 | 기존 인증 정보 정리 | 해당 요청의 예약만 정리 |
| 실패 로그 수준 | error | warn |
| 이메일·예외 원문 제거 | 적용 | 유지 |

메일 작업 실행 시점에 해당 인증번호가 이미 사용되었거나 만료되었거나 다른 번호로 교체된 경우에는 SMTP 발송을 수행하지 않습니다.

SMTP 발송 실패 시에도 다른 요청이 생성한 인증번호나 발송 예약을 삭제하지 않도록 해당 요청을 기준으로 정리합니다.

변경 이후의 메일 발송 실패 로그는 다음과 같습니다.

```java
// EmailVerificationService.sendCodeMail()

log.warn(
    "인증 메일 발송 실패: purpose={}, cause={}",
    purpose,
    e.getClass().getSimpleName()
);
```

```java
// AccountReminderService

log.warn(
    "가입 계정 안내 메일 발송 실패: cause={}",
    e.getClass().getSimpleName()
);
```

메일 비동기 발송으로 처리 위치와 로그 수준은 변경되었지만 이메일 주소 및 예외 객체를 로그에 남기지 않는 정책은 유지했습니다.

자세한 구현 과정은 [[인증 메일 비동기 발송 설계 및 구현]]에 정리했습니다.

### 13-2. 회원 탈퇴 및 HMAC 재사용

관련 작업:

- [#407 회원 탈퇴](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/407)
- [PR #530](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/530)

회원 탈퇴 기능에서는 기존 `MemberHmac`을 확장하여 이메일 및 휴대폰 번호의 HMAC 계산을 추가했습니다.

| 기능 | HMAC 입력 |
| --- | --- |
| 계좌 중복 검증 | account:{bankCode}:{accountNo} |
| 탈퇴 회원 이메일 재가입 제한 | email:{email} |
| 탈퇴 회원 휴대폰 재가입 제한 | phone:{phone} |

회원 탈퇴 시 개인정보를 익명화하지만 동일한 이메일과 휴대폰 번호로 30일 이내 재가입하는 것은 제한해야 합니다.

이를 위해 이메일 및 휴대폰 번호 원문을 재가입 제한 기록에 저장하는 대신 HMAC 값을 사용합니다.

또한 회원 탈퇴 시 기존 `account_hash`는 null로 변경합니다.

탈퇴한 회원이 더 이상 해당 계좌의 중복 등록을 차단하지 않도록 하기 위한 처리입니다.

### 13-3. 회원 탈퇴 재인증에 기존 인증 구조 활용

카카오 회원의 탈퇴 재인증에도 계좌 변경에서 사용했던 이메일 인증과 인증 버전 관리 구조를 재사용했습니다.

추가된 메서드:

```java
sendWithdrawalCode(email, binding);

verifyWithdrawalCode(email, code);
```

계좌 변경과 탈퇴는 서로 다른 인증 목적이므로 인증번호와 일회용 토큰의 사용 목적은 분리합니다.

다만 인증 당시의 회원 ID와 인증 버전을 연결하는 `VerificationBinding` 및 이메일 인증의 공통 발송·검증 구조는 재사용합니다.

자세한 구현은 [[회원 탈퇴 및 개인정보 익명화 · 재가입 제한]]에 정리했습니다.

### 13-4. 유지되는 계좌 변경 설계

후속 작업 이후에도 다음과 같은 계좌 변경의 핵심 설계는 유지됩니다.

| 항목 | 유지되는 정책 |
| --- | --- |
| 계좌 암호화 | AES-256-GCM |
| 계좌 중복 판정 | HMAC-SHA256 |
| 최종 중복 검증 | PostgreSQL UNIQUE |
| 계좌 변경 재인증 | 등록 이메일 인증 |
| 변경 전용 토큰 | 10분, 일회용 |
| 토큰 소유권 확인 | 회원 ID |
| 인증 상태 확인 | tokenVersion |
| 동일 회원 동시성 제어 | 회원 행 잠금 |
| 토큰 소비 시점 | 사전 검증 이후 GETDEL |
| DB 저장 실패 | 소비된 토큰 복구하지 않음 |
| 동일 계좌 변경 요청 | DB 변경 없이 토큰 소비 |
| 계좌 변경 이벤트 | MemberUpdated 미발행 |

### 13-5. 관련 기술 문서

- [member 서비스 설계 및 정책](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/services/member.md)
- [Redis 키 및 TTL 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/redis-keys.md)
- [환경변수 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/env-vars.md)
- [API 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/external-apis.md)
- [ADR 0015 — 계좌 정보 제공 방식](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/decisions/0015-member-topics-two-account-api.md)

</details>
