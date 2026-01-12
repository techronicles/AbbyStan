<template>
  <div>
    <!-- Hero Section -->
    <section class="section-padding">
      <div class="max-w-4xl mx-auto text-center">
        <h1 class="font-serif text-4xl md:text-6xl lg:text-7xl text-dark-nude mb-6 leading-tight">
          Afya ya ngozi sio bahati, ni matunzo sahihi!
        </h1>
        <p class="text-lg md:text-xl text-text-gray mb-8 max-w-2xl mx-auto">
          AbbyStan-SkinCare ndio sehemu sahihi na suluhisho kwa matatizo ya ngozi na 
          namna bora ya utunzaji wa ngozi kwa kutumia virutubisho, mafuta, sabuni maalum, na 
          ushauri sahihi kuhusu ngozi yako.
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <router-link to="/products" class="btn-primary">
            Shop Products
          </router-link>
          <router-link to="/about" class="btn-secondary">
            Our Story
          </router-link>
        </div>
      </div>
    </section>

    <!-- Featured Products -->
    <section class="section-padding bg-white">
      <div class="max-w-7xl mx-auto">
        <h2 class="font-serif text-3xl md:text-4xl text-dark-nude text-center mb-12">
          Bestsellers
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <ProductCard 
            v-for="product in featuredProducts" 
            :key="product.id"
            :product="product"
          />
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="section-padding bg-soft-pink">
      <div class="max-w-6xl mx-auto">
        <h2 class="font-serif text-3xl text-dark-nude text-center mb-12">
          Testimonials
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <!-- Photo 1 -->
          <div class="bg-white rounded-2xl overflow-hidden card-hover">
            <img 
              src="/src/images/photo2.jpg" 
              alt="Our humble beginnings" 
              class="h-74 w-full object-cover"
            />
            <!--<div class="p-4 text-center">
              <p class="text-text-gray text-sm"> skin Gl</p>
            </div>-->
          </div>
          
          <!-- Photo 2 -->
          <div class="bg-white rounded-2xl overflow-hidden card-hover">
            <img 
              src="/src/images/photo4.jpg" 
              alt="Product development" 
              class="h-74 w-full object-cover"
            />
           <!-- <div class="p-4 text-center">
              <p class="text-text-gray text-sm">Product development</p>
            </div>-->
          </div>
          
          <!-- Photo 3 -->
          <div class="bg-white rounded-2xl overflow-hidden card-hover">
            <img 
              src="/src/images/photo5.jpg" 
              alt="Happy customers" 
              class="h-74 w-full object-cover"
            />
            <!--<div class="p-4 text-center">
              <p class="text-text-gray text-sm">Happy customers</p>
            </div>-->
          </div>
          
          <!-- Photo 4 -->
          <div class="bg-white rounded-2xl overflow-hidden card-hover">
            <img 
              src="/src/images/photo7.jpg" 
              alt="Team growth" 
              class="h-74 w-full object-cover"
            />
            <!--<div class="p-4 text-center">
              <p class="text-text-gray text-sm">Team growth</p>
            </div>-->
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="section-padding">
      <div class="max-w-4xl mx-auto text-center bg-gradient-to-r from-soft-pink to-nude rounded-3xl p-8 md:p-12">
        <h2 class="font-serif text-3xl md:text-4xl text-white mb-6">
          Ready to Start Your Skincare Journey?
        </h2>
        <p class="text-white/90 mb-8 text-lg">
          Join thousands of satisfied customers who have found their perfect skincare routine.
        </p>
        <router-link to="/contact" class="btn-primary bg-white text-dark-nude hover:bg-cream">
          Get Personalized Advice
        </router-link>
      </div>
    </section>
  </div>
</template>

<script setup>
import ProductCard from '@/components/shared/ProductCard.vue'

const featuredProducts = [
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
  }
]

const testimonials = [
  {
    id: 1,
    name: 'Sarah Johnson',
    initials: 'SJ',
    role: 'Customer for 2 years',
    content: 'My skin has never looked better! The Radiance Serum is a game-changer.'
  },
  {
    id: 2,
    name: 'Maya Patel',
    initials: 'MP',
    role: 'Beauty Blogger',
    content: 'Finally found skincare that actually works for my sensitive skin. Love it!'
  },
  {
    id: 3,
    name: 'Emma Wilson',
    initials: 'EW',
    role: 'Wellness Coach',
    content: 'Clean ingredients and amazing results. My go-to skincare brand!'
  }
]
</script>