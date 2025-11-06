# Vue.js 상세 분석 보고서

## 목차
1. [Vue.js 프로젝트 구조](#1-vuejs-프로젝트-구조) ........................ 1
2. [컴포넌트 분석](#2-컴포넌트-분석) ............................... 2
3. [상태 관리](#3-상태-관리) ..................................... 3
4. [라우팅 시스템](#4-라우팅-시스템) ............................. 4
5. [API 통신](#5-api-통신) ..................................... 5
6. [성능 최적화](#6-성능-최적화) ............................... 6
7. [보안](#7-보안) ........................................... 7

## 1. Vue.js 프로젝트 구조

### 1.1 디렉토리 구조
```
gateway-ui/
├── src/
│   ├── assets/          # 정적 리소스
│   ├── components/      # 재사용 가능한 컴포넌트
│   ├── views/          # 페이지 컴포넌트
│   ├── stores/         # Pinia 상태 관리
│   ├── router/         # Vue Router 설정
│   ├── App.vue         # 루트 컴포넌트
│   └── main.ts         # 애플리케이션 진입점
├── public/             # 정적 파일
└── package.json        # 프로젝트 설정
```

### 1.2 주요 기술 스택
- **프레임워크**: Vue.js 3
- **언어**: TypeScript
- **상태 관리**: Pinia
- **라우팅**: Vue Router
- **HTTP 클라이언트**: Axios
- **스타일링**: CSS/SCSS

## 2. 컴포넌트 분석

### 2.1 컴포넌트 계층 구조
```mermaid
graph TD
    App[App.vue] --> Nav[NavBar]
    App --> Router[Router]
    Router --> Home[HomeView]
    Router --> Products[ProductsView]
    Router --> Orders[OrdersView]
    Router --> Board[BoardView]
    Products --> ProductCard[ProductCard]
    Products --> ProductList[ProductList]
    Orders --> OrderList[OrderList]
    Orders --> OrderDetail[OrderDetail]
    Board --> PostList[PostList]
    Board --> PostDetail[PostDetail]
```

### 2.2 주요 컴포넌트 설명

#### 2.2.1 ProductCard 컴포넌트
```vue
<template>
  <div class="product-card">
    <img :src="product.imageUrl" :alt="product.name">
    <h3>{{ product.name }}</h3>
    <p>{{ product.price }}원</p>
    <button @click="addToCart">장바구니 담기</button>
  </div>
</template>

<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'

interface Product {
  id: number;
  name: string;
  price: number;
  imageUrl: string;
}

const props = defineProps<{
  product: Product
}>()

const emit = defineEmits<{
  (e: 'add-to-cart', product: Product): void
}>()

const addToCart = () => {
  emit('add-to-cart', props.product)
}
</script>
```

#### 2.2.2 OrderList 컴포넌트
```vue
<template>
  <div class="order-list">
    <h2>주문 내역</h2>
    <div v-if="loading">로딩 중...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else>
      <div v-for="order in orders" :key="order.id" class="order-item">
        <span>주문번호: {{ order.id }}</span>
        <span>상품: {{ order.productName }}</span>
        <span>수량: {{ order.quantity }}</span>
        <span>총액: {{ order.totalPrice }}원</span>
        <span>주문일: {{ formatDate(order.orderDate) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useOrderStore } from '@/stores/order'

const orderStore = useOrderStore()

onMounted(async () => {
  await orderStore.fetchOrders()
})

const formatDate = (date: string) => {
  return new Date(date).toLocaleDateString('ko-KR')
}
</script>
```

## 3. 상태 관리

### 3.1 Pinia 스토어 구조
```typescript
// stores/order.ts
import { defineStore } from 'pinia'
import axios from 'axios'

interface Order {
  id: number;
  productName: string;
  quantity: number;
  totalPrice: number;
  orderDate: string;
}

interface OrderState {
  orders: Order[];
  loading: boolean;
  error: string | null;
}

export const useOrderStore = defineStore('order', {
  state: (): OrderState => ({
    orders: [],
    loading: false,
    error: null
  }),

  getters: {
    totalOrders: (state) => state.orders.length,
    totalAmount: (state) => 
      state.orders.reduce((sum, order) => sum + order.totalPrice, 0)
  },

  actions: {
    async fetchOrders() {
      this.loading = true;
      try {
        const response = await axios.get('/api/orders');
        this.orders = response.data;
      } catch (error) {
        this.error = '주문 목록을 불러오는데 실패했습니다.';
      } finally {
        this.loading = false;
      }
    },

    async createOrder(orderData: Omit<Order, 'id'>) {
      try {
        const response = await axios.post('/api/orders', orderData);
        this.orders.push(response.data);
        return response.data;
      } catch (error) {
        this.error = '주문 생성에 실패했습니다.';
        throw error;
      }
    }
  }
});
```

### 3.2 상태 관리 패턴
- **중앙 집중식 상태 관리**: Pinia를 사용하여 전역 상태 관리
- **모듈화된 스토어**: 기능별로 스토어를 분리하여 관리
- **타입 안전성**: TypeScript를 활용한 타입 체크

## 4. 라우팅 시스템

### 4.1 라우터 설정
```typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '@/views/HomeView.vue'
import ProductsView from '@/views/ProductsView.vue'
import OrdersView from '@/views/OrdersView.vue'
import BoardView from '@/views/BoardView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: HomeView
    },
    {
      path: '/products',
      name: 'products',
      component: ProductsView,
      meta: { requiresAuth: true }
    },
    {
      path: '/orders',
      name: 'orders',
      component: OrdersView,
      meta: { requiresAuth: true }
    },
    {
      path: '/board',
      name: 'board',
      component: BoardView
    }
  ]
})

// 네비게이션 가드
router.beforeEach((to, from, next) => {
  const isAuthenticated = localStorage.getItem('token')
  
  if (to.meta.requiresAuth && !isAuthenticated) {
    next('/login')
  } else {
    next()
  }
})

export default router
```

### 4.2 라우팅 기능
- **히스토리 모드**: HTML5 History API 사용
- **라우트 가드**: 인증이 필요한 페이지 보호
- **중첩 라우트**: 복잡한 페이지 구조 지원

## 5. API 통신

### 5.1 Axios 설정
```typescript
// api/axios.ts
import axios from 'axios'

const instance = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json'
  }
})

// 요청 인터셉터
instance.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

// 응답 인터셉터
instance.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // 토큰 만료 처리
      localStorage.removeItem('token')
      router.push('/login')
    }
    return Promise.reject(error)
  }
)

export default instance
```

### 5.2 API 서비스
```typescript
// api/orderService.ts
import axios from './axios'

export const orderService = {
  async getOrders() {
    const response = await axios.get('/api/orders')
    return response.data
  },

  async createOrder(orderData: any) {
    const response = await axios.post('/api/orders', orderData)
    return response.data
  },

  async getOrderById(id: number) {
    const response = await axios.get(`/api/orders/${id}`)
    return response.data
  }
}
```

## 6. 성능 최적화

### 6.1 컴포넌트 최적화
- **지연 로딩**: 라우트 기반 코드 분할
- **가상 스크롤**: 대량의 데이터 표시
- **메모이제이션**: computed 속성 활용

### 6.2 캐싱 전략
- **API 응답 캐싱**: Pinia persist 플러그인 사용
- **이미지 최적화**: lazy loading과 캐싱
- **상태 캐싱**: localStorage 활용

## 7. 보안

### 7.1 인증/인가
- **JWT 토큰 관리**: localStorage에 저장
- **XSS 방지**: v-html 디렉티브 제한
- **CSRF 방지**: 토큰 기반 인증

### 7.2 데이터 보안
- **민감 정보 처리**: 환경 변수 사용
- **입력 검증**: v-model 디렉티브 활용
- **에러 처리**: try-catch 구문 사용

## 8. 키워드 인덱스

C
- Component 2
  - 컴포넌트 구조
  - 컴포넌트 생명주기
- Composition API 2
  - setup 함수
  - 반응성 시스템

P
- Pinia 3
  - 상태 관리
  - 스토어 구조

R
- Router 4
  - 라우팅 설정
  - 네비게이션 가드

S
- Security 7
  - 인증/인가
  - 데이터 보안

T
- TypeScript 1
  - 타입 시스템
  - 인터페이스 정의

V
- Vue.js 1
  - 프레임워크 구조
  - 핵심 기능 