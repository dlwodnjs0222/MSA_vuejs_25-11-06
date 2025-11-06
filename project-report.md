# 스프링부트 MSA 프로젝트 분석 보고서

## 1. 프로젝트 개요

### 1.1 프로젝트 구조
```mermaid
graph TD
    A[Gateway Service] --> B[Eureka Server]
    C[Product Service] --> B
    D[Order Service] --> B
    E[Board Service] --> B
    A --> C
    A --> D
    A --> E
```

### 1.2 기술 스택
```mermaid
mindmap
  root((MSA))
    Backend
      Spring Boot 3.1.5
      Spring Cloud Gateway
      Eureka Server
      JWT
      RabbitMQ
    Frontend
      Vue.js 3
      TypeScript
      Bootstrap 5
      Pinia
    Database
      H2 Database
    Security
      JWT
      BCrypt
```

## 2. 서비스 상세 분석

### 2.1 Gateway Service (포트: 8000)
- **주요 기능**
  - API Gateway 역할
  - 인증/인가 처리
  - 서비스 라우팅
  - WebFlux 기반 비동기 처리

- **핵심 컴포넌트**
  ```mermaid
  classDiagram
    class GatewayService {
      +JwtUtil
      +RabbitMQConfig
      +OrderController
      +ProductController
    }
  ```

### 2.2 Product Service (포트: 8001)
- **주요 기능**
  - 상품 관리
  - CRUD API 제공

### 2.3 Order Service (포트: 8002)
- **주요 기능**
  - 주문 관리
  - CRUD API 제공

### 2.4 Board Service (포트: 8003)
- **주요 기능**
  - 게시판 관리
  - RabbitMQ 메시지 처리

## 3. 아키텍처 특징

### 3.1 마이크로서비스 통신
```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Service
    participant RabbitMQ
    
    Client->>Gateway: 요청
    Gateway->>Service: 서비스 호출
    Service->>RabbitMQ: 메시지 발행
    RabbitMQ-->>Service: 메시지 수신
    Service-->>Gateway: 응답
    Gateway-->>Client: 응답
```

### 3.2 보안 아키텍처
```mermaid
graph LR
    A[Client] -->|JWT Token| B[Gateway]
    B -->|인증| C[Service]
    B -->|인가| D[Resource]
```

## 4. 데이터 흐름

### 4.1 주문 프로세스
```mermaid
graph TD
    A[Client] -->|주문 요청| B[Gateway]
    B -->|주문 생성| C[Order Service]
    C -->|메시지 발행| D[RabbitMQ]
    D -->|메시지 수신| E[Board Service]
    E -->|게시판 업데이트| F[Board DB]
```

## 5. 성능 최적화

### 5.1 WebFlux vs Web MVC
```mermaid
graph LR
    A[WebFlux] -->|비동기| B[높은 동시성]
    C[Web MVC] -->|동기| D[제한된 동시성]
```

## 6. 배포 아키텍처

### 6.1 서비스 배포 구조
```mermaid
graph TD
    A[Load Balancer] --> B[Gateway Service]
    B --> C[Eureka Server]
    B --> D[Product Service]
    B --> E[Order Service]
    B --> F[Board Service]
```

## 7. 모니터링 및 로깅

### 7.1 로깅 구조
```mermaid
graph LR
    A[Service] -->|로그| B[Centralized Logging]
    B -->|분석| C[Monitoring Dashboard]
```

## 8. 결론

### 8.1 프로젝트 특징
- 마이크로서비스 아키텍처 구현
- 비동기 메시지 처리
- 보안 강화
- 확장 가능한 구조

### 8.2 향후 개선사항
- 서킷 브레이커 패턴 도입
- 분산 추적 시스템 구축
- 컨테이너화 및 오케스트레이션 