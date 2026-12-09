
> **관련 PR:** [#346 공통 Outbox 모듈](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346)
>
> **코드 확인 기준:** develop [`6d39260`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/6d392602591a748e16aa91ba2541bb8aac0b8e58)
>
> 공통 Outbox 모듈 PR에서 멘토님께 받은 피드백과 이를 바탕으로 진행한 실험 및 코드 분석을 정리했습니다.
>
> Outbox 재전송 기준, 실패한 이벤트 복구 방법, 이벤트 소비 과정에서 외부 API를 호출할 때 고려해야 할 사항을 중심으로 확인했습니다.

## 요약

| | |
|---|---|
| 문제 | 공통 Outbox 모듈의 재전송 기준(10초·5초·5회·7일)과 실패 이벤트 복구 방식을 근거를 갖고 설명해야 했습니다. |
| 선택 | 커밋 직후 발행을 먼저 시도하고 실패 건은 재전송 스케줄러가 다시 보내며, 5회 실패 시 FAILED로 전환해 무한 재시도를 막았습니다. |
| 결과 | Kafka가 중단돼도 닉네임 변경 API는 200으로 완료됐고, 이벤트는 PENDING에 남았다가 재시작 후 PUBLISHED로 발행됐습니다. |
| 검증 | 로컬에서 MemberUpdated 정상 발행 2회(364ms·44ms)와 Kafka 중단 후 실패 2회 뒤 발행, 토픽 내 이벤트 1건을 확인했습니다. |
| 관련 PR | [#346](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346) |

## 목차

1. [Outbox 재전송 기준](#section-1)
2. [실패한 이벤트 복구](#section-2)
3. [소비자가 외부 API를 호출하는 경우](#section-3)
4. [공통 Outbox 모듈 코드 참고](#section-4)
5. [member에서 공통 Outbox 모듈 사용](#section-5)
6. [MemberUpdated 상세 확인](#section-6)

---

<a name="section-1"></a>

<details>
<summary><h2>1. Outbox 재전송 기준</h2></summary>

현재는 DB 커밋 직후 Kafka 발행을 먼저 시도합니다. 재전송 스케줄러는 이전 실행이 끝난 뒤 10초를 기다렸다가 생성 후 5초가 지난 `PENDING` 건을 다시 보냅니다. 5초는 첫 발행과 재전송이 겹칠 가능성을 줄이기 위해 둔 값입니다. 최초 발행을 포함해 5번 실패하면 `FAILED`로 전환하고 발행 완료 건은 7일 뒤 정리합니다.

멘토님은 실패가 반복되면 `FAILED`로 전환하는 방식이 무한 재시도를 막는 데 도움이 된다고 하셨습니다. **10초·5초·5회·7일을 각각 왜 선택했는지 설명할 수 있어야 한다**는 점도 강조하셨습니다. 먼저 이벤트가 얼마나 늦어져도 괜찮은지 정하고 예상 트래픽에서 처리량과 지연을 측정해 현재 기준을 판단해 보라는 의견이었습니다. 일시적인 네트워크 장애처럼 재시도가 도움이 되는 경우와 직렬화 오류처럼 원인을 먼저 고쳐야 하는 경우도 구분해 보라고 하셨습니다.

[재전송 기준 리뷰](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346#discussion_r4576932253)

우선 닉네임 변경으로 발생한 `MemberUpdated`를 사용해 정상 발행과 Kafka 중단 후 복구를 로컬에서 확인했습니다.

### Outbox 단건 실험 — 정상 발행과 Kafka 중단 후 복구

#### 실험 결과

| 상황 | 닉네임 변경 API | Outbox 결과 |
| --- | --- | --- |
| Kafka 정상 1회차<br>(앱 재시작 직후 첫 발행) | `200`, 약 345ms | 실패 0회, 행 생성부터 `PUBLISHED` 기록까지 약 364ms |
| Kafka 정상 2회차 | `200`, 약 28ms | 실패 0회, 행 생성부터 `PUBLISHED` 기록까지 약 44ms |
| Kafka 중단 후 재시작 | 중단 중에도 `200`, 약 40ms | `PENDING`으로 남았다가 실패 2회 후 `PUBLISHED`로 전환됨. 생성부터 약 1분 42초, `docker start`부터 약 6초. 토픽에서 해당 이벤트 ID 1건 확인 |

#### 테스트 계정과 관찰 준비

member DB에 접속해 테스트 계정이 있는지 확인했습니다. 조회 결과는 0건이었고 이메일 인증을 마친 뒤 가입해 `201`과 회원 ID `2`를 받았습니다.

```bash
docker exec -it justcommit-postgres psql -U member_app -d member_db
```

psql에서 테스트 회원의 최신 `MemberUpdated`를 1초마다 확인했습니다. 닉네임 변경 전에는 0건이었습니다.

```sql
SELECT id, status, attempt_count, last_error,
       created_at, published_at, published_at - created_at AS 발행_지연
FROM outbox_event
WHERE event_type = 'MemberUpdated' AND aggregate_id = '2'
ORDER BY created_at DESC LIMIT 1 \watch 1
```

테스트 계정으로 로그인해 Access 토큰을 변수에 저장하고 Kafka가 실행 중인지 확인했습니다. (이메일·비밀번호는 가림)

```bash
AT=$(curl -s -X POST http://localhost:8081/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d "{\"email\":\"$TEST_EMAIL\",\"password\":\"$TEST_PASSWORD\"}" |
  sed -E 's/.*"accessToken":"([^"]+)".*/\1/')

echo "${#AT}"
docker ps --filter name=justcommit-kafka --format '{{.Names}} {{.Status}}'
```

```text
467
justcommit-kafka Up 13 days (healthy)
```

첫 PATCH는 `404 RESOURCE_NOT_FOUND`였습니다. 아래 명령으로 브랜치, API 매핑, 8081 포트에서 실행 중인 프로세스를 확인했습니다.

```bash
git branch --show-current
git log --oneline -1
grep -rn 'me/nickname' services/member/src/main/java
lsof -i :8081 -sTCP:LISTEN
```

```text
rlaksl/member-411-password-change
c0a7b4b Merge remote-tracking branch 'origin/develop' into rlaksl/member-411-password-change
…/MemberController.java:75:  @PatchMapping("/me/nickname")
java  86712  …  TCP *:sunproxyadmin (LISTEN)
```

코드에는 API가 있었고 8081에서는 PID 86712인 Java 프로세스가 실행 중이었습니다.

IntelliJ에서 member 앱을 재시작(Stop → Run)한 뒤 같은 요청에서 `200`을 받았습니다(이후 앱 로그 PID 10227). 실행 중이던 앱이 이 API가 들어가기 전 코드로 떠 있었던 것으로 보입니다.

#### Kafka 정상 상태에서 발행

앱 재시작 직후 닉네임을 변경했습니다.

```bash
curl -s -w '\n응답 시간: %{time_total}초\n' \
  -X PATCH http://localhost:8081/api/v1/users/me/nickname \
  -H "Authorization: Bearer $AT" \
  -H 'Content-Type: application/json' \
  -d '{"nickname":"정상발행1"}'
```

```text
{"status":200,"message":"닉네임을 변경했습니다.","data":{"memberId":2,"nickname":"정상발행1"}}
응답 시간: 0.344842초
```

1회차는 앱을 재시작한 뒤 첫 발행이라 Kafka 연결 준비 시간이 포함됐을 수 있어 28초 뒤 한 번 더 변경했습니다.

```bash
curl -s -w '\n응답 시간: %{time_total}초\n' \
  -X PATCH http://localhost:8081/api/v1/users/me/nickname \
  -H "Authorization: Bearer $AT" \
  -H 'Content-Type: application/json' \
  -d '{"nickname":"정상발행2"}'
```

```text
{"status":200,"message":"닉네임을 변경했습니다.","data":{"memberId":2,"nickname":"정상발행2"}}
응답 시간: 0.028193초
```

| 닉네임 | 생성 시각(UTC) | `PUBLISHED` 기록 시각(UTC) | 차이 |
| --- | --- | --- | --- |
| 정상발행1 (재시작 직후) | `13:28:08.540117` | `13:28:08.904494` | 364.377ms |
| 정상발행2 | `13:28:36.253800` | `13:28:36.297534` | 43.734ms |

#### Kafka 중단 후 재시작

Kafka를 멈춘 뒤 닉네임을 변경했습니다.

```bash
date -u '+%H:%M:%S'
docker stop justcommit-kafka

date -u '+%H:%M:%S'
curl -s -w '\n응답 시간: %{time_total}초\n' \
  -X PATCH http://localhost:8081/api/v1/users/me/nickname \
  -H "Authorization: Bearer $AT" \
  -H 'Content-Type: application/json' \
  -d '{"nickname":"장애발행1"}'
```

```text
13:29:04
justcommit-kafka
13:29:20
{"status":200,"message":"닉네임을 변경했습니다.","data":{"memberId":2,"nickname":"장애발행1"}}
응답 시간: 0.040344초
```

실패 횟수가 2가 된 것을 확인한 뒤 Kafka를 다시 켜고 토픽 조회 명령이 성공할 때까지 기다렸습니다.

```bash
date -u '+%H:%M:%S'
docker start justcommit-kafka
until docker exec justcommit-kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 --list >/dev/null 2>&1; do
  sleep 1
done
date -u '+%H:%M:%S'
```

```text
13:30:56
justcommit-kafka
13:31:03
```

같은 Outbox 행을 계속 조회한 결과입니다.

| 시각(UTC) | 상태 | 실패 횟수 | 마지막 오류 |
| --- | --- | --- | --- |
| `13:29:30` 조회 | `PENDING` | 0 | |
| `13:30:34` 조회 | `PENDING` | 2 | `KafkaException: Send failed` |
| `13:31:02.355036`<br>발행 완료 기록 | `PUBLISHED` | 2 | `KafkaException: Send failed` |

같은 시간대의 member 앱 로그입니다(로그 시각은 KST).

```text
2026-11-15T22:30:20.365+09:00  WARN … OutboxRelay     : Outbox 커밋 직후 발행 실패, 재전송 대기: eventId=e2bd2962-20e4-4db0-af57-21cabeeb7e09, topic=member.events.v1, error=KafkaException: Send failed
2026-11-15T22:30:32.881+09:00  WARN … OutboxScheduler : Outbox 재전송 실패: eventId=e2bd2962-20e4-4db0-af57-21cabeeb7e09, topic=member.events.v1, attempts=1, error=KafkaException: Send failed
```

조회 결과와 로그를 시간순으로 합친 흐름입니다.

| 시각(UTC) | 일 | 근거 |
| --- | --- | --- |
| `13:29:04` | Kafka 중지 | 터미널 |
| `13:29:20.34` | 닉네임 변경, Outbox 행 생성 (`PENDING`) | psql |
| `13:30:20.37` | 커밋 직후 발행 실패 (생성 후 60.02초) | 앱 로그 |
| `13:30:32.88` | 재전송 스케줄러 발행 실패 | 앱 로그 |
| `13:30:56` | Kafka 시작 | 터미널 |
| `13:31:02.36` | `PUBLISHED` 기록 (재전송 스케줄러) | psql |
| `13:31:03` | 토픽 조회 명령 성공 | 터미널 |

마지막으로 Kafka 토픽에서 해당 이벤트 ID를 확인했습니다.

```bash
docker exec justcommit-kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic member.events.v1 --from-beginning --timeout-ms 10000 |
  grep -c 'e2bd2962-20e4-4db0-af57-21cabeeb7e09'
```

```text
org.apache.kafka.common.errors.TimeoutException
Processed a total of 4 messages
1
```

콘솔 소비자가 읽은 메시지 4건 중 해당 이벤트 ID와 일치한 건은 1건이었습니다. `TimeoutException`은 `--timeout-ms 10000` 동안 새 메시지가 없어 콘솔 소비자가 종료되면서 남긴 메시지로 조회는 정상적으로 끝났습니다.

#### 측정값 해석

첫 닉네임 변경 요청은 `404`였고 IntelliJ에서 member 앱을 재시작한 뒤 같은 요청으로 `200`을 받았습니다. 재시작 직후 첫 발행은 Outbox 행 생성부터 `PUBLISHED` 기록까지 **364ms**, 28초 뒤 두 번째 발행은 **44ms**였습니다. 첫 발행에는 Kafka 연결 준비 시간이 포함됐을 수 있습니다.

Kafka를 끈 상태에서도 닉네임 변경은 `200`으로 완료됐습니다. Outbox 행은 `PENDING`으로 남았고 행 생성 약 **60초 뒤**에 커밋 직후 발행 실패 로그가 찍혔습니다. 이어 재전송 스케줄러의 실패 로그도 확인했습니다. 코드의 `SEND_TIMEOUT` 5초는 `send()`가 반환한 뒤부터 적용되므로 전체 발행 시도는 더 길어질 수 있습니다. 이번 지연은 `max.block.ms`의 영향으로 보이지만 예외의 상세 원인까지는 확인하지 못했습니다.

Kafka를 다시 켜기 직전부터 약 **6초 뒤**에 해당 건이 `PUBLISHED`로 기록됐고 토픽에서 이벤트 ID가 한 번 확인됐습니다. Outbox 행 생성부터의 전체 시간은 **약 1분 42초**로 Kafka가 꺼져 있던 시간도 포함합니다. 토픽 조회 명령은 발행 기록 이후에 성공했으므로 브로커가 실제로 요청을 받기 시작한 시각은 따로 측정하지 못했습니다.

</details>

---

<a name="section-2"></a>

<details>
<summary><h2>2. 실패한 이벤트 복구</h2></summary>

| 구분 | 실패한 단계 | 복구할 때 확인할 것 |
| --- | --- | --- |
| Outbox `FAILED` | Kafka 발행 | 누가 실패를 알아채는지, 원인을 해결한 뒤 어떤 Outbox 행을 다시 발행할지 정합니다. |
| DLT | Kafka 메시지 소비 | 실패 원인을 해결한 뒤 필요한 메시지만 원본 토픽으로 다시 보냅니다. 같은 메시지가 다시 들어와도 안전한지 확인하고 재처리 이력을 남깁니다. |

어느 쪽이든 오래된 이벤트를 다시 보내면 새 이벤트보다 늦게 도착할 수 있습니다. 복구 전에 **순서가 바뀌거나 같은 이벤트가 두 번 들어와도 결과가 맞는지** 확인해야 합니다. 멘토님은 DLT 재발행 방법의 예로 재처리 API를 말씀하셨습니다. 실제로 어떤 방식으로 다시 보내고 이력을 어디에 남길지는 팀에서 정할 내용입니다.

[DLT 리뷰](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346#issuecomment-6888763507)

</details>

---

<a name="section-3"></a>

<details>
<summary><h2>3. 소비자가 외부 API를 호출하는 경우</h2></summary>

DB의 `UNIQUE` 제약이나 `upsert`로 중복 반영을 막아도 외부 호출은 장애 시점에 따라 빠지거나 반복될 수 있습니다. 외부 API를 호출하는 이벤트 처리 코드가 있다면 아래 두 지점을 확인해 보면 좋겠습니다.

- **DB에 반영한 뒤 외부 API를 호출하기 전에 종료되면**, 미완료 작업은 어디에 남고 누가 다시 실행하나요?
- **외부 API가 성공한 뒤 완료를 기록하기 전에 종료되면**, 재시도할 때 같은 멱등 키를 보내나요? 상대 서비스도 그 키로 중복 실행을 막나요?

예를 들어 상품 사진 검수는 `ProductReviewListener.onReviewRequested()`에서 시작해 `ImageReviewService.process()`에서 **대상 조회 → 외부 검수 API 호출 → 결과 저장** 순으로 처리합니다. 외부 API가 응답한 뒤 결과를 저장하기 전에 앱이 종료되면 같은 메시지가 다시 전달됐을 때 검수 API를 한 번 더 호출할 수 있습니다. 이 사례는 코드 흐름에서 확인했고 장애를 직접 재현하지는 않았습니다.

[소비자 중복 처리 리뷰](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/346#issuecomment-6889701333)

</details>

---

<a name="section-4"></a>

<details>
<summary><h2>4. 공통 Outbox 모듈 코드 참고</h2></summary>

> **기준:** develop `6d39260`

| 동작 | 코드 (링크를 누르면 해당 코드 위치로 이동) |
| --- | --- |
| 업무 트랜잭션 안에서 Outbox 행 저장, 커밋 후 발행 예약 | [OutboxPublisher.publish()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxPublisher.java#L31-L50) |
| 실패 5회 · 대기 5초 · 동시 발행 10건 기준 | [OutboxRelay 상수](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxRelay.java#L24-L32) |
| 커밋 직후 발행 (동시 10건 제한, 넘치면 스케줄러에 맡김) | [OutboxRelay.publishAfterCommit()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxRelay.java#L54-L73) |
| 발행 결과 기록 (실패 횟수 증가 또는 `PUBLISHED`) | [OutboxRelay.sendAndRecord()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxRelay.java#L75-L87) |
| `send()`가 반환한 뒤 Kafka 응답을 최대 5초 기다림(`SEND_TIMEOUT`). `send()` 호출 자체의 대기 시간은 별도임 | [OutboxRelay.send()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxRelay.java#L98-L111) |
| 유예 5초 · 한 번에 100건 · 보관 7일 기준 | [OutboxScheduler 상수](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxScheduler.java#L23-L26) |
| 이전 실행이 끝난 뒤 10초 후 다시 실행함. 한 번에 재전송 후보 ID를 최대 100건 조회함 | [OutboxScheduler.retry()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxScheduler.java#L42-L55) |
| 한 건씩 잠그고 재전송 | [OutboxScheduler.retryOne()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxScheduler.java#L67-L89) |
| 발행 끝난 지 7일 지난 행 삭제 | [OutboxScheduler.cleanUp()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxScheduler.java#L57-L65) |
| 재전송 대상 조회 (생성 후 5초 지난 `PENDING`) | [OutboxEventRepository.findRetryIds()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxEventRepository.java#L17-L21) |
| 여러 인스턴스의 재전송 스케줄러끼리 같은 행을 동시에 처리하지 않도록 잠금 (`FOR UPDATE SKIP LOCKED`) | [OutboxEventRepository.findPendingForUpdateSkipLocked()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxEventRepository.java#L23-L26) |
| 실패 횟수 +1, 5번째면 `FAILED` | [OutboxEventRepository.recordFailure()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxEventRepository.java#L36-L45) |

</details>

---

<a name="section-5"></a>

<details>
<summary><h2>5. member에서 공통 Outbox 모듈 사용</h2></summary>

member는 회원 · 배송지 정보를 만들거나 바꾸는 `@Transactional` 서비스 메서드에서 `outboxPublisher.publish()`를 호출합니다. 업무 데이터와 이벤트를 같은 트랜잭션에 저장하고 커밋 이후 Kafka 발행과 재전송은 공통 Outbox 모듈이 처리합니다.

- [모듈 의존성](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/member/build.gradle#L21)
- [Outbox 테이블 Flyway V2](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/member/src/main/resources/db/migration/V2__create_outbox_event.sql)

### member 발행 이벤트

> **최초 작성 기준:** develop `6d39260`
>
> **현행 코드 반영:** 2026.11.24 / develop [`adbe097`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/adbe097f19a73d5e54dad1555ef7e8e597bfb23f)
>
> 이후 구현된 회원 탈퇴 이벤트 발행(#408)과 payment의 회원 이벤트 구독을 추가 반영했습니다.

| 이벤트 | 토픽 | 발행 위치 | 받는 서비스 |
| --- | --- | --- | --- |
| `MemberCreated` | `member.events.v1` | [SignupService.signup()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/member/application/SignupService.java#L95)<br>[SocialSignupService.signup()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/member/application/SocialSignupService.java#L105) | product<br>market<br>payment |
| `MemberUpdated` | `member.events.v1` | [NicknameChangeService.changeNickname()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/member/application/NicknameChangeService.java#L59)<br>[SellerRegisterService.register()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/seller/application/SellerRegisterService.java#L70) | product<br>market<br>payment |
| `MemberAddressChanged` | `member.address.events.v1` | [SellerRegisterService.register()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/seller/application/SellerRegisterService.java#L72)<br>[AddressService.publishSellerAddressesIfSeller()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/address/application/AddressService.java#L128-L130)<br>(판매자 등록 및 판매자 배송지 변경 시) | market |
| `MemberWithdrawn` | `member.events.v1` | [WithdrawalService.removePersonalData()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/withdrawal/application/WithdrawalService.java#L193-L204)<br>(직접 탈퇴 · 카카오 연결 해제 웹훅 자동 탈퇴) | product<br>market<br>payment |

Kafka 키는 `memberId`입니다. 같은 토픽에서 같은 회원의 이벤트는 같은 파티션에 들어가고 Kafka에 기록된 순서대로 읽힙니다. Outbox 재전송으로 오래된 이벤트가 뒤늦게 기록될 수 있어서 아래 `MemberUpdated` 예시에서는 소비자가 이벤트 시각을 비교합니다.

닉네임 변경, 판매자 등록, 배송지 추가·기본 변경은 같은 회원 행을 잠급니다. 같은 회원의 요청이 겹치면 먼저 잠금을 잡은 트랜잭션이 끝난 뒤 다음 요청을 처리합니다. 판매자 등록 시 `MemberUpdated`와 `MemberAddressChanged`를 같은 트랜잭션에 저장하고 각 이벤트는 별도 토픽으로 발행됩니다.

회원 탈퇴 시에는 탈퇴 기록 저장, 배송지 삭제, 판매자 소개글 삭제, 회원 개인정보 익명화와 `MemberWithdrawn` 이벤트 저장을 같은 트랜잭션에서 처리합니다. 탈퇴 처리가 롤백되면 Outbox 이벤트도 함께 롤백됩니다.

직접 탈퇴와 카카오 연결 해제 웹훅을 통한 자동 탈퇴는 `WithdrawalService.removePersonalData()`를 공통으로 사용하므로 동일한 탈퇴 이벤트가 발행됩니다.

#### MemberWithdrawn 소비 코드

| 서비스 | 코드 |
| --- | --- |
| product | [MemberEventListener — MemberWithdrawn](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/product/src/main/java/com/justcommit/backend/product/messaging/MemberEventListener.java#L40-L45) |
| market | [MemberEventListener — MemberWithdrawn](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/market/src/main/java/com/justcommit/backend/market/member/infrastructure/messaging/MemberEventListener.java#L30-L33) |
| payment | [MemberEventListener — MemberWithdrawn](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/payment/src/main/java/com/justcommit/backend/payment/infrastructure/messaging/MemberEventListener.java#L35-L38) |

> `docs/reference/kafka-topics.md`에는 settlement도 회원 이벤트 구독 대상으로 명시되어 있으나, 기준 커밋에서 실제 회원 이벤트 소비 코드는 확인되지 않아 위 표에는 구현이 확인된 서비스만 기재했습니다.

#### 관련 문서 및 코드

- [공통 이벤트 규칙 · 소비와 멱등](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/conventions/events.md)
- [Kafka 토픽 및 이벤트 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/docs/reference/kafka-topics.md)
- [MemberWithdrawn 이벤트 정의](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/adbe097f19a73d5e54dad1555ef7e8e597bfb23f/services/member/src/main/java/com/justcommit/backend/member/event/MemberWithdrawn.java)
- [#408 회원 탈퇴 이벤트 발행](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/408)

</details>

---

<a name="section-6"></a>

<details>
<summary><h2>6. MemberUpdated 상세 확인</h2></summary>

### member 답변 요약

1. **발행 지연** — 이벤트가 늦으면 product·market의 회원 복제본에 이전 닉네임이나 판매자 여부가 남을 수 있습니다. 허용 지연은 두 서비스에서 이 정보를 어디에 쓰는지 확인한 뒤 정하고 싶습니다.

2. **순서·중복** — product의 `upsertProfile()`과 market의 `upsertMember()`는 저장된 시각보다 최신인 이벤트만 반영합니다. 늦게 온 옛 이벤트와 같은 시각의 중복 이벤트는 건너뛰고 탈퇴한 회원은 다시 활성 상태로 돌아가지 않습니다. 재발행할 때는 원본 `occurredAt`을 유지해야 합니다.

3. **외부 API 호출** — 두 서비스 모두 `MemberUpdated`를 받으면 회원 복제본 DB만 갱신합니다. 이 경로에서는 외부 API를 호출하지 않습니다.

### 6-1. 발행이 늦어지면

닉네임 변경이나 판매자 등록 이벤트가 늦게 전달되면 product·market의 회원 복제본에 이전 닉네임이나 판매자 여부가 잠시 남을 수 있습니다.

로컬에서 닉네임을 두 번 바꿔 본 결과 Outbox 행 생성부터 `PUBLISHED` 기록까지 각각 약 364ms(앱 재시작 직후 첫 발행), 44ms가 걸렸습니다. Kafka가 중단됐을 때는 이벤트가 `PENDING`에 남았다가 재시작 후 발행됐습니다. 이 실험은 Kafka 발행까지 확인했습니다. 복제본 갱신이 늦을 때 어떤 화면이나 기능에 영향이 있는지, 어느 정도 지연까지 괜찮은지는 **product·market 담당자 의견**을 받고 싶습니다.

### 6-2. 오래된 이벤트가 늦게 오거나 같은 이벤트가 다시 들어오면

member에는 Kafka 리스너가 없어 `MemberUpdated`를 받는 product · market의 코드를 확인했습니다. 두 서비스 모두 들어온 이벤트 시각이 저장된 `last_event_at`보다 최신일 때만 기존 프로필을 갱신합니다 (`last_event_at < EXCLUDED.last_event_at`)

| 상황 | [product upsertProfile()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/product/src/main/java/com/justcommit/backend/product/member/infrastructure/MemberReplicaRepository.java#L28) | [market upsertMember()](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/market/src/main/java/com/justcommit/backend/market/member/infrastructure/MemberReplicaRepository.java#L27) |
| --- | --- | --- |
| 오래된 이벤트가 뒤늦게 옴 | 저장된 시각보다 오래되면 갱신을 건너뜀 | 같은 조건으로 건너뜀 |
| 같은 이벤트가 다시 옴 | 같은 `occurredAt`이 DB에서 같은 시각으로 비교되면 갱신을 건너뜀 | 같은 조건으로 건너뜀 |
| 탈퇴한 회원 | `withdrawn = false` 조건으로 프로필 갱신을 건너뜀 | 더 최신인 프로필은 갱신할 수 있으며 기존 `withdrawn` 값은 유지함 |

Outbox `FAILED`를 다시 보낼 때는 기존 행의 payload와 원본 `occurredAt`이 유지되는지 확인해야 합니다. 원본 시각을 재발행 시각으로 바꾸면 오래된 프로필이 최신 정보로 반영될 수 있습니다.

### 6-3. 이벤트 처리 중 외부 API 호출

`MemberUpdated`를 처리하는 두 리스너는 회원 복제본 DB를 갱신합니다. 이 경로에는 외부 API 호출이 없습니다.

- [product 소비 코드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/product/src/main/java/com/justcommit/backend/product/messaging/MemberEventListener.java#L29-L39)
- [market 소비 코드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/6d392602591a748e16aa91ba2541bb8aac0b8e58/services/market/src/main/java/com/justcommit/backend/market/member/infrastructure/messaging/MemberEventListener.java#L22-L29)

코드는 `develop`의 `6d39260` 기준으로 확인했습니다. 순서가 바뀌거나 같은 이벤트가 다시 오는 경우는 소비 코드의 갱신 조건을 기준으로 정리했습니다.

</details>
