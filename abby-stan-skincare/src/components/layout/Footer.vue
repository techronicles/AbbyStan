<template>
  <footer class="bg-soft-pink mt-auto">
    <div class="section-padding">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- Brand Column -->
        <div>
          <div class="flex items-center space-x-2 mb-4">
              <router-link to="/" class="flex items-center space-x-2">
                <!-- Replace with your logo -->
                <img src="/src/assets/images/logo.png" alt="AbbyStans Logo" class="w-10 h-10">
                <!-- Change brand name -->
            <span class="font-serif text-2xl font-bold">
                <span class="text-[#DC4D01]">Abby</span><span class="text-[#A2006D]">Stan</span>
                </span>
            </router-link>

            
          </div>
          <p class="text-text-gray mb-4">
            Premium skincare for your natural glow. Vegan, cruelty-free, and made with love.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="font-serif text-lg font-semibold text-dark-nude mb-4">Quick Links</h3>
          <ul class="space-y-2">
            <li v-for="link in quickLinks" :key="link.path">
              <router-link 
                :to="link.path" 
                class="text-text-gray hover:text-dark-nude transition-colors duration-300"
              >
                {{ link.label }}
              </router-link>
            </li>
          </ul>
        </div>

        <!-- Contact Info -->
        <div>
          <h3 class="font-serif text-lg font-semibold text-dark-nude mb-4">Connect With Us</h3>
          <div class="space-y-3">
            <a 
              href="https://wa.me/0782740794" 
              target="_blank"
              class="flex items-center space-x-3 text-text-gray hover:text-dark-nude transition-colors duration-300"
            >
              <div class="w-10 h-10 bg-dark-nude rounded-full flex items-center justify-center">
                <span class="text-white">💬</span>
              </div>
              <span>Chat on WhatsApp</span>
            </a>
            <a 
              href="https://instagram.com/abigaelstanfordchijenga" 
              target="_blank"
              class="flex items-center space-x-3 text-text-gray hover:text-dark-nude transition-colors duration-300"
            >
              <div class="w-10 h-10 bg-dark-nude rounded-full flex items-center justify-center">
                <span class="text-white">📱</span>
              </div>
              <span>@abbyStan</span>
            </a>
          </div>
        </div>
      </div>

      <!-- Copyright -->
      <div class="border-t border-dark-nude/20 mt-8 pt-8 text-center text-text-gray">
        <p>&copy; {{ new Date().getFullYear() }} AbbyStan-Skincare. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
const quickLinks = [
  { path: '/', label: 'Home' },
  { path: '/products', label: 'Shop All' },
  { path: '/about', label: 'Our Story' },
  { path: '/contact', label: 'Get in Touch' }
]
</script>