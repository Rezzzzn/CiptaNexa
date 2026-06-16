<script setup>
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Services from './components/Services.vue'
import Portfolio from './components/Portfolio.vue'
import Process from './components/Process.vue'
import Testimonials from './components/Testimonials.vue'
import Cta from './components/Cta.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="min-h-screen bg-black text-white font-sans selection:bg-white/20 selection:text-white">
    <Navbar />
    
    <main>
      <Hero />
      <Services />
      <Portfolio />
      <Process />
      <Testimonials />
      <Cta />
    </main>

    <Footer />
  </div>
</template>

<style>
/* Smooth scrolling global untuk seluruh halaman */
html {
  scroll-behavior: smooth;
}
</style>
