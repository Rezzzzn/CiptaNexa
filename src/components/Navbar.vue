<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const activeSection = ref('')
const isScrolled = ref(false)

const navLinks = [
  { label: 'Layanan', href: '#layanan', icon: 'M4 6h16M4 12h16M4 18h16' },
  { label: 'Portofolio', href: '#portofolio', icon: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10' },
  { label: 'Proses', href: '#proses', icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4' },
  { label: 'Testimoni', href: '#testimoni', icon: 'M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z' },
  { label: 'Kontak', href: '#kontak', icon: 'M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 00-2 2z' }
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
  
  // Track active section based on scroll position
  const scrollPosition = window.scrollY + window.innerHeight / 3
  
  for (const link of navLinks) {
    const el = document.querySelector(link.href)
    if (el) {
      const top = el.offsetTop
      const height = el.offsetHeight
      if (scrollPosition >= top && scrollPosition < top + height) {
        activeSection.value = link.href
      }
    }
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  // Call once on mount to set active section
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <!-- Minimal Top Header for Brand identity & quick contact button -->
  <header
    :class="[
      'fixed top-0 left-0 right-0 z-40 transition-all duration-500 px-4 sm:px-6 lg:px-8',
      isScrolled ? 'bg-black/60 backdrop-blur-md border-b border-neutral-900 py-3' : 'bg-transparent py-5'
    ]"
  >
    <div class="max-w-7xl mx-auto flex items-center justify-between">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2 group no-underline">
        <div class="w-8 h-8 rounded-lg bg-white text-black flex items-center justify-center overflow-hidden transition-transform duration-300 group-hover:scale-105">
          <img src="../assets/logo.jpeg" alt="CiptaNexa Logo" class="w-full h-full object-cover" />
        </div>
        <span class="text-base font-bold text-white tracking-tight">
          Cipta<span class="text-neutral-400">Nexa</span>
        </span>
      </a>

      <!-- Simple CTA -->
      <a href="#kontak" class="text-xs font-semibold px-4 py-2 rounded-full border border-neutral-800 text-white hover:bg-white hover:text-black transition-all duration-300">
        Mulai Project
      </a>
    </div>
  </header>

  <!-- Floating Bottom Bar Dock -->
  <nav class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 w-[92%] sm:w-auto max-w-lg">
    <div class="glass-card bg-neutral-950/80 backdrop-blur-xl border border-neutral-800/80 px-4 py-2 sm:px-6 sm:py-2.5 rounded-full shadow-[0_20px_50px_rgba(0,0,0,0.8)] flex items-center justify-around sm:justify-center gap-1 sm:gap-4">
      <a
        v-for="link in navLinks"
        :key="link.href"
        :href="link.href"
        :class="[
          'relative flex flex-col sm:flex-row items-center gap-1 sm:gap-2 px-3 py-1.5 sm:px-4 sm:py-2 rounded-full text-[10px] sm:text-xs font-semibold transition-all duration-350 no-underline',
          activeSection === link.href
            ? 'text-black bg-white scale-105 shadow-lg shadow-white/10'
            : 'text-neutral-400 hover:text-white hover:bg-neutral-900/60'
        ]"
      >
        <!-- Icon (Visible on mobile/tablet) -->
        <svg 
          width="14" 
          height="14" 
          viewBox="0 0 24 24" 
          fill="none" 
          stroke="currentColor" 
          stroke-width="2.2" 
          stroke-linecap="round" 
          stroke-linejoin="round"
          class="sm:hidden"
        >
          <path :d="link.icon" v-if="link.icon.startsWith('M')"></path>
        </svg>
        
        <!-- Label (Always visible or desktop only, let's keep it visible on both for clear usability) -->
        <span>{{ link.label }}</span>
      </a>
    </div>
  </nav>
</template>
