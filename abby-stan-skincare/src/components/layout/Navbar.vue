<template>
  <nav class="sticky top-0 z-50 bg-cream/90 backdrop-blur-sm border-b border-soft-pink">
    <div class="section-padding flex justify-between items-center py-4">
      <!-- Logo -->
      <router-link to="/" class="flex items-center space-x-2">
        <!-- Replace with your logo -->
        <img src="/src/assets/images/logo.png" alt="AbbyStans Logo" class="w-10 h-10">
        <!-- Change brand name -->
       <span class="font-serif text-2xl font-bold">
        <span class="text-[#DC4D01]">Abby</span><span class="text-[#A2006D]">Stan</span>
        </span>
      </router-link>

      <!-- Desktop Navigation -->
      <div class="hidden md:flex items-center space-x-8">
        <router-link 
          v-for="item in navItems" 
          :key="item.path"
          :to="item.path"
          class="text-text-gray hover:text-dark-nude transition-colors duration-300 font-medium"
          active-class="text-dark-nude font-semibold"
        >
          {{ item.label }}
        </router-link>
        <button class="btn-primary">
          Shop Now
        </button>
      </div>

      <!-- Mobile Menu Button -->
      <button 
        @click="isMobileMenuOpen = !isMobileMenuOpen"
        class="md:hidden text-dark-nude p-2"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path 
            v-if="!isMobileMenuOpen"
            stroke-linecap="round" 
            stroke-linejoin="round" 
            stroke-width="2" 
            d="M4 6h16M4 12h16M4 18h16"
          />
          <path 
            v-if="isMobileMenuOpen"
            stroke-linecap="round" 
            stroke-linejoin="round" 
            stroke-width="2" 
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </div>

    <!-- Mobile Menu -->
    <div 
      v-if="isMobileMenuOpen"
      class="md:hidden bg-cream border-t border-soft-pink"
    >
      <div class="px-4 py-3 space-y-3">
        <router-link 
          v-for="item in navItems" 
          :key="item.path"
          :to="item.path"
          @click="isMobileMenuOpen = false"
          class="block py-2 px-4 text-text-gray hover:text-dark-nude hover:bg-soft-pink rounded-lg transition-colors duration-300"
          active-class="text-dark-nude font-semibold bg-soft-pink"
        >
          {{ item.label }}
        </router-link>
        <button class="btn-primary w-full mt-4">
          Shop Now
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isMobileMenuOpen = ref(false)

const navItems = [
  { path: '/', label: 'Home' },
  { path: '/products', label: 'Products' },
  { path: '/about', label: 'About' },
  { path: '/contact', label: 'Contact' }
]
</script>