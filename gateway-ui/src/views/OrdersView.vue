<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()

interface Order {
  id: number
  productId: number
  quantity: number
  totalPrice: number
  customerName: string
  customerEmail: string
  orderDate: string
  status: string
}

interface Product {
  id: number
  name: string
  price: number
  stock: number
}

const orders = ref<Order[]>([])
const products = ref<Product[]>([])
const showModal = ref(false)
const editingOrder = ref<Order | null>(null)
const form = ref({
  productId: 0,
  quantity: 0,
  totalPrice: 0,
  status: 'PENDING',
  customerName: '',
  customerEmail: ''
})

const orderStatuses = [
  { value: 'PENDING', label: '대기중' },
  { value: 'PROCESSING', label: '처리중' },
  { value: 'COMPLETED', label: '완료' },
  { value: 'CANCELLED', label: '취소' }
]

const formatDate = (dateString: string) => {
  if (!dateString) return '날짜 없음';
  try {
    const date = new Date(dateString);
    return date.toLocaleString('ko-KR', {
      year: 'numeric',
      month: 'long',
      day: 'numeric',
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hour12: true,
      timeZone: 'Asia/Seoul'
    });
  } catch (error) {
    console.error('날짜 변환 오류:', error);
    return '날짜 없음';
  }
}

const loadOrders = async () => {
  try {
    const response = await axios.get('/api/orders')
    orders.value = response.data
  } catch (error) {
    console.error('주문 목록을 불러오는데 실패했습니다:', error)
  }
}

const loadProducts = async () => {
  try {
    const response = await axios.get('/api/products')
    products.value = response.data
  } catch (error) {
    console.error('상품 목록을 불러오는데 실패했습니다:', error)
  }
}

const calculateTotalPrice = () => {
  const selectedProduct = products.value.find(p => p.id === form.value.productId)
  if (selectedProduct) {
    form.value.totalPrice = selectedProduct.price * form.value.quantity
  }
}

const showAddOrderModal = () => {
  editingOrder.value = null
  form.value = {
    productId: 0,
    quantity: 0,
    totalPrice: 0,
    status: 'PENDING',
    customerName: authStore.username || '',
    customerEmail: authStore.username + '@example.com'
  }
  showModal.value = true
  loadProducts()
}

const showEditOrderModal = (order: Order) => {
  editingOrder.value = order
  form.value = {
    productId: order.productId,
    quantity: order.quantity,
    totalPrice: order.totalPrice,
    status: order.status,
    customerName: order.customerName,
    customerEmail: order.customerEmail
  }
  showModal.value = true
}

const saveOrder = async () => {
  try {
    if (editingOrder.value) {
      await axios.put(`/api/orders/${editingOrder.value.id}`, form.value)
      
      // 주문 상태가 완료로 변경되었을 때 게시판으로 메시지 전송
      if (form.value.status === 'COMPLETED' && editingOrder.value.status !== 'COMPLETED') {
        const selectedProduct = products.value.find(p => p.id === form.value.productId)
        if (selectedProduct) {
          const orderCompleteMessage = {
            orderId: editingOrder.value.id,
            productName: selectedProduct.name,
            quantity: form.value.quantity,
            customerName: form.value.customerName,
            orderDate: new Date().toISOString()
          }
          await axios.post('/api/orders/complete', orderCompleteMessage)
        }
      }
    } else {
      // 새 주문 생성 시 orderDate 추가
      const newOrder = {
        ...form.value,
        orderDate: new Date().toISOString()
      }
      await axios.post('/api/orders', newOrder)
    }
    showModal.value = false
    loadOrders()
  } catch (error) {
    console.error('주문 저장에 실패했습니다:', error)
  }
}

const deleteOrder = async (id: number) => {
  if (confirm('정말 삭제하시겠습니까?')) {
    try {
      await axios.delete(`/api/orders/${id}`)
      loadOrders()
    } catch (error) {
      console.error('주문 삭제에 실패했습니다:', error)
    }
  }
}

onMounted(() => {
  loadOrders()
  loadProducts()
})
</script>

<template>
  <div class="card">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <h2>주문 관리</h2>
      <button class="btn btn-primary" @click="showAddOrderModal">주문 추가</button>
    </div>

    <div class="table-responsive">
      <table class="table">
        <thead>
          <tr>
            <th>ID</th>
            <th>상품 ID</th>
            <th>수량</th>
            <th>총 가격</th>
            <th>고객명</th>
            <th>이메일</th>
            <th>주문일</th>
            <th>상태</th>
            <th>작업</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="order in orders" :key="order.id">
            <td>{{ order.id }}</td>
            <td>{{ order.productId }}</td>
            <td>{{ order.quantity }}</td>
            <td>{{ order.totalPrice }}</td>
            <td>{{ order.customerName }}</td>
            <td>{{ order.customerEmail }}</td>
            <td>{{ formatDate(order.orderDate) }}</td>
            <td>{{ order.status }}</td>
            <td>
              <button class="btn btn-sm btn-primary me-2" @click="showEditOrderModal(order)">수정</button>
              <button class="btn btn-sm btn-danger" @click="deleteOrder(order.id)">삭제</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- 주문 추가/수정 모달 -->
  <div v-if="showModal" class="modal show d-block" tabindex="-1">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">{{ editingOrder ? '주문 수정' : '주문 추가' }}</h5>
          <button type="button" class="btn-close" @click="showModal = false"></button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="saveOrder">
            <div class="mb-3">
              <label class="form-label">상품</label>
              <select class="form-control" v-model="form.productId" required>
                <option value="0">상품을 선택하세요</option>
                <option v-for="product in products" :key="product.id" :value="product.id">
                  {{ product.name }} - {{ product.price }}원 (재고: {{ product.stock }})
                </option>
              </select>
            </div>
            <div class="mb-3">
              <label class="form-label">수량</label>
              <input type="number" class="form-control" v-model="form.quantity" @input="calculateTotalPrice" required>
            </div>
            <div class="mb-3">
              <label class="form-label">총 가격</label>
              <input type="number" class="form-control" v-model="form.totalPrice" readonly>
            </div>
            <div class="mb-3">
              <label class="form-label">상태</label>
              <select class="form-control" v-model="form.status" required>
                <option v-for="status in orderStatuses" :key="status.value" :value="status.value">
                  {{ status.label }}
                </option>
              </select>
            </div>
            <div class="mb-3">
              <label class="form-label">고객명</label>
              <input type="text" class="form-control" v-model="form.customerName" required readonly>
            </div>
            <div class="mb-3">
              <label class="form-label">이메일</label>
              <input type="email" class="form-control" v-model="form.customerEmail" required readonly>
            </div>
            <div class="modal-footer">
              <button type="button" class="btn btn-secondary" @click="showModal = false">취소</button>
              <button type="submit" class="btn btn-primary">저장</button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
  <div v-if="showModal" class="modal-backdrop show"></div>
</template> 