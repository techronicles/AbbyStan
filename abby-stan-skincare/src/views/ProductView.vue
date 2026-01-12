<template>
  <div class="section-padding">
    <div class="max-w-7xl mx-auto">
      <!-- Page Header -->
      <div class="text-center mb-12">
        <h1 class="font-serif text-4xl md:text-5xl text-dark-nude mb-4">
          Our Skincare Collection
        </h1>
        <p class="text-lg text-text-gray max-w-3xl mx-auto">
          Each product is crafted with care using natural, effective ingredients for visible results.
        </p>
      </div>

      <!-- Filter Categories -->
      <div class="flex flex-wrap justify-center gap-4 mb-12">
        <button 
          v-for="category in categories" 
          :key="category"
          @click="activeCategory = category"
          :class="[
            'px-6 py-2 rounded-full transition-all duration-300',
            activeCategory === category 
              ? 'bg-dark-nude text-white' 
              : 'bg-soft-pink text-dark-nude hover:bg-nude'
          ]"
        >
          {{ category }}
        </button>
      </div>

      <!-- Products Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <ProductCard 
          v-for="product in filteredProducts" 
          :key="product.id"
          :product="product"
        />
      </div>

      <!-- Empty State -->
      <div 
        v-if="filteredProducts.length === 0"
        class="text-center py-12"
      >
        <div class="w-24 h-24 bg-soft-pink rounded-full flex items-center justify-center mx-auto mb-6">
          <span class="text-3xl">✨</span>
        </div>
        <h3 class="font-serif text-2xl text-dark-nude mb-2">Coming Soon!</h3>
        <p class="text-text-gray">More products in this category are on their way.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import ProductCard from '@/components/shared/ProductCard.vue'

const activeCategory = ref('All')

const categories = ['All', 'Cleanser', 'Serum', 'Moisturizer', 'Mask', 'Toner']

const products = [
  {
    id: 1,
    name: 'Radiance Glow Serum',
    description: 'Vitamin C enriched serum for bright, even-toned skin',
    price: '42.99',
    category: 'Serum'
  },
  {
    id: 2,
    name: 'Hydrating Cream',
    description: '24-hour moisture lock with hyaluronic acid',
    price: '36.50',
    category: 'Moisturizer'
  },
  {
    id: 3,
    name: 'Gentle Cleanser',
    description: 'pH-balanced cleanser for all skin types',
    price: '28.75',
    category: 'Cleanser'
  },
  {
    id: 4,
    name: 'Clay Detox Mask',
    description: 'Deep cleansing mask for pores and impurities',
    price: '32.99',
    category: 'Mask'
  },
  {
    id: 5,
    name: 'Soothing Toner',
    description: 'Calms and balances skin after cleansing',
    price: '26.50',
    category: 'Toner'
  },
  {
    id: 6,
    name: 'Night Repair Cream',
    description: 'Overnight renewal for glowing morning skin',
    price: '45.00',
    category: 'Moisturizer'
  }
]

const filteredProducts = computed(() => {
  if (activeCategory.value === 'All') {
    return products
  }
  return products.filter(product => product.category === activeCategory.value)
})
</script>