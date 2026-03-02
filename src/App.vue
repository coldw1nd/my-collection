<template>
  <div class="container mt-5 mb-5">
    <h1 class="text-center mb-4 text-primary">Моя коллекция</h1>

    <div class="card shadow-sm mb-4">
      <div class="card-header bg-light">
        <h5 class="mb-0">Добавить новый элемент</h5>
      </div>
      <div class="card-body">
        <form @submit.prevent="addItem" class="row g-3">
          <div class="col-md-4">
            <label class="form-label">Название</label>
            <input v-model="newItem.title" type="text" class="form-control" required placeholder="Например: Властелин колец">
          </div>
          <div class="col-md-4">
            <label class="form-label">Ссылка на фото (URL)</label>
            <input v-model="newItem.image" type="url" class="form-control" placeholder="https://...">
          </div>
          <div class="col-md-4">
            <label class="form-label">Описание</label>
            <textarea v-model="newItem.description" class="form-control" rows="1" placeholder="Краткое описание..."></textarea>
          </div>
          <div class="col-12 text-end">
            <button class="btn btn-success" type="submit">Добавить в коллекцию</button>
          </div>
        </form>
      </div>
    </div>

    <div class="d-flex justify-content-between align-items-center mb-3">
      <h4 class="mb-0">Всего элементов: {{ items.length }}</h4>
      <div class="d-flex align-items-center">
        <label class="me-2 fw-bold text-nowrap">Сортировка:</label>
        <select v-model="sortBy" class="form-select w-auto">
          <option value="newest">Сначала новые</option>
          <option value="title_asc">По алфавиту (А-Я)</option>
          <option value="title_desc">По алфавиту (Я-А)</option>
        </select>
      </div>
    </div>

    <div v-if="items.length === 0" class="alert alert-info text-center">
      Ваша коллекция пока пуста. Добавьте что-нибудь!
    </div>

    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
      <div v-for="item in sortedItems" :key="item.id" class="col">
        <div class="card h-100 shadow-sm border-0">
          <img :src="item.image" class="card-img-top" alt="Фото" style="height: 250px; object-fit: cover;">
          <div class="card-body d-flex flex-column">
            <h5 class="card-title fw-bold">{{ item.title }}</h5>
            <p class="card-text text-muted flex-grow-1">{{ item.description || 'Нет описания' }}</p>
            <button @click="removeItem(item.id)" class="btn btn-outline-danger w-100 mt-3">
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const items = ref([])
const sortBy = ref('newest')
const newItem = ref({
  title: '',
  description: '',
  image: ''
})

const addItem = () => {
  items.value.push({
    id: Date.now(),
    title: newItem.value.title,
    description: newItem.value.description,
    image: newItem.value.image || 'https://placehold.co/600x400/eeeeee/999999?text=Нет+фото',
    createdAt: Date.now()
  })
  
  newItem.value = { title: '', description: '', image: '' }
}

const removeItem = (id) => {
  items.value = items.value.filter(item => item.id !== id)
}

const sortedItems = computed(() => {
  let sorted = [...items.value]
  
  if (sortBy.value === 'newest') {
    sorted.sort((a, b) => b.createdAt - a.createdAt)
  } else if (sortBy.value === 'title_asc') {
    sorted.sort((a, b) => a.title.localeCompare(b.title))
  } else if (sortBy.value === 'title_desc') {
    sorted.sort((a, b) => b.title.localeCompare(a.title))
  }
  
  return sorted
})
</script>