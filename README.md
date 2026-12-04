
# ✈️ Airline Booking System

### 항공 예약 및 전자항공권 발권 시스템

항공 예약·발권 실무 경험을 바탕으로 제작한 개인 웹 프로젝트입니다.

항공편 검색부터 예약, 부가서비스 선택, 결제, 전자항공권 발행까지
항공 예약의 주요 과정을 하나의 웹 애플리케이션으로 구현했습니다.

---

### 📌 Project Overview

| 항목 | 내용 |
|---|---|
| 프로젝트 유형 | 개인 프로젝트 |
| 개발 분야 | Backend / Web Application |
| 주요 기술 | Java, Spring Boot, JPA, MySQL, Redis |
| 배포 환경 | AWS EC2, Docker Compose, Nginx |
| 프로젝트 상태 | 주요 기능 구현 및 배포 테스트 완료 |

---

### 🎯 Project Goals

- 항공 예약·발권 업무 흐름을 웹 서비스로 구현
- 예약, 승객, 항공권 등 관계형 데이터 구조 설계
- Redis를 활용한 임시 데이터 관리
- Docker 기반 실행 환경 구성 및 AWS 서버 배포
- 실제 예약 과정을 테스트하고 개선


---



### 🏗 System Architecture

```mermaid
flowchart TB
    U["사용자 브라우저"]
    DNS["DuckDNS"]
    LE["Let's Encrypt"]

    U -.->|"도메인 조회"| DNS

    subgraph EC2["AWS EC2 (Ubuntu)"]
        N["Nginx Reverse Proxy :80 / :443"]
        CERT["Certbot"]

        subgraph DOCKER["Docker Compose"]
            APP["Spring Boot Application :8080"]
            DB[("MySQL 8.0")]
            REDIS[("Redis 7")]
        end

        CERT -.->|"TLS 인증서 관리"| N
        N -->|"HTTP / 127.0.0.1:8080"| APP
        APP -->|"JPA / Hibernate"| DB
        APP -->|"Redis Connection"| REDIS
    end

    U -->|"HTTPS :443"| N
    CERT -.->|"인증서 발급 및 갱신 요청"| LE
```

**Architecture Overview**

- **DuckDNS**: 서비스 도메인 제공 및 AWS EC2 IP 주소 연결
- **Let's Encrypt**: HTTPS 통신을 위한 TLS 인증서 발급
- **Certbot**: TLS 인증서 발급 및 갱신 관리
- **Nginx**: HTTPS 요청 처리 및 Spring Boot 애플리케이션으로의 리버스 프록시
- **Spring Boot**: 예약, 결제, 발권 등 비즈니스 로직 처리
- **MySQL**: 예약, 결제, 항공권 및 재고 등 영속 데이터 저장
- **Redis**: 좌석 임시 점유, 예약 유효시간과 연계한 TTL 및 임시 데이터 관리
- **Docker Compose**: 애플리케이션, MySQL, Redis 컨테이너 관리
- **AWS EC2**: 애플리케이션 배포 및 실행 환경

**HTTPS & Reverse Proxy**

Let's Encrypt에서 발급받은 TLS 인증서를 Nginx에 적용하여
사용자와 서버 간 HTTPS 통신을 구성하였습니다.

Nginx에서 HTTPS 요청을 처리한 후 내부 Spring Boot 애플리케이션
(`127.0.0.1:8080`)으로 HTTP 요청을 전달하도록 구성하였습니다.


---

### 🗂 Database ERD

#### Reservation Flight Domain

예약 항공편과 운항 일정, 운임 및 상태 변경 이력의 데이터 관계를 나타냅니다.

![Reservation Flight ERD](reservation-flight-erd.png)



---

### 👤 Use Case Diagram

비회원은 회원가입, 로그인 및 항공편 검색 기능을 이용할 수 있습니다.
항공편 예약과 결제, 전자항공권 조회 등은 로그인한 회원에게 제공됩니다.

```mermaid
flowchart LR
    G["👤 비회원"]
    M["👤 로그인 회원"]

    subgraph SYS["Airline Booking System"]
        SIGNUP(["회원가입"])
        LOGIN(["로그인"])
        SEARCH(["항공편 검색"])
        SELECT(["항공편 선택"])
        PASSENGER(["승객 정보 입력"])
        SERVICE(["좌석 / 수하물 / 기내식 선택"])
        PAYMENT(["결제"])
        TICKET(["전자항공권 확인"])
        MY(["예약 조회"])
    end

    G --- SIGNUP
    G --- LOGIN
    G --- SEARCH

    M --- SEARCH
    M --- SELECT
    M --- PASSENGER
    M --- SERVICE
    M --- PAYMENT
    M --- TICKET
    M --- MY
```

---

## Service Screenshots (주요 서비스 화면)

항공편 검색부터 부가서비스 선택, 결제, 발권 및 예약 조회까지의 전체 서비스 흐름입니다.

### 1. Flight Search & Selection (항공편 검색 및 선택)

- 편도 및 왕복 여정 검색
- 출발지, 도착지, 여행 일정 및 탑승 인원 설정
- 운항 일정과 운임 유형에 따른 항공편 선택

<p align="center">
  <img src="./screenshots/01-flight-search.png" width="90%">
</p>

<p align="center">
  <img src="./screenshots/02-outbound-selection.png" width="90%">
  <img src="./screenshots/02-outbound-selection2.png" width="90%">
  <img src="./screenshots/03-inbound-selection.png" width="90%">
</p>

### 2. Passenger Information (탑승객 정보 입력)

- 탑승객 및 예약자 정보 입력
- 탑승객 유형에 따른 입력 정보 검증

<p align="center">
  <img src="./screenshots/04-passenger-info.png" width="90%">
</p>

### 3. Ancillary Services (부가서비스 선택)

#### Seat Selection (좌석 선택)

- 좌석 등급 및 위치에 따른 차등 요금 적용
- 좌석별 선택 가능 여부 확인 및 임시 선점

<p align="center">
  <img src="./screenshots/05-seat-selection.png" width="90%">
</p>

#### Baggage Selection (수하물 선택)

- 운임 유형에 따른 위탁수하물 조건 적용
- 추가 수하물 구매 및 요금 계산

<p align="center">
  <img src="./screenshots/06-baggage-selection.png" width="90%">
</p>

#### Meal Selection (기내식 선택)

- 노선별 구매 가능한 기내식 제공
- 기내식 재고에 따른 구매 가능 여부 확인

<p align="center">
  <img src="./screenshots/07-meal-selection.png" width="90%">
</p>

### 4. Booking Review (예약 및 결제 금액 확인)

- 항공운임, 유류할증료, 공항시설 사용료 및 기타 세금 확인
- 선택한 부가서비스 내역 및 최종 결제 금액 확인
- 결제 전 예약 정보 확인

<p align="center">
  <img src="./screenshots/08-price-summary.png" width="49%">
  <img src="./screenshots/08-price-summary2.png" width="49%">
</p>

<p align="center">
  <img src="./screenshots/09-booking-review.png" width="90%">
</p>

### 5. Payment & Booking Completion (결제 및 예약 완료)

- 결제 수단 선택 및 외부 결제 서비스 연동
- 결제 승인 결과 검증
- 결제 완료 후 항공권 발권 처리

<p align="center">
  <img src="./screenshots/10-payment-method.png" width="90%">
</p>

<p align="center">
  <img src="./screenshots/11-payment-process.png" width="49%">
  <img src="./screenshots/11-payment-process2.png" width="49%">
</p>

<p align="center">
  <img src="./screenshots/12-booking-complete.png" width="90%">
</p>

### 6. Reservation Management (예약 조회 및 관리)

- 마이페이지를 통한 예약 목록 조회
- 예약 상세 정보 및 구매한 부가서비스 확인
- 발권된 전자항공권(E-Ticket) 열람

<p align="center">
  <img src="./screenshots/13-my-reservations.png" width="90%">
  <img src="./screenshots/14-reservation-detail.png" width="90%">
  <img src="./screenshots/15-e-ticket.png" width="90%">
</p>

---


## Key Features & Technical Implementation (핵심 기능 및 기술적 구현)

항공 예약 과정에서 발생할 수 있는 동시 요청, 구매 내역 변경,
중복 결제, 결제 이후 발권 실패 및 예약 만료 등의 예외 상황을 고려하여
데이터 정합성과 안정적인 예약 처리를 중심으로 구현하였습니다.

### 핵심 기술 구현 요약

| No. | 핵심 구현 | 주요 적용 기술 | 상세 문서 |
| :---: | --- | --- | :---: |
| 01 | 결제 승인과 발권 처리 분리 | Transaction, Scheduler, Idempotency | [상세 보기](docs/implementation/01-payment-and-ticketing.md) |
| 02 | 구매 내역 변경 감지 및 최종 확정 | SHA-256, Pessimistic Lock | [상세 보기](docs/implementation/02-purchase-confirmation.md) |
| 03 | 예약 유효시간 관리 및 만료 재고 회수 | Scheduler, Redis TTL, Pessimistic Lock | [상세 보기](docs/implementation/03-reservation-expiration.md) |
| 04 | 좌석 임시 점유 및 중복 배정 방지 | Redis, Lua Script, DB UNIQUE | [상세 보기](docs/implementation/04-seat-concurrency-control.md) |
| 05 | 항공권·부가서비스 재고 동시성 및 정합성 관리 | Atomic UPDATE, Transaction, Pessimistic Lock | [상세 보기](docs/implementation/05-inventory-concurrency-control.md) |
| 06 | 승객·구간별 부가서비스 관리 | Domain Modeling, Business Logic | [상세 보기](docs/implementation/06-ancillary-service.md) |
| 07 | 항공 운임 및 통합 요금 계산 | BigDecimal, DECIMAL, MoneyPolicy | [상세 보기](docs/implementation/07-fare-calculation.md) |

---

### 1. Payment & Ticketing
#### 결제 승인과 발권 처리 분리

**Problem**

결제 승인 이후 발권에 실패할 경우 결제 정보와 발권 상태가
불일치하거나 고객의 재요청으로 중복 결제가 발생할 수 있습니다.

**Implementation**

- 결제 승인과 발권 처리의 트랜잭션 분리
- 결제 승인 이후 예약 상태를 `AWAITING_ISSUANCE`로 전환
- 결제 트랜잭션 커밋 이후 발권 처리
- 발권 실패 시 스케줄러를 통한 미발권 예약 재처리
- 예약 상태 및 기존 결제 내역 검증을 통한 중복 결제 방지

**Result**

결제 승인 이후 발권에 실패하더라도 기존 결제 정보를 유지하고,
추가 결제 없이 발권을 재처리할 수 있도록 구현하였습니다.

[상세 구현 및 처리 시나리오 보기](docs/implementation/01-payment-and-ticketing.md)

---

### 2. Purchase Confirmation
#### 구매 내역 변경 감지 및 최종 확정

**Problem**

동일 예약을 여러 브라우저 탭에서 진행할 경우,
고객이 확인한 구매 내역과 실제 결제 대상이 달라질 수 있습니다.

특히 동일 가격의 좌석이나 부가서비스 변경은
결제 금액 비교만으로 감지할 수 없습니다.

**Implementation**

- 승객, 여정, 부가서비스, 금액 및 약관 기반 SHA-256 비교값 생성
- 최종 구매 확정 시 최신 DB 내역과 비교
- 비관적 락을 활용한 동일 예약의 동시 변경 제어
- 동의 기록, 예약 상태 전환 및 상태 이력을 동일 트랜잭션에서 처리
- 구매 내역 확정 이후 기존 구매 내역 수정 차단

**Result**

결제 금액이 동일하더라도 구매 내역의 변경을 감지하고,
고객이 확인하고 동의한 구매 내역을 기준으로
결제가 진행되도록 구현하였습니다.

[상세 구현 및 처리 시나리오 보기](docs/implementation/02-purchase-confirmation.md)

---

### 3. Reservation Expiration & Inventory Recovery
#### 예약 유효시간 관리 및 만료 재고 회수

**Problem**

미결제 예약의 재고가 반환되지 않거나,
예약 연장 및 결제 처리와 만료 회수가 동시에 진행될 경우
유효한 예약의 재고가 잘못 반환될 수 있습니다.

**Implementation**

- 예약 유효시간 및 연장 횟수 관리
- 예약 연장 커밋 이후 Redis 좌석 HOLD TTL 연동
- 스케줄러를 통한 만료 예약 자동 회수
- 비관적 락 획득 후 최신 예약 상태 재조회
- 예약 상태, 유효시간 및 주문 상태 재검증
- 항공편·운임별 잔여 좌석 및 기내식 재고의 원자적 반환

**Result**

미결제 만료 예약의 재고를 자동으로 회수하고,
이미 연장·결제·회수된 예약의 잘못된 재고 반환을
방지하도록 구현하였습니다.

[상세 구현 및 처리 시나리오 보기](docs/implementation/03-reservation-expiration.md)

---

### 4. Seat Hold & Concurrency Control
#### 좌석 임시 점유 및 중복 배정 방지

**Problem**

여러 고객이 동일한 항공편의 좌석을 동시에 선택할 경우,
좌석 조회 시점과 저장 시점 사이에 경쟁 상태가
발생할 수 있습니다.

**Implementation**

- Redis TTL을 활용한 예약별 좌석 임시 점유 관리
- 다른 예약에서 HOLD 중인 좌석의 선택 제한
- Lua Script를 활용한 HOLD 소유권 검증 및 관리
- 항공편 스케줄 ID와 좌석 번호를 조합한 고유 키 생성
- DB UNIQUE 제약조건을 통한 최종 중복 저장 방지
- 좌석 충돌 발생 시 트랜잭션 롤백 및 HTTP 409 응답

**Result**

Redis를 통한 임시 점유 관리와 DB UNIQUE 제약조건을 통한
최종 데이터 무결성 검증을 분리하여,
동일 좌석의 중복 저장을 방지하도록 구현하였습니다.

[상세 구현 및 동시 요청 처리 시나리오 보기](docs/implementation/04-seat-concurrency-control.md)

---

### 5. Inventory Concurrency & Consistency Control
#### 항공권·부가서비스 재고 동시성 및 정합성 관리

**Problem**

기존 JPA 변경 감지 기반 재고 변경 방식에서는
동일한 재고에 대한 동시 요청으로 갱신 손실(Lost Update)이
발생할 가능성이 있습니다.

또한 일부 재고 변경에 실패할 경우 항공편, 운임 및
부가서비스 재고 사이의 정합성이 훼손될 수 있습니다.

**Implementation**

- 항공편·운임별 잔여 좌석 및 기내식 재고에 조건부 UPDATE 적용
- 재고 확인과 차감을 하나의 DB 연산으로 처리
- 원자적 차감(Atomic Decrement)을 통한 초과 차감 방지
- 원자적 증가(Atomic Increment)를 통한 재고 반환 및 갱신 손실 방지
- UPDATE 영향 행 수 검증을 통한 재고 변경 성공 여부 판단
- 관련 재고 변경을 동일 트랜잭션에서 처리
- 일부 재고 변경 실패 시 전체 트랜잭션 롤백
- 비관적 락 및 예약 상태 검증을 통한 중복 재고 반환 방지

**Result**

재고 수량의 동시 변경과 동일 예약의 중복 처리를 구분하여
제어하고, 트랜잭션을 통해 관련 재고 및 예약 정보의
정합성을 유지하도록 개선하였습니다.

**Verification**

H2 기반 재고 쿼리, 트랜잭션 롤백 및
예약 상태 변경 재검증 테스트를 통과하였습니다.

실제 MySQL 환경에서의 동시성 통합 테스트는
추가 검증 과제로 관리하고 있습니다.

[상세 구현 및 재고 동시성 처리 시나리오 보기](docs/implementation/05-inventory-concurrency-control.md)

---

### 6. Ancillary Service Management
#### 승객·구간별 부가서비스 관리

**Problem**

다인원 및 왕복 예약에서는 승객과 구간에 따라
서로 다른 부가서비스를 선택할 수 있어야 하며,
운임 및 승객 유형에 따른 구매 정책도 고려해야 합니다.

**Implementation**

- 승객 및 구간별 좌석·수하물·기내식 선택 내역 관리
- 기존 부가서비스 선택 내역 저장 및 복원
- 운임 종류별 수하물 구매 중량 정책 적용
- 승객 유형 및 연령에 따른 좌석 선택 제한
- 운항 노선 및 항공편별 기내식 재고 관리
- 출발시간에 따른 부가서비스 신청 마감 정책 적용

**Result**

항공 예약 도메인의 특성을 반영하여
승객, 여정, 운임 및 부가서비스 간의 관계를 구성하고,
서비스별 구매 정책을 비즈니스 로직으로 구현하였습니다.

[상세 구현 및 비즈니스 정책 보기](docs/implementation/06-ancillary-service.md)

---

### 7. Fare & Price Calculation
#### 항공 운임 및 통합 요금 계산

**Problem**

항공권의 최종 결제 금액은 승객 유형, 여정, 운임,
유류할증료, 세금 및 부가서비스에 따라 달라지며,
부동소수점 자료형 사용 시 금액 정밀도 문제가 발생할 수 있습니다.

**Implementation**

- 편도 및 왕복 여정의 구간별 항공 운임 계산
- 성인·소아·유아 유형별 운임 정책 적용
- 노선, 적용 기간 및 승객 유형별 유류할증료와 세금 계산
- 승객 및 구간별 부가서비스 요금 합산
- 기존 Float 기반 금액 자료형을 BigDecimal로 개선
- MySQL DECIMAL(19, 0)을 활용한 금액 저장
- MoneyPolicy를 통한 금액 처리 기준 관리
- TicketTax를 통한 발권 당시 세금 정보 보존

**Result**

항공 예약 도메인의 다양한 요금 정책을 반영하고,
금액 계산 및 저장 과정의 정밀도와 일관성을
유지하도록 구현하였습니다.

[상세 구현 및 요금 계산 예시 보기](docs/implementation/07-fare-calculation.md)

---

## Troubleshooting (트러블슈팅)

항공권 예약 및 결제 과정에서 발생할 수 있는 동시성 문제와 데이터 정합성 문제를 분석하고, 기존 처리 구조를 개선하였습니다.

| No. | 주요 문제 | 해결 방법 | 상세 문서 |
| :---: | --- | --- | :---: |
| 01 | 중복 결제 및 결제 이후 발권 실패 | 예약 상태 검증, 비관적 락, 멱등성 처리, 발권 재시도 | [상세 보기](docs/troubleshooting/01-payment-reliability.md) |
| 02 | 동시 재고 변경에 따른 갱신 손실 및 데이터 불일치 | 조건부 UPDATE, 원자적 재고 반환, 트랜잭션 관리 | [상세 보기](docs/troubleshooting/02-inventory-consistency.md) |
| 03 | 동일 좌석의 동시 선택 및 중복 저장 | Redis HOLD, DB UNIQUE 제약조건, 충돌 예외 처리 | [상세 보기](docs/troubleshooting/03-seat-concurrency.md) |

### 01. Payment Reliability & Failure Recovery
**결제 안정성 및 장애 복구 구조 개선**

- **Problem:** 결제 완료 이후 뒤로가기 및 동시 결제 요청으로 인한 중복 결제 가능성, 결제 승인 이후 발권 실패 문제
- **Root Cause:** 클라이언트 제어만으로는 중복 요청을 완전히 차단할 수 없으며, 결제와 발권의 처리 상태를 구분할 필요가 있음
- **Solution:** 예약 상태 검증, 비관적 락 및 멱등성 처리 적용, 결제와 발권의 처리 분리, 발권 재시도 스케줄러 구성
- **Result:** 중복 결제 방지 및 결제 완료 후 발권 실패 건에 대한 복구 구조 마련

[트러블슈팅 상세 보기](docs/troubleshooting/01-payment-reliability.md)

### 02. Inventory Concurrency & Consistency
**항공권·부가서비스 재고 동시성 및 정합성 개선**

- **Problem:** 동시 재고 변경에 따른 갱신 손실 가능성, Redis와 DB 간 기내식 재고 정합성 문제
- **Root Cause:** 조회 후 변경하는 재고 처리 방식과 Redis·DB 간 트랜잭션 범위 차이
- **Solution:** 조건부 UPDATE 및 원자적 재고 반환 적용, 기내식 재고와 선택 내역의 DB 트랜잭션 통합, 예약 만료 처리 시 최신 상태 재검증
- **Result:** 동시 재고 변경에 따른 갱신 손실 방지 및 재고 변경 실패 시 전체 롤백을 통한 정합성 확보

[트러블슈팅 상세 보기](docs/troubleshooting/02-inventory-consistency.md)

### 03. Seat Concurrency & Duplicate Assignment Prevention
**좌석 임시 점유 및 중복 배정 방지**

- **Problem:** 여러 고객이 동일한 좌석맵을 조회한 이후 같은 좌석을 동시에 선택할 수 있는 문제
- **Root Cause:** 좌석맵 조회 시점과 실제 선택 시점의 차이, 예약 단위 Redis HOLD 키의 보호 범위 한계
- **Solution:** Redis 기반 임시 점유 관리, 항공편·좌석번호 기반 DB UNIQUE 제약조건 적용, 좌석 저장 충돌 시 트랜잭션 롤백 및 재선택 안내
- **Result:** 임시 점유 단계에서 좌석 선택 충돌을 줄이고, 최종 DB 저장 단계에서 동일 좌석의 중복 저장 방지

[트러블슈팅 상세 보기](docs/troubleshooting/03-seat-concurrency.md)


---

## Retrospective (프로젝트 회고)

### 개발을 시작한 계기

항공사에서 근무하며 경험했던 업무상의 불편함과 개선이 필요하다고 느꼈던 부분들을 직접 기술로 해결해 보고 싶다는 생각에서 개발 공부를 시작하였습니다.

Java와 웹 개발을 학습하면서 코드를 이해하는 것과 직접 서비스를 설계하고 구현하는 것 사이에 큰 차이가 있음을 느꼈습니다. 이를 극복하고자 기존 업무 경험을 활용한 항공 예약 시스템 프로젝트를 시작하였습니다.

### 개발 과정과 시행착오

여러 항공사의 예약 서비스와 항공 데이터를 참고하고, 과거 CRS(SITA) 사용 경험을 바탕으로 항공 예약 시스템을 구성하였습니다.

개발 과정에서 AI를 코드 구현과 프론트엔드 개발에 적극적으로 활용하였으며, 생성된 코드를 분석하면서 기술의 동작 원리와 적용 이유를 학습하였습니다.

초기에는 기능 구현에 집중하였으나, 개발 과정에서 발생한 중복 결제, 재고 불일치 등의 문제를 개선하면서 데이터 정합성과 안정적인 서비스 처리의 중요성을 이해하게 되었습니다.

### 개발을 통해 배운 점

- 초기 설계와 데이터 모델링이 코드 구조 및 유지보수에 미치는 영향
- 트랜잭션과 동시성 제어를 통한 데이터 정합성 확보의 중요성
- 정상적인 처리 흐름뿐만 아니라 예외 상황과 실패 이후의 복구를 고려하는 설계의 필요성
- 항공 예약 시스템에서 경험한 기술적 문제들이 쇼핑몰, 티켓 예매 등 다양한 서비스에도 적용될 수 있다는 점

### 향후 개선 방향

- 독립적인 코드 작성 및 문제 해결 역량 강화
- 요구사항 분석, 데이터 모델링 및 시스템 설계 역량 향상
- 실제 MySQL·Redis 환경에서의 동시성 및 부하 테스트
- 대량 예약 요청에 따른 재고 잠금 경합 및 성능 분석
- 학습한 기술을 다양한 비즈니스 도메인에 적용

이번 프로젝트는 단순히 기능을 구현하는 것에서 나아가, 서비스의 안정성과 데이터 정합성을 고민하는 계기가 되었습니다. 앞으로는 프로젝트에서 얻은 경험과 지식을 바탕으로 스스로 설계하고 구현할 수 있는 개발자로 성장하고자 합니다.
