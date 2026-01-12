<template>
  <div class="bg-white rounded-2xl overflow-hidden card-hover">
    <!-- Product Image -->
    <div class="h-64 bg-soft-pink relative overflow-hidden">
      <div class="absolute inset-0 flex items-center justify-center">
        <div class="w-48 h-48 bg-nude rounded-full opacity-20"></div>
      </div>
      <span class="absolute top-4 right-4 bg-white/80 backdrop-blur-sm px-3 py-1 rounded-full text-sm font-medium text-dark-nude">
        {{ product.category }}
      </span>
    </div>

    <!-- Product Info -->
    <div class="p-6">
      <h3 class="font-serif text-xl font-semibold text-dark-nude mb-2">
        {{ product.name }}
      </h3>
      <p class="text-text-gray mb-4 text-sm">
        {{ product.description }}
      </p>
      
      <!-- Price and Button -->
      <div class="flex items-center justify-between">
        <span class="font-serif text-2xl font-bold text-dark-nude">
          ${{ product.price }}
        </span>
        <button 
          @click="orderViaWhatsApp"
          class="btn-secondary text-sm"
        >
          Order via WhatsApp
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const orderViaWhatsApp = () => {
  const message = `Hi! I'd like to order: ${props.product.name}`;
  const phoneNumber = '1234567890'; // Replace with actual number
  const url = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(message)}`;
  window.open(url, '_blank');
}
</script>