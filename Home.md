# Engineering Wiki

프로젝트를 진행하며 남긴 설계, 구현, 기술 선택과 문제 해결 기록입니다.<br>
문서마다 맨 위에 문제 · 선택 · 결과 · 검증 · 관련 PR을 요약했습니다. 요약을 먼저 보고, 필요한 부분만 본문에서 확인할 수 있습니다.

포트폴리오 사이트: [rlaksl.github.io](https://rlaksl.github.io)

---

## 01. REPLANT

**MSA 기반 C2C 식물 거래 플랫폼** · 팀 프로젝트(5명 → 4명) · 2026.09 - 11

Spring Modulith 기반 모듈러 모놀리스를 6개 서비스로 나누는 MSA 전환 프로젝트입니다. 회원 도메인(인증 · 인가, 개인정보 보호, 외부 서비스 연동)을 담당했습니다.<br>
[GitHub Repository](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE)

### Architecture

- [[모노레포(Gradle 멀티 프로젝트) 구성 기록]]
- [[공통 Outbox 모듈 멘토링 코드 리뷰]]

### Authentication & Security

- [[Spring Security · JWT 인증인가 설계]]
- [[카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록]]

### Implementation

- [[계좌 변경 및 HMAC 기반 중복 검증]]
- [[인증 메일 비동기 발송 설계 및 구현]]
- [[회원 탈퇴 및 개인정보 익명화 · 재가입 제한]]

---

## 02. 티켓 예매 시스템

**동시성 제어 및 대기열** · 개인 프로젝트 · 2025.12 시작 · 2026.12 개선 및 재검증

한 좌석에 요청이 몰려도 한 명만 점유할 수 있는 예매 시스템입니다. 문서는 저장소에서 관리합니다.

- [저장소 README](https://github.com/rlaksl/concert-ticketing-be#readme)
- [동일 좌석 요청 19,000건 검증 기록](https://github.com/rlaksl/concert-ticketing-be/tree/main/docs/benchmarks/same-seat-19000)

---

## 03. Financial Verification Sandbox

**보안 중심 B2B 금융 인증 API 샌드박스** · 개인 프로젝트 · 2026.11 - 진행 중

REPLANT에서 다루지 못한 계좌 실존 · 소유 확인을 가상 데이터로 재현하는 모의 금융 인증 API입니다. 문서는 저장소에서 관리합니다.

- [진행 현황](https://github.com/rlaksl/financial-verification-sandbox/blob/main/docs/status.md)
- [위협 모델](https://github.com/rlaksl/financial-verification-sandbox/blob/main/docs/security/threat-model.md)
- [결정 대장](https://github.com/rlaksl/financial-verification-sandbox/blob/main/docs/decision-register.md)
- [CI/CD와 보안 검사](https://github.com/rlaksl/financial-verification-sandbox/blob/main/docs/process/ci-cd.md)
