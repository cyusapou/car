<template>
  <div class="p-6">
    <div class="max-w-7xl mx-auto">

      <div v-if="loading" class="text-center py-10 text-blue-700 font-medium">
        Loading products...
      </div>

      <div v-else-if="error" class="text-center py-10 text-red-500">
        {{ error }}
      </div>

      <div v-else-if="products.length === 0" class="text-center py-10 text-gray-500">
        No products found.
      </div>

      <div 
        v-else 
        class="grid gap-4 grid-cols-3"
      >
        <div
          v-for="item in products"
          :key="item.id"
          class="bg-white rounded-xl border border-blue-500 overflow-hidden flex flex-col"
        >
          <img 
            :src="item.image" 
            :alt="item.title"
            class="h-32 w-full object-contain p-3"
          />

          <div class="p-3 flex flex-col flex-1">
            <h2 class="text-sm font-semibold text-gray-800 mb-1 line-clamp-2">
              {{ item.title }}
            </h2>

            <p class="text-xs text-gray-600 line-clamp-2">
              {{ item.description }}
            </p>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Reactive state
const products = ref([])
const loading = ref(true)
const error = ref(null)

/**
 * Fetch products from the API
 * I am using the native fetch() here so it runs without needing extra config files,
 * but you can swap this back to your 'api.get' if your config is ready.
 */
const fetchProducts = async () => {
  try {
    loading.value = true
    const response = await fetch('https://fakestoreapi.com/products')
    
    if (!response.ok) {
      throw new Error('Failed to fetch products')
    }
    
    const data = await response.json()
    products.value = data
  } catch (err) {
    error.value = "Error loading data. Please try again later."
    console.error("API Error:", err)
  } finally {
    loading.value = false
  }
}

// Run on component mount
onMounted(() => {
  fetchProducts()
})
</script>

<style>
/* Optional: Line clamp utility in case your Tailwind config 
  doesn't have the plugin enabled 
*/
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;  
  overflow: hidden;
}
</style>