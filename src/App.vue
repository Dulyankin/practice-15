<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Моя коллекция</h1>
    
    <div class="row mb-5">
      <div class="col-md-8 offset-md-2">
        <form @submit.prevent="addBook" class="card p-4 shadow-sm">
          <h4 class="mb-3">Добавить новый элемент</h4>
          <div class="mb-3">
            <input 
              v-model="newBook" 
              type="text" 
              class="form-control" 
              placeholder="Название (обязательно)" 
              required
            >
          </div>
          <div class="mb-3">
            <textarea 
              v-model="newDescription" 
              class="form-control" 
              placeholder="Описание" 
              rows="2"
            ></textarea>
          </div>
          <div class="mb-3">
            <input 
              v-model="newPhoto" 
              type="url" 
              class="form-control" 
              placeholder="Ссылка на фото (URL)"
            >
          </div>
          <button class="btn btn-primary w-100" type="submit">Добавить в коллекцию</button>
        </form>
      </div>
    </div>

    <div class="row mb-3" v-if="books.length > 0">
      <div class="col-md-4 ms-auto">
        <select v-model="sortBy" class="form-select shadow-sm">
          <option value="default">По порядку добавления</option>
          <option value="titleAsc">По названию (А-Я)</option>
          <option value="titleDesc">По названию (Я-А)</option>
        </select>
      </div>
    </div>

    <div class="row">
      <div 
        v-for="book in sortedBooks" 
        :key="book.id" 
        class="col-md-4 mb-4"
      >
        <div class="card h-100 shadow-sm">
          <img 
            v-if="book.photo" 
            :src="book.photo" 
            class="card-img-top" 
            alt="Фото обложки" 
            style="object-fit: cover; height: 200px;"
          >
          <div 
            v-else 
            class="card-img-top bg-light d-flex align-items-center justify-content-center text-muted" 
            style="height: 200px;"
          >
            <span>Нет фото</span>
          </div>

          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ book.title }}</h5>
            <p class="card-text flex-grow-1">{{ book.description }}</p>
            <button 
              @click="removeBook(book.id)" 
              class="btn btn-sm btn-danger mt-auto"
            >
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

const books = ref([])
const newBook = ref('')
const newDescription = ref('')
const newPhoto = ref('')
const sortBy = ref('default') // Переменная для хранения типа сортировки

const addBook = () => {
  if (newBook.value.trim() !== '') {
    books.value.push({
      id: Date.now(),
      title: newBook.value,
      description: newDescription.value,
      photo: newPhoto.value
    })
    
    newBook.value = ''
    newDescription.value = ''
    newPhoto.value = ''
  }
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

// Вычисляемое свойство для сортировки массива
const sortedBooks = computed(() => {
  // Создаем копию массива, чтобы не мутировать оригинальный
  let sorted = [...books.value]
  
  if (sortBy.value === 'titleAsc') {
    sorted.sort((a, b) => a.title.localeCompare(b.title))
  } else if (sortBy.value === 'titleDesc') {
    sorted.sort((a, b) => b.title.localeCompare(a.title))
  }
  
  return sorted
})
</script>