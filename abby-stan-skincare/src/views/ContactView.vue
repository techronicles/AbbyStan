<template>
  <div class="section-padding">
    <div class="max-w-6xl mx-auto">
      <!-- Page Header -->
      <div class="text-center mb-12">
        <h1 class="font-serif text-4xl md:text-5xl text-dark-nude mb-4">
          Get in Touch
        </h1>
        <p class="text-lg text-text-gray">
          We'd love to hear from you! Reach out for product advice, collaborations, or just to say hi.
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
        <!-- Contact Methods -->
        <div>
          <h2 class="font-serif text-2xl text-dark-nude mb-8">
            Connect With Us
          </h2>
          
          <!-- WhatsApp -->
          <div class="mb-8">
            <div class="flex items-center space-x-4 mb-4">
              <div class="w-12 h-12 bg-green-500 rounded-full flex items-center justify-center">
                <span class="text-white text-xl">💬</span>
              </div>
              <div>
                <h3 class="font-semibold text-dark-nude">WhatsApp</h3>
                <p class="text-text-gray">Fastest response</p>
              </div>
            </div>
            <a 
              href="https://wa.me/0782740794"
              target="_blank"
              class="btn-primary w-full"
            >
              Chat Now on WhatsApp
            </a>
          </div>

          <!-- Instagram -->
          <div class="mb-8">
            <div class="flex items-center space-x-4 mb-4">
              <div class="w-12 h-12 bg-pink-500 rounded-full flex items-center justify-center">
                <span class="text-white text-xl">📱</span>
              </div>
              <div>
                <h3 class="font-semibold text-dark-nude">Instagram</h3>
                <p class="text-text-gray">Daily skincare tips & updates</p>
              </div>
            </div>
            <a 
              href="https://instagram.com/abigaelstanfordchijenga"
              target="_blank"
              class="btn-secondary w-full"
            >
              Follow @abbystan
            </a>
          </div>

          <!-- Email -->
          <!--<div>
            <div class="flex items-center space-x-4 mb-4">
              <div class="w-12 h-12 bg-dark-nude rounded-full flex items-center justify-center">
                <span class="text-white text-xl">✉️</span>
              </div>
              <div>
                <h3 class="font-semibold text-dark-nude">Email</h3>
                <p class="text-text-gray">hello@abbystans.com</p>
              </div>
            </div>
          </div>-->
        </div>

        <!-- Contact Form -->
        <div class="bg-white p-8 rounded-2xl shadow-lg">
          <h2 class="font-serif text-2xl text-dark-nude mb-6">
            Send a Message
          </h2>
          
          <form @submit.prevent="submitForm" class="space-y-6">
            <!-- Name -->
            <div>
              <label for="name" class="block text-text-gray mb-2 font-medium">
                Your Name
              </label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                required
                class="w-full px-4 py-3 border border-soft-pink rounded-lg focus:outline-none focus:ring-2 focus:ring-dark-nude focus:border-transparent transition-all duration-300"
                placeholder="Enter your name"
              />
            </div>

            <!-- Email -->
            <div>
              <label for="email" class="block text-text-gray mb-2 font-medium">
                Email Address
              </label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                required
                class="w-full px-4 py-3 border border-soft-pink rounded-lg focus:outline-none focus:ring-2 focus:ring-dark-nude focus:border-transparent transition-all duration-300"
                placeholder="Enter your email"
              />
            </div>

            <!-- Message -->
            <div>
              <label for="message" class="block text-text-gray mb-2 font-medium">
                Your Message
              </label>
              <textarea
                id="message"
                v-model="form.message"
                required
                rows="5"
                class="w-full px-4 py-3 border border-soft-pink rounded-lg focus:outline-none focus:ring-2 focus:ring-dark-nude focus:border-transparent transition-all duration-300 resize-none"
                placeholder="Tell us what's on your mind..."
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button
              type="submit"
              :disabled="isSubmitting"
              class="btn-primary w-full disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {{ isSubmitting ? 'Sending...' : 'Send Message' }}
            </button>

            <!-- Success Message -->
            <div 
              v-if="showSuccess"
              class="p-4 bg-green-50 text-green-700 rounded-lg border border-green-200"
            >
              <p class="font-medium">Message sent successfully!</p>
              <p class="text-sm mt-1">We'll get back to you within 24 hours.</p>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const isSubmitting = ref(false)
const showSuccess = ref(false)

const submitForm = () => {
  isSubmitting.value = true
  
  // Simulate API call
  setTimeout(() => {
    console.log('Form submitted:', form.value)
    
    // Reset form
    form.value = { name: '', email: '', message: '' }
    isSubmitting.value = false
    showSuccess.value = true
    
    // Hide success message after 5 seconds
    setTimeout(() => {
      showSuccess.value = false
    }, 5000)
  }, 1500)
}
</script>