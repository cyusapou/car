
<template>
  <div class="min-h-screen bg-slate-900 p-6">
    <div class="max-w-7xl mx-auto">

      <!-- Header -->
      <h1 class="text-3xl font-bold text-white mb-6 tracking-wide">
        Product Catalog
      </h1>

      <!-- Filters -->
      <div class="flex flex-col md:flex-row gap-4 mb-8 items-stretch">

        <!-- Search -->
        <div class="flex-1 relative">
          <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-purple-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search products..."
            class="w-full pl-12 pr-4 py-3 rounded-2xl border-2 border-slate-700 
                   focus:outline-none focus:border-purple-500 
                   bg-slate-800/80 text-white placeholder-slate-500 
                   shadow-inner backdrop-blur-sm transition-all duration-300
                   focus:shadow-purple-500/20 focus:shadow-lg"
          />
        </div>

        <!-- Category -->
        <div class="relative min-w-[180px]">
          <div class="absolute inset-y-0 right-0 pr-4 flex items-center pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-purple-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </div>
          <select
            v-model="selectedCategory"
            class="w-full pl-4 pr-10 py-3 rounded-2xl border-2 border-slate-700 
                   focus:outline-none focus:border-purple-500 
                   bg-slate-800/80 text-white cursor-pointer
                   shadow-inner backdrop-blur-sm transition-all duration-300
                   appearance-none focus:shadow-purple-500/20 focus:shadow-lg"
          >
            <option value="" class="bg-slate-800">All Categories</option>
            <option 
              v-for="category in categories" 
              :key="category"
              :value="category"
              class="bg-slate-800"
            >
              {{ category }}
            </option>
          </select>
        </div>

      </div>

      <!-- Loading -->
      <div v-if="loading" class="text-center text-purple-400 text-lg">
        Loading products...
      </div>

      <!-- Empty -->
      <div v-else-if="filteredProducts.length === 0" class="text-center text-slate-400 text-xl">
        No products found.
      </div>

      <!-- Product Grid -->
      <div 
        v-else
        class="grid gap-6 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4"
      >
        <div
          v-for="item in filteredProducts"
          :key="item.id"
          class="bg-gradient-to-br from-slate-800 to-slate-700 
                 rounded-2xl shadow-lg hover:shadow-purple-500/30 
                 hover:scale-105 transition-all duration-300 overflow-hidden 
                 flex flex-col border border-slate-600/50"
        >
          <div class="h-52 w-full bg-slate-900/50 flex items-center justify-center p-4">
            <img 
              :src="item.image" 
              alt=""
              class="h-full w-full object-contain"
            />
          </div>

          <div class="p-5 flex flex-col flex-1">
            <h2 class="text-lg font-semibold text-white mb-2 line-clamp-2">
              {{ item.title }}
            </h2>

            <p class="text-sm text-slate-300 line-clamp-3 mb-4 flex-1">
              {{ item.description }}
            </p>

            <!-- Rating -->
            <div class="flex items-center mb-4">
              <div class="flex">
                <svg
                  v-for="star in 5"
                  :key="star"
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 24 24"
                  class="w-5 h-5"
                  :class="star <= Math.round(item.rating?.rate || 0)
                    ? 'text-purple-400'
                    : 'text-slate-600'"
                  fill="currentColor"
                >
                  <path
                    d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.787 
                       1.402 8.168L12 18.896l-7.336 3.87 
                       1.402-8.168L.132 9.211l8.2-1.193z"
                  />
                </svg>
              </div>
              <span class="ml-2 text-sm text-slate-400">
                ({{ item.rating?.count || 0 }})
              </span>
            </div>

            <div class="mt-auto">
              <span class="inline-block bg-purple-600 text-white 
                           font-bold text-lg px-4 py-2 rounded-lg">
                ${{ item.price }}
              </span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import api from './config'

const products = ref([])
const loading = ref(true)

const searchQuery = ref('')
const selectedCategory = ref('')

onMounted(async () => {
  try {
    const res = await api.get('/products')
    products.value = res.data
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
})

/* Unique Categories */
const categories = computed(() => {
  const allCategories = products.value.map(p => p.category)
  return [...new Set(allCategories)]
})

/* Filter Logic */
const filteredProducts = computed(() => {
  return products.value.filter(product => {

    const matchesSearch =
      product.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
      product.description.toLowerCase().includes(searchQuery.value.toLowerCase())

    const matchesCategory =
      !selectedCategory.value ||
      product.category === selectedCategory.value

    return matchesSearch && matchesCategory
  })
})
</script>