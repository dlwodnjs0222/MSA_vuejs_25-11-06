# MSA 프로젝트 상세 분석 보고서

## 목차
1. [프로젝트 개요](#1-프로젝트-개요) ........................ 1
2. [시스템 아키텍처](#2-시스템-아키텍처) ................... 2
3. [백엔드 서비스 분석](#3-백엔드-서비스-분석) ............. 3
   3.1 [게이트웨이 서비스](#31-게이트웨이-서비스) ......... 4
   3.2 [주문 서비스](#32-주문-서비스) ................... 5
   3.3 [상품 서비스](#33-상품-서비스) ................... 6
   3.4 [게시판 서비스](#34-게시판-서비스) ............... 7
4. [프론트엔드 분석](#4-프론트엔드-분석) ................. 8
   4.1 [Vue.js 구조](#41-vuejs-구조) ................... 9
   4.2 [상태 관리](#42-상태-관리) ....................... 10
   4.3 [라우팅](#43-라우팅) ............................. 11
5. [주요 기능 구현](#5-주요-기능-구현) ................... 12
   5.1 [인증/인가](#51-인증인가) ....................... 13
   5.2 [주문 처리](#52-주문-처리) ....................... 14
   5.3 [상품 관리](#53-상품-관리) ....................... 15
6. [데이터 흐름](#6-데이터-흐름) ......................... 16
7. [키워드 인덱스](#7-키워드-인덱스) .................... 17

## 1. 프로젝트 개요

### 1.1 프로젝트 구조
```
sb3_msa3/
├── gateway-service/    # API 게이트웨이 서비스
├── order-service/      # 주문 관리 서비스
├── product-service/    # 상품 관리 서비스
├── board-service/      # 게시판 서비스
├── eureka-server/      # 서비스 디스커버리 서버
└── gateway-ui/         # Vue.js 프론트엔드
```

### 1.2 사용 기술 스택
- **백엔드**
  - Spring Boot 3.x
  - Spring Cloud
  - Spring Data JPA
  - H2 Database
  - RabbitMQ
  - Eureka Server

- **프론트엔드**
  - Vue.js 3
  - TypeScript
  - Pinia
  - Vue Router
  - Axios

## 2. 시스템 아키텍처

### 2.1 MSA 아키텍처
```mermaid
graph TD
    Client[Vue.js Client] --> Gateway[API Gateway]
    Gateway --> Order[Order Service]
    Gateway --> Product[Product Service]
    Gateway --> Board[Board Service]
    Order --> OrderDB[(Order DB)]
    Product --> ProductDB[(Product DB)]
    Board --> BoardDB[(Board DB)]
    Order --> MQ[RabbitMQ]
    Product --> MQ
    Board --> MQ
    Gateway --> Eureka[Eureka Server]
    Order --> Eureka
    Product --> Eureka
    Board --> Eureka
```

### 2.2 서비스 간 통신
- **동기 통신**: REST API
- **비동기 통신**: RabbitMQ
- **서비스 디스커버리**: Eureka Server

## 3. 백엔드 서비스 분석

### 3.1 게이트웨이 서비스

#### 3.1.1 주요 컴포넌트
```mermaid
classDiagram
    class GatewayService {
        +handleRequest()
        +routeRequest()
        +authenticate()
    }
    
    class AuthController {
        +login()
        +register()
    }
    
    class OrderController {
        +createOrder()
        +getOrders()
    }
    
    GatewayService --> AuthController
    GatewayService --> OrderController
```

#### 3.1.2 인증/인가 처리
```java
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Autowired
    private JwtUtil jwtUtil;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token != null && token.startsWith("Bearer ")) {
            token = token.substring(7);
            if (!jwtUtil.isTokenExpired(token)) {
                return true;
            }
        }
        response.sendRedirect("/login");
        return false;
    }
}
```

### 3.2 주문 서비스

#### 3.2.1 주문 엔티티
```java
@Entity
@Table(name = "ORDERS")
@Data
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long productId;
    private Integer quantity;
    private Double totalPrice;
    private String customerName;
    private String customerEmail;
    private LocalDateTime orderDate;
    private String status;
}
```

#### 3.2.2 주문 처리 로직
```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    @Autowired
    private OrderRepository orderRepository;

    @PostMapping
    public Order createOrder(@RequestBody Order order) {
        order.setOrderDate(LocalDateTime.now());
        order.setStatus("PENDING");
        return orderRepository.save(order);
    }
}
```

### 3.3 상품 서비스

#### 3.3.1 상품 엔티티
```java
@Entity
@Table(name = "PRODUCTS")
@Data
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Double price;
    private Integer stock;
    private String description;
}
```

### 3.4 게시판 서비스

#### 3.4.1 게시글 엔티티
```java
@Entity
@Table(name = "POSTS")
@Data
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String content;
    private String author;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

## 4. 프론트엔드 분석

### 4.1 Vue.js 구조

#### 4.1.1 컴포넌트 구조
```mermaid
graph TD
    App[App.vue] --> Router[Router]
    Router --> Home[HomeView]
    Router --> Products[ProductsView]
    Router --> Orders[OrdersView]
    Router --> Board[BoardView]
    Products --> ProductCard[ProductCard]
    Orders --> OrderList[OrderList]
    Board --> PostList[PostList]
```

#### 4.1.2 상태 관리
```typescript
// stores/order.ts
export const useOrderStore = defineStore('order', {
  state: () => ({
    orders: [],
    loading: false,
    error: null
  }),
  actions: {
    async fetchOrders() {
      this.loading = true;
      try {
        const response = await axios.get('/api/orders');
        this.orders = response.data;
      } catch (error) {
        this.error = error;
      } finally {
        this.loading = false;
      }
    }
  }
});
```

### 4.2 라우팅
```typescript
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/products',
    name: 'products',
    component: ProductsView
  },
  {
    path: '/orders',
    name: 'orders',
    component: OrdersView
  },
  {
    path: '/board',
    name: 'board',
    component: BoardView
  }
];
```

## 5. 주요 기능 구현

### 5.1 인증/인가
- JWT 기반 인증
- 역할 기반 접근 제어
- 토큰 만료 처리

### 5.2 주문 처리
- 주문 생성
- 주문 상태 관리
- 주문 이력 조회

### 5.3 상품 관리
- 상품 등록/수정/삭제
- 재고 관리
- 가격 관리

## 6. 데이터 흐름

### 6.1 주문 프로세스
```mermaid
sequenceDiagram
    participant Client as Vue.js Client
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Product as Product Service
    participant MQ as RabbitMQ

    Client->>Gateway: 주문 요청
    Gateway->>Order: 주문 생성
    Order->>Product: 재고 확인
    Product-->>Order: 재고 상태
    Order->>MQ: 주문 이벤트 발행
    Order-->>Gateway: 주문 결과
    Gateway-->>Client: 응답
```

## 7. 키워드 인덱스

A
- API Gateway 4
  - 요청 라우팅
  - 인증/인가 처리
- Axios 10
  - HTTP 클라이언트
  - API 통신

J
- JPA 5
  - 엔티티 매핑
  - 데이터베이스 접근
- JWT 13
  - 토큰 기반 인증
  - 보안 처리

M
- MSA 2
  - 마이크로서비스 아키텍처
  - 서비스 분리

R
- RabbitMQ 2
  - 메시지 큐
  - 비동기 통신
- REST API 2
  - HTTP 메서드
  - API 설계

S
- Spring Boot 3
  - 백엔드 프레임워크
  - 서비스 구현
- Spring Cloud 3
  - 클라우드 네이티브
  - 서비스 디스커버리

V
- Vue.js 8
  - 프론트엔드 프레임워크
  - 컴포넌트 기반 개발
- Vue Router 11
  - 라우팅 관리
  - 페이지 전환 