
# Seat Hold & Concurrency Control
## 좌석 임시 점유 및 중복 배정 방지

## 1. Problem (구현 배경 및 문제점)

항공권 예약 과정에서 여러 고객이 동일한 항공편의
좌석을 동시에 조회하고 선택할 수 있습니다.

좌석 조회 시점과 실제 저장 시점 사이에 다른 고객이
동일한 좌석을 선택할 경우, 중복 배정이 발생할 가능성이 있습니다.

또한 고객이 좌석을 선택한 이후 예약을 완료하지 않고
이탈할 경우, 임시 점유된 좌석을 해제할 필요가 있습니다.

따라서 좌석의 임시 점유 관리와 최종 저장 단계의
데이터 무결성 보장을 함께 고려하였습니다.

## 2. Implementation (구현 방식)

### Redis 기반 좌석 임시 점유

- Redis를 활용한 예약별 좌석 HOLD 관리
- 예약 유효시간을 기준으로 Redis TTL 설정
- 다른 예약에서 임시 점유 중인 좌석의 선택 제한
- 좌석 변경 및 선택 해제 시 기존 HOLD 해제
- Lua Script를 활용한 HOLD 소유자 검증 및 해제
- 예약 유효시간 연장 시 좌석 HOLD TTL 연동

### DB 기반 최종 중복 배정 방지

- 좌석 저장 전 Redis HOLD 소유권 및 유효시간 검증
- 항공편 스케줄 ID와 좌석 번호를 조합한 고유 키 생성
- `special_service.seat_lock_key` 컬럼에 UNIQUE 제약조건 적용
- 동일 항공편의 동일 좌석에 대한 중복 저장 제한
- 좌석 저장 과정에서 충돌 발생 시 트랜잭션 롤백
- HTTP 409 Conflict 응답을 통한 좌석 재선택 안내

## 3. Redis HOLD Structure (임시 점유 구조)

Redis 좌석 HOLD 키는 예약번호, 항공편 스케줄 ID,
좌석 번호를 조합하여 구성합니다.

```text
seat:{reservationNumber}:{flightScheduleId}:{seatNumber}
```

### Example

| 구분 | 값 |
| --- | --- |
| 예약번호 | A |
| 항공편 스케줄 ID | 100 |
| 좌석 번호 | 12A |
| Redis Key | `seat:A:100:12A` |

좌석 선택 화면을 조회할 때 다른 예약에서 HOLD 중인
좌석을 확인하여 선택 가능한 좌석 목록에 반영합니다.

Redis TTL을 통해 임시 점유 시간을 관리하고,
예약 유효시간이 만료되면 HOLD가 자동으로 해제되도록
구성하였습니다.

## 4. Example (처리 시나리오)

### Example 1 — 다른 고객이 이미 선택한 좌석 조회

고객 A가 먼저 12A 좌석을 선택한 이후,
고객 B가 동일 항공편의 좌석 화면을 조회하는 상황입니다.

```mermaid
sequenceDiagram
    participant A as 고객 A
    participant S as 서버
    participant R as Redis
    participant B as 고객 B

    A->>S: 12A 좌석 선택
    S->>R: 좌석 HOLD 저장
    R-->>S: 저장 성공
    S-->>A: 좌석 선택 완료
    B->>S: 좌석 목록 조회
    S->>R: 다른 예약의 HOLD 조회
    R-->>S: 12A HOLD 정보
    S-->>B: 12A 선택 불가
```

고객 B의 좌석 화면에서는 이미 임시 점유된
12A 좌석을 선택할 수 없도록 표시합니다.

### Example 2 — 동일 좌석 동시 선택

고객 A와 고객 B가 모두 좌석 HOLD가 생성되기 전에
동일 항공편의 좌석 화면을 조회한 상황을 가정합니다.

두 고객의 화면에는 12A 좌석이 모두 선택 가능한 상태로
표시될 수 있습니다.

| 구분 | 고객 A | 고객 B |
| --- | --- | --- |
| 예약번호 | A | B |
| 항공편 스케줄 ID | 100 | 100 |
| 선택 좌석 | 12A | 12A |
| Redis Key | `seat:A:100:12A` | `seat:B:100:12A` |
| DB 고유 키 | `100:12A` | `100:12A` |

현재 Redis HOLD 키에는 예약번호가 포함되어 있으므로,
서로 다른 예약에서 동일한 좌석에 대한 HOLD가
동시에 생성될 수 있습니다.

따라서 Redis HOLD만으로는 서로 다른 예약 간의
동일 좌석 중복 저장을 완전히 방지할 수 없습니다.

이를 보완하기 위해 최종 좌석 저장 단계에서
DB UNIQUE 제약조건을 활용합니다.

## 5. Database Constraint (DB 제약조건)

좌석 서비스에 대해서는 항공편 스케줄 ID와 좌석 번호를
조합하여 `seat_lock_key`를 생성합니다.

```text
{flightScheduleId}:{seatNumber}
```

### Example

```text
100:12A
```

`SpecialService` 엔티티의 UNIQUE 제약조건을 통해
동일한 고유 키의 중복 저장을 제한합니다.

```java
@UniqueConstraint(
    name = "uq_seat_lock_key",
    columnNames = "seat_lock_key"
)
```

| 항공편 스케줄 ID | 좌석 번호 | 고유 키 | 저장 결과 |
| --- | --- | --- | --- |
| 100 | 12A | `100:12A` | 성공 |
| 100 | 12A | `100:12A` | 중복 저장 제한 |
| 100 | 12B | `100:12B` | 성공 |
| 200 | 12A | `200:12A` | 성공 |

동일한 좌석 번호라도 항공편 스케줄이 다르면
서로 다른 좌석으로 관리할 수 있습니다.

## 6. Concurrency Handling (동시 요청 처리)

고객 A와 고객 B가 동일한 좌석을 선택한 후,
다음 단계로 이동하기 위해 좌석 저장을 요청하는
상황을 가정합니다.

고객 A의 좌석 저장 트랜잭션이 먼저 성공한 경우,
고객 B는 동일한 고유 키를 저장할 수 없습니다.

```mermaid
sequenceDiagram
    participant A as 고객 A
    participant B as 고객 B
    participant S as 서버
    participant DB as MySQL

    A->>S: 12A 좌석 저장 요청
    B->>S: 12A 좌석 저장 요청
    S->>DB: A의 좌석 정보 저장
    DB-->>S: 저장 및 커밋 성공
    S-->>A: 좌석 저장 완료
    S->>DB: B의 좌석 정보 저장
    DB-->>S: UNIQUE 제약조건 위반
    Note over S,DB: B의 좌석 저장 트랜잭션 롤백
    S-->>B: HTTP 409 SEAT_CONFLICT
    Note over B: 좌석 재선택 안내
```

먼저 좌석을 클릭한 고객이 반드시 최종 좌석을
확보하는 것은 아닙니다.

현재 구조에서는 DB 저장 트랜잭션이 먼저 성공한
예약이 해당 좌석을 확보합니다.

## 7. Exception Handling (예외 처리)

좌석 저장 과정에서 `saveAndFlush()`를 호출하여
DB 제약조건 위반 여부를 확인합니다.

중복 저장으로 인한 데이터 무결성 예외가 발생하면
좌석 충돌 예외로 변환하고 트랜잭션을 롤백합니다.

```mermaid
flowchart TD
    A["좌석 저장 요청"] --> B["예약 상태 및 HOLD 소유권 검증"]
    B --> C["SpecialService 좌석 정보 저장"]
    C --> D["saveAndFlush 실행"]
    D --> E{"DB 제약조건 위반 여부"}
    E -->|위반 없음| F["트랜잭션 커밋"]
    F --> G["좌석 저장 완료"]
    E -->|위반 발생| H["DataIntegrityViolationException"]
    H --> I["SeatConflictException"]
    I --> J["트랜잭션 롤백"]
    J --> K["HTTP 409 SEAT_CONFLICT"]
    K --> L["좌석 재선택 안내"]
```

여러 승객의 좌석을 하나의 트랜잭션에서 저장하는 경우,
일부 좌석에서 충돌이 발생하면 해당 요청의 전체 좌석
저장 작업을 롤백하도록 구성하였습니다.

`saveAndFlush()`는 SQL을 DB에 반영하여 제약조건을
검증하는 과정이며, 트랜잭션 커밋과는 구분됩니다.

## 8. Concurrency Control Strategy
### 동시성 제어 전략

| 발생 상황 | 처리 방식 | 담당 기술 |
| --- | --- | --- |
| 다른 고객이 이미 HOLD한 좌석 조회 | 선택 불가 표시 | Redis HOLD 조회 |
| 동일 좌석 동시 선택 | 예약별 HOLD 생성 가능 | Redis |
| 동일 좌석 중복 저장 요청 | 중복 저장 제한 | DB UNIQUE |
| 일부 좌석 저장 실패 | 전체 좌석 저장 롤백 | Spring Transaction |
| 좌석 HOLD 소유권 불일치 | 저장 제한 | Redis 소유권 검증 |
| 예약 유효시간 만료 | 임시 점유 해제 | Redis TTL |
| 예약 유효시간 연장 | HOLD 만료시간 연동 | Redis TTL, Lua Script |

## 9. Responsibility Separation (역할 분리)

| 구분 | Redis | MySQL |
| --- | --- | --- |
| 좌석 임시 점유 | 담당 | - |
| 다른 고객의 HOLD 조회 | 담당 | - |
| 임시 점유 유효시간 관리 | 담당 | - |
| HOLD 소유권 관리 | 담당 | - |
| 좌석 정보 영구 저장 | - | 담당 |
| 최종 중복 저장 방지 | - | 담당 |
| 좌석 저장 트랜잭션 롤백 | - | 담당 |

Redis는 예약 과정에서 좌석의 임시 점유 상태를
관리하고 다른 고객의 좌석 선택을 제한하는 역할을 합니다.

MySQL은 최종 좌석 저장 단계에서 UNIQUE 제약조건을
통해 데이터 무결성을 보장하는 역할을 합니다.

두 기술의 역할을 분리하여 Redis의 임시 점유 정보에만
의존하지 않는 좌석 저장 구조를 구성하였습니다.

## 10. Result (구현 결과)

- Redis 기반 좌석 임시 점유 및 유효시간 관리
- 다른 예약에서 HOLD 중인 좌석의 선택 제한
- 좌석 HOLD 소유권 검증
- DB UNIQUE 제약조건을 통한 동일 좌석 중복 저장 방지
- 좌석 충돌 발생 시 전체 저장 트랜잭션 롤백
- HTTP 409 응답을 통한 좌석 재선택 안내
- 예약 유효시간과 좌석 HOLD TTL 연동

Redis를 활용한 임시 점유 관리와 DB 기반의 최종
데이터 무결성 검증을 함께 적용하였습니다.

## 11. Verification (검증)

좌석 저장 관련 테스트 코드에서는 다음 상황을
검증하도록 구성하였습니다.

- 좌석 HOLD 소유권 검증
- 좌석 HOLD 유효시간 검증
- 데이터 무결성 예외 발생 시 좌석 충돌 예외 변환
- 프론트엔드 좌석 저장 요청 및 충돌 응답 처리

Mockito 기반 예외 처리 테스트와 실제 MySQL의
UNIQUE 제약조건을 사용하는 동시성 통합 테스트는
검증 범위가 다릅니다.

실제 MySQL 및 Redis 환경에서의 동시 요청 검증은
추가 검증 과제로 관리하고 있습니다.

## 12. Current Limitations & Future Improvements
### 현재 한계 및 향후 개선 사항

### Redis HOLD의 원자적 선점 개선

현재 Redis 키는 예약번호를 포함하므로,
서로 다른 예약에서 동일 좌석의 HOLD가 동시에
생성될 수 있습니다.

향후 항공편 스케줄 ID와 좌석 번호를 기준으로
Redis 키를 구성하고, SET NX 또는 Lua Script를
활용한 원자적 선점 방식을 검토할 수 있습니다.

### 좌석 저장 실패 시 HOLD 정리

DB 좌석 저장에 실패한 경우 DB 트랜잭션은 롤백되지만,
Redis HOLD는 DB 트랜잭션과 독립적으로 관리됩니다.

현재 남아 있는 HOLD는 TTL 만료, 좌석 변경,
선택 해제 또는 예약 초기화 등을 통해 정리됩니다.

향후 좌석 충돌 발생 시 해당 요청의 HOLD를
즉시 정리하는 보상 처리 방식을 검토할 수 있습니다.

### 추가 개선 사항

- 좌석 충돌 발생 시 좌석맵 자동 갱신
- 좌석 UNIQUE 제약조건 위반과 기타 데이터 무결성 예외의 구분
- 실제 MySQL 및 Redis 기반 동시성 통합 테스트
- 실행 환경의 DB UNIQUE 제약조건 적용 여부 검증

## 13. Key Technologies (핵심 기술)

- Redis
- Redis TTL
- Lua Script
- MySQL UNIQUE Constraint
- JPA
- Spring Transaction
- HTTP 409 Conflict

---

> 위 예약번호, 좌석 번호 및 동시 요청 시나리오는
> 구현 방식의 이해를 돕기 위한 예시입니다.
> 실제 동시성 통합 테스트 결과를 의미하지 않습니다.

[← 프로젝트 메인 README로 돌아가기](../../README.md)
