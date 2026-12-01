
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

    subgraph EC2["AWS EC2 (Ubuntu)"]
        N["Nginx Reverse Proxy :80"]

        subgraph DOCKER["Docker Compose"]
            APP["Spring Boot Application :8080"]
            DB[("MySQL")]
            REDIS[("Redis")]
        end

        N -->|"127.0.0.1:8080"| APP
        APP -->|"JPA / Hibernate"| DB
        APP -->|"Redis Connection"| REDIS
    end

    U -->|"HTTP"| N
```


**Architecture Overview**

- **Nginx**: 외부 HTTP 요청을 Spring Boot 애플리케이션으로 전달
- **Spring Boot**: 예약, 결제, 발권 등 비즈니스 로직 처리
- **MySQL**: 예약 및 항공권 등 영속 데이터 저장
- **Redis**: 임시 데이터 저장 및 캐싱
- **Docker Compose**: 애플리케이션, MySQL, Redis 컨테이너 관리
- **AWS EC2**: 애플리케이션 배포 및 실행 환경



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

