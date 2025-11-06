<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import axios from 'axios'
import { useRoute } from 'vue-router'

const route = useRoute()

interface OrderStatus {
  id: number
  title: string
  content: string
  createdAt: string
  author: string
  category: string
  orderId: number
}

const orders = ref<OrderStatus[]>([])
const currentPage = ref(0)
const totalPages = ref(1)
const pageSize = 10

const fetchOrders = async (page: number) => {
  try {
    const response = await axios.get(`/api/boards?page=${page}&size=${pageSize}`)
    console.log('API Response:', response.data) // 디버깅을 위한 로그 추가
    orders.value = response.data.content
    totalPages.value = response.data.totalPages
  } catch (error) {
    console.error('주문 현황을 불러오는데 실패했습니다:', error)
  }
}

const changePage = (page: number) => {
  currentPage.value = page
  fetchOrders(page)
}

onMounted(() => {
  fetchOrders(0)
})

watch(() => route.path, () => {
  fetchOrders(0)
})
</script>

<template>
  <div class="container mt-5">
    <div class="card shadow-sm">
      <div class="card-header bg-primary text-white">
        <h2 class="mb-0">주문 완료 현황</h2>
      </div>
      <div class="card-body">
        <div class="table-responsive">
          <table class="table table-hover">
            <thead class="table-light">
              <tr>
                <th class="text-center">ID</th>
                <th class="text-center">주문 ID</th>
                <th>제목</th>
                <th>내용</th>
                <th class="text-center">작성자</th>
                <th class="text-center">카테고리</th>
                <th class="text-center">생성일</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in orders" :key="order.id">
                <td class="text-center">{{ order.id }}</td>
                <td class="text-center">{{ order.orderId }}</td>
                <td class="fw-bold">{{ order.title }}</td>
                <td class="text-truncate" style="max-width: 200px;">{{ order.content }}</td>
                <td class="text-center">{{ order.author }}</td>
                <td class="text-center">
                  <span class="badge bg-info">{{ order.category }}</span>
                </td>
                <td class="text-center">{{ new Date(order.createdAt).toLocaleString() }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        
        <nav v-if="totalPages > 1" class="mt-4">
          <ul class="pagination justify-content-center">
            <li class="page-item" :class="{ disabled: currentPage === 0 }">
              <a class="page-link" href="#" @click.prevent="changePage(currentPage - 1)">
                <i class="bi bi-chevron-left"></i>
              </a>
            </li>
            <li v-for="page in totalPages" :key="page" class="page-item" :class="{ active: currentPage === page - 1 }">
              <a class="page-link" href="#" @click.prevent="changePage(page - 1)">{{ page }}</a>
            </li>
            <li class="page-item" :class="{ disabled: currentPage === totalPages - 1 }">
              <a class="page-link" href="#" @click.prevent="changePage(currentPage + 1)">
                <i class="bi bi-chevron-right"></i>
              </a>
            </li>
          </ul>
        </nav>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  border-radius: 10px;
  border: none;
}

.card-header {
  border-radius: 10px 10px 0 0 !important;
  padding: 1rem;
}

.table th {
  font-weight: 600;
  border-bottom: 2px solid #dee2e6;
}

.table td {
  vertical-align: middle;
}

.badge {
  padding: 0.5em 0.8em;
  font-weight: 500;
}

.pagination .page-link {
  color: #0d6efd;
  border: none;
  margin: 0 2px;
  border-radius: 5px;
}

.pagination .page-item.active .page-link {
  background-color: #0d6efd;
  color: white;
}

.pagination .page-item.disabled .page-link {
  color: #6c757d;
  pointer-events: none;
}

.table-hover tbody tr:hover {
  background-color: rgba(13, 110, 253, 0.05);
}
</style> 