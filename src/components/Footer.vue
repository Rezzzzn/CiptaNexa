<script setup>
const currentYear = new Date().getFullYear()

const footerLinks = [
  {
    title: 'Layanan',
    links: [
      { name: 'Company Profile', href: '#' },
      { name: 'Toko Online', href: '#' },
      { name: 'Landing Page', href: '#' },
      { name: 'Web Aplikasi', href: '#' },
      { name: 'SEO & Optimasi', href: '#' },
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
  <footer class="bg-white border-t border-slate-200 pt-16 pb-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Top Section -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-12 mb-16">
        
        <!-- Brand & Info -->
        <div class="lg:col-span-2">
          <a href="#" class="flex items-center gap-2.5 group no-underline mb-6 inline-flex">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-violet-500 to-violet-700 flex items-center justify-center shadow-md shadow-violet-500/20 group-hover:shadow-violet-500/40 transition-all duration-300">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
                <path d="M12 2L2 7l10 5 10-5-10-5z" fill="white" opacity="0.9"/>
                <path d="M2 17l10 5 10-5M2 12l10 5 10-5" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" fill="none"/>
              </svg>
            </div>
            <span class="text-xl font-bold text-slate-900 tracking-tight">
              Cipta<span class="gradient-text">Nexa</span>
            </span>
          </a>
          <p class="text-slate-600 text-sm leading-relaxed mb-6 max-w-sm">
            Partner teknologi terpercaya untuk membangun kehadiran digital bisnis Anda. Kami merancang, mengembangkan, dan mengoptimasi website yang mendatangkan hasil.
          </p>
          
          <!-- Social Icons -->
          <div class="flex items-center gap-4">
            <a href="#" class="w-10 h-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 hover:text-white hover:bg-violet-600 transition-all">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/></svg>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 hover:text-white hover:bg-violet-600 transition-all">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
            </a>
            <a href="#" class="w-10 h-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 hover:text-white hover:bg-violet-600 transition-all">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
            </a>
          </div>
        </div>

        <!-- Links -->
        <div v-for="section in footerLinks" :key="section.title">
          <h4 class="text-slate-900 font-bold mb-4">{{ section.title }}</h4>
          <ul class="flex flex-col gap-3 list-none p-0 m-0">
            <li v-for="link in section.links" :key="link.name">
              <a :href="link.href" class="text-slate-600 text-sm hover:text-violet-600 transition-colors no-underline font-medium">
                {{ link.name }}
              </a>
            </li>
          </ul>
        </div>
        
      </div>

      <!-- Bottom Section -->
      <div class="border-t border-slate-200 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-slate-500 text-sm">
          &copy; {{ currentYear }} CiptaNexa. All rights reserved.
        </p>
        <p class="text-slate-500 text-sm flex items-center gap-1">
          Dibuat dengan 
          <svg width="14" height="14" viewBox="0 0 24 24" fill="#ef4444" stroke="transparent">
            <path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/>
          </svg>
          di Indonesia
        </p>
      </div>

    </div>
  </footer>
</template>
