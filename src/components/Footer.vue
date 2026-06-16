<script setup>
const currentYear = new Date().getFullYear()

const footerLinks = [
  {
    title: 'Layanan',
    links: [
      { name: 'Company Profile', href: '#layanan' },
      { name: 'Toko Online', href: '#layanan' },
      { name: 'Landing Page', href: '#layanan' },
      { name: 'Web Aplikasi', href: '#layanan' },
      { name: 'SEO & Optimasi', href: '#layanan' },
    ]
  },
  {
    title: 'Perusahaan',
    links: [
      { name: 'Tentang Kami', href: '#' },
      { name: 'Portofolio', href: '#portofolio' },
      { name: 'Cara Kerja', href: '#proses' },
      { name: 'Testimoni', href: '#testimoni' },
      { name: 'Kontak', href: '#kontak' },
    ]
  },
  {
    title: 'Legal',
    links: [
      { name: 'Syarat & Ketentuan', href: '#' },
      { name: 'Kebijakan Privasi', href: '#' },
    ]
  }
]
</script>

<template>
  <footer class="bg-black border-t border-neutral-900 pt-16 pb-24 sm:pb-16 text-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Top Section -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-12 mb-16">
        
        <!-- Brand & Info -->
        <div class="lg:col-span-2">
          <a href="#" class="inline-flex items-center gap-2 group no-underline mb-6">
            <div class="w-8 h-8 rounded-lg bg-white text-black flex items-center justify-center font-black transition-transform duration-300 group-hover:scale-105">
              CN
            </div>
            <span class="text-base font-bold text-white tracking-tight">
              Cipta<span class="text-neutral-450">Nexa</span>
            </span>
          </a>
          <p class="text-neutral-400 text-sm leading-relaxed mb-6 max-w-sm">
            Partner teknologi terpercaya untuk membangun kehadiran digital bisnis Anda. Kami merancang, mengembangkan, dan mengoptimasi website yang mendatangkan hasil.
          </p>
          
          <!-- Social Icons -->
          <div class="flex items-center gap-4">
            <a href="#" class="w-10 h-10 rounded-full bg-neutral-900 border border-neutral-850 flex items-center justify-center text-neutral-400 hover:text-black hover:bg-white transition-all duration-300">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/></svg>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-neutral-900 border border-neutral-850 flex items-center justify-center text-neutral-400 hover:text-black hover:bg-white transition-all duration-300">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-neutral-900 border border-neutral-850 flex items-center justify-center text-neutral-400 hover:text-black hover:bg-white transition-all duration-300">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
            </a>
          </div>
        </div>

        <!-- Links -->
        <div v-for="section in footerLinks" :key="section.title">
          <h4 class="text-white font-bold text-sm tracking-wider uppercase mb-5">{{ section.title }}</h4>
          <ul class="flex flex-col gap-3 list-none p-0 m-0">
            <li v-for="link in section.links" :key="link.name">
              <a :href="link.href" class="text-neutral-400 text-sm hover:text-white transition-colors no-underline font-medium">
                {{ link.name }}
              </a>
            </li>
          </ul>
        </div>
        
      </div>

      <!-- Bottom Section -->
      <div class="border-t border-neutral-900 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-neutral-500 text-xs sm:text-sm">
          &copy; {{ currentYear }} CiptaNexa. All rights reserved.
        </p>
        <p class="text-neutral-500 text-xs sm:text-sm flex items-center gap-1">
          Dibuat dengan 
          <svg width="12" height="12" viewBox="0 0 24 24" fill="#ef4444" stroke="transparent">
            <path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/>
          </svg>
          di Indonesia
        </p>
      </div>

    </div>
  </footer>
</template>
