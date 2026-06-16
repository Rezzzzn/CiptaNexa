<script setup>
const services = [
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><rect x="3" y="3" width="18" height="18" rx="3"/><path d="M3 9h18M9 21V9"/></svg>`,
    title: 'Company Profile',
    desc: 'Tampilkan identitas bisnis Anda secara profesional. Kami membangun website company profile yang elegan dan meyakinkan untuk membangun kepercayaan calon pelanggan.',
    tags: ['Desain Kustom', 'Responsive', 'SEO Ready'],
  },
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg>`,
    title: 'Toko Online (E-Commerce)',
    desc: 'Jual produk Anda 24 jam penuh. Sistem pembayaran terintegrasi, manajemen stok, dan dashboard admin yang mudah digunakan — semua sudah termasuk.',
    tags: ['Payment Gateway', 'Dashboard Admin', 'Mobile-First'],
  },
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10,9 9,9 8,9"/></svg>`,
    title: 'Landing Page',
    desc: 'Konversi pengunjung menjadi prospek. Landing page kami dirancang secara strategis dengan copywriting persuasif, CTA yang kuat, dan loading super cepat.',
    tags: ['High Conversion', 'A/B Testing', 'Fast Load'],
  },
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z"/></svg>`,
    title: 'Web Aplikasi (SaaS)',
    desc: 'Butuh platform yang lebih kompleks? Kami membangun web aplikasi full-stack dengan fitur autentikasi, database, dan API yang scalable untuk kebutuhan bisnis Anda.',
    tags: ['Full-Stack', 'API Integration', 'Scalable'],
  },
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>`,
    title: 'Optimasi & Maintenance',
    desc: 'Website Anda lambat atau perlu diperbarui? Kami mengoptimasi performa, memperbaiki bug, dan menjaga website Anda tetap berjalan lancar setiap saat.',
    tags: ['Speed Boost', 'Security', 'Monthly Report'],
  },
  {
    icon: `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>`,
    title: 'SEO & Digital Marketing',
    desc: 'Website yang tidak ditemukan di Google sama saja tidak ada. Kami mengoptimasi website Anda agar tampil di halaman pertama pencarian untuk kata kunci target Anda.',
    tags: ['On-Page SEO', 'Google Analytics', 'Ranking'],
  },
]
</script>

<template>
  <section id="layanan" class="py-24 relative overflow-hidden bg-neutral-950 text-white">
    <!-- Subtle background light -->
    <div class="glow-orb w-80 h-80 bg-neutral-800/10 top-0 right-1/4"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-neutral-900 border border-neutral-800 shadow-sm text-neutral-300">Layanan Kami</span>
        <h2 class="text-4xl sm:text-5xl font-black text-white tracking-tight mb-4">
          Solusi Digital<br />
          <span class="gradient-text">Sesuai Kebutuhan</span>
        </h2>
        <p class="text-neutral-400 text-lg max-w-xl mx-auto">
          Dari landing page sederhana hingga web aplikasi kompleks — kami siap membantu bisnis Anda bertumbuh di dunia digital.
        </p>
      </div>

      <!-- Services grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="(svc, i) in services"
          :key="svc.title"
          :id="`service-${i+1}`"
          class="glass-card glass-card-hover rounded-2xl p-8 cursor-default bg-neutral-900/30 border border-neutral-900"
        >
          <!-- Icon - Solid white block with black icon -->
          <div class="w-12 h-12 rounded-xl flex items-center justify-center mb-6 text-black bg-white shadow-md">
            <span v-html="svc.icon" class="flex items-center justify-center"></span>
          </div>

          <h3 class="text-xl font-bold text-white mb-3">{{ svc.title }}</h3>
          <p class="text-neutral-400 text-sm leading-relaxed mb-6">{{ svc.desc }}</p>

          <!-- Tags -->
          <div class="flex flex-wrap gap-2">
            <span
              v-for="tag in svc.tags"
              :key="tag"
              class="text-xs font-semibold px-3 py-1.5 rounded-full text-neutral-300 border border-neutral-800 bg-neutral-900/60"
            >
              {{ tag }}
            </span>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
