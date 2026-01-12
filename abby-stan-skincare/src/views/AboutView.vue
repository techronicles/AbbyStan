<template>
  <div>
    <!-- Hero Section -->
    <section class="section-padding bg-gradient-to-b from-soft-pink to-cream">
      <div class="max-w-6xl mx-auto text-center">
        <h1 class="font-serif text-4xl md:text-6xl text-dark-nude mb-6">
          Our Story
        </h1>
        
      </div>
      <div class="max-w-4xl mx-auto">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Story Content -->
          <div>
            <h2 class="font-serif text-3xl text-dark-nude mb-6">
              Born from Passion
            </h2>
            <div class="space-y-4 text-text-gray">
              <p>
                AbbyStans Skincare ilianza mwaka 2014 wakati mwanzilishi Madam Abigail Stanford 
                alipokosa bidhaa za ngozi zilizofaa kwa ngozi yake (sensitive skin).
                Akiwa amechoshwa na bidhaa zilizojaa kemikali kali, alianza kufanya utafiti wa fomula zake mwenyewe nyumbani kwake.
                Baada ya siku na miezi kadhaa ya majaribio, hatimaye alipata bidhaa bora zilizomfaa yeye na familia yake.
                </p>

              <p>Kilichoanza kama harakati binafsi kiligeuka kuwa msaada kwa jamii yake inayomzunguka. Marafiki, familia, 
                na kisha watu mbalimbali walianza kuomba bidhaa zake. Uhitaji uliongezeka kwa kasi, na ndipo AbbyStan-SkinCare ikazaliwa!
              </p>

              <p>Leo hii, bado sisi ni timu ndogo lakini iliyowafakia mamia nchini na shauku ya kusambaza bidhaa safi na bora za ngozi ambazo zinafanya kazi kweli.
                 Kila bidhaa hufanyiwa majaribio, hupendwa, na kuidhinishwa na watu halisi kabla ya kukufikia wewe.
              </p>
            </div>
          </div>

          <!-- Visual Element -->
          <div class="relative">
            <div class="w-64 h-64 bg-nude rounded-full mx-auto"></div>
            <div class="absolute -top-4 -right-4 w-32 h-32 bg-soft-pink rounded-full"></div>
            <div class="absolute -bottom-6 -left-6 w-40 h-40 bg-dark-nude/10 rounded-full"></div>
          </div>
        </div>
      </div>
    </section>

     <!-- Photo Gallery Section -->
    <section class="section-padding bg-soft-pink">
      <div class="max-w-6xl mx-auto">
        <h2 class="font-serif text-3xl text-dark-nude text-center mb-12">
          <!-- Hapa tutakuja kutia heading -->
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <!-- Photo 1 -->
          <div class="bg-white rounded-2xl overflow-hidden card-hover">
            <img 
              src="/src/images/image1.jpg" 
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
              src="/src/images/image4.jpg" 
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
              src="/src/images/image3.jpg" 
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
              src="/src/images/image2.jpg" 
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

    <!-- Values Section -->
    <section class="section-padding bg-white">
      <div class="max-w-6xl mx-auto">
        <h2 class="font-serif text-3xl text-dark-nude text-center mb-12">
          Our Values
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div 
            v-for="value in values" 
            :key="value.id"
            class="text-center p-8 rounded-2xl bg-cream card-hover"
          >
            <div class="w-16 h-16 bg-dark-nude rounded-full flex items-center justify-center mx-auto mb-6">
              <span class="text-2xl text-white">{{ value.icon }}</span>
            </div>
            <h3 class="font-serif text-xl font-semibold text-dark-nude mb-4">
              {{ value.title }}
            </h3>
            <p class="text-text-gray">
              {{ value.description }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Mission Section -->
    <section class="section-padding bg-soft-pink">
      <div class="max-w-4xl mx-auto text-center">
        <div class="w-20 h-20 bg-white rounded-full flex items-center justify-center mx-auto mb-8">
          <span class="text-3xl text-dark-nude">💖</span>
        </div>
        <h2 class="font-serif text-3xl text-dark-nude mb-6">
          Our Mission
        </h2>
        <p class="text-xl text-text-gray mb-8">
          To empower everyone to feel confident in their own skin by providing clean, 
          effective skincare that celebrates natural beauty.
        </p>
        <router-link to="/contact" class="btn-primary">
          Join Our Community
        </router-link>
      </div>
    </section>
  </div>
</template>

<script setup>
const values = [
  {
    id: 1,
    icon: '🌿',
    title: 'Clean Ingredients',
    description: 'Only natural, safe, and effective ingredients. No harsh chemicals, parabens, or sulfates.'
  },
  {
    id: 2,
    icon: '🐰',
    title: 'Cruelty-Free',
    description: 'We never test on animals. All our products are vegan and ethically sourced.'
  },
  {
    id: 3,
    icon: '✨',
    title: 'Visible Results',
    description: 'We formulate for real results. Your satisfaction is our measure of success.'
  }
]
</script>