<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

const navLinks = [
  { label: 'Layanan', href: '#layanan' },
  { label: 'Portofolio', href: '#portofolio' },
  { label: 'Proses', href: '#proses' },
  { label: 'Testimoni', href: '#testimoni' },
]

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}
</script>

<template>
  <header
    :class="[
      'fixed top-0 left-0 right-0 z-50 transition-all duration-300',
      isScrolled
        ? 'bg-white/80 backdrop-blur-xl border-b border-slate-200/60 shadow-sm shadow-slate-200/50'
        : 'bg-transparent'
    ]"
  >
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-18 py-4">
        <!-- Logo -->
        <a href="#" class="flex items-center gap-2.5 group no-underline">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-violet-500 to-violet-700 flex items-center justify-center shadow-md shadow-violet-500/20 group-hover:shadow-violet-500/40 transition-all duration-300">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
              <path d="M12 2L2 7l10 5 10-5-10-5z" fill="white" opacity="0.9"/>
              <path d="M2 17l10 5 10-5M2 12l10 5 10-5" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
            </svg>
          </div>
          <span class="text-lg font-bold text-slate-900 tracking-tight">
            Cipta<span class="gradient-text">Nexa</span>
          </span>
        </a>

        <!-- Desktop nav -->
        <ul class="hidden md:flex items-center gap-1 list-none m-0 p-0">
          <li v-for="link in navLinks" :key="link.href">
            <a
              :href="link.href"
              class="px-4 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-100 transition-all duration-200 no-underline block"
            >
              {{ link.label }}
            </a>
          </li>
        </ul>

        <!-- CTA Desktop -->
        <div class="hidden md:flex items-center gap-3">
          <a href="#kontak" class="btn-primary text-sm py-2.5 px-5">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M8 12h8M12 8l4 4-4 4"/>
            </svg>
            Hubungi Kami
          </a>
        </div>

        <!-- Mobile hamburger -->
        <button
          id="mobile-menu-btn"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          class="md:hidden flex flex-col gap-1.5 p-2 rounded-lg hover:bg-slate-100 transition-colors cursor-pointer bg-transparent border-0"
          aria-label="Toggle menu"
        >
          <span :class="['block w-6 h-0.5 bg-slate-800 transition-all duration-300', isMobileMenuOpen ? 'rotate-45 translate-y-2' : '']"></span>
          <span :class="['block w-6 h-0.5 bg-slate-800 transition-all duration-300', isMobileMenuOpen ? 'opacity-0' : '']"></span>
          <span :class="['block w-6 h-0.5 bg-slate-800 transition-all duration-300', isMobileMenuOpen ? '-rotate-45 -translate-y-2' : '']"></span>
        </button>
      </div>

      <!-- Mobile menu -->
      <div
        :class="[
          'md:hidden overflow-hidden transition-all duration-300 bg-white shadow-lg border-t border-slate-100 absolute left-0 right-0 top-full',
          isMobileMenuOpen ? 'max-h-80 opacity-100 pb-4' : 'max-h-0 opacity-0 border-transparent'
        ]"
      >
        <ul class="flex flex-col gap-1 list-none m-0 p-4">
          <li v-for="link in navLinks" :key="link.href">
            <a
              :href="link.href"
              @click="closeMobileMenu"
              class="block px-4 py-3 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-50 transition-all duration-200 no-underline"
            >
              {{ link.label }}
            </a>
          </li>
          <li class="mt-2">
            <a href="#kontak" @click="closeMobileMenu" class="btn-primary text-sm w-full justify-center">
              Hubungi Kami
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>
</template>
