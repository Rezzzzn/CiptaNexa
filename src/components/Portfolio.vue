<script setup>
const projects = [
  {
    title: 'Warung Makan Pak Budi',
    category: 'Landing Page',
    desc: 'Landing page restoran dengan menu digital, sistem reservasi online, dan integrasi WhatsApp untuk pemesanan.',
    tech: ['Vue.js', 'Tailwind', 'Firebase'],
    color: 'from-orange-400 to-rose-500',
    emoji: '🍜',
  },
  {
    title: 'TokoKu Fashion',
    category: 'E-Commerce',
    desc: 'Platform toko online fashion dengan 500+ produk, payment gateway Midtrans, dan dashboard penjualan real-time.',
    tech: ['Laravel', 'Vue.js', 'Midtrans'],
    color: 'from-pink-400 to-purple-500',
    emoji: '👗',
  },
  {
    title: 'PT Karya Nusantara',
    category: 'Company Profile',
    desc: 'Website company profile untuk perusahaan konstruksi dengan showcase proyek, tim, dan form inquiry terintegrasi CRM.',
    tech: ['Next.js', 'Tailwind', 'Sanity'],
    color: 'from-blue-400 to-cyan-500',
    emoji: '🏗️',
  },
  {
    title: 'KlinikSehat App',
    category: 'Web Aplikasi',
    desc: 'Platform manajemen klinik dengan modul pendaftaran pasien, rekam medis digital, dan laporan dokter.',
    tech: ['React', 'Node.js', 'PostgreSQL'],
    color: 'from-green-400 to-teal-500',
    emoji: '🏥',
  },
  {
    title: 'EduPintar LMS',
    category: 'Web Aplikasi',
    desc: 'Platform belajar online dengan fitur video course, kuis interaktif, sertifikat digital, dan sistem referral.',
    tech: ['Vue.js', 'Laravel', 'MySQL'],
    color: 'from-violet-400 to-indigo-500',
    emoji: '📚',
  },
  {
    title: 'PropertiKu',
    category: 'Landing Page',
    desc: 'Website properti dengan listing rumah, filter pencarian canggih, virtual tour 360°, dan CRM untuk agen.',
    tech: ['Nuxt.js', 'Tailwind', 'Supabase'],
    color: 'from-amber-400 to-orange-500',
    emoji: '🏠',
  },
]
</script>

<template>
  <section id="portofolio" class="py-24 relative overflow-hidden bg-white">
    <div class="glow-orb w-80 h-80 bg-cyan-200/40 bottom-0 left-0"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-slate-50 border-slate-200 shadow-sm">Portofolio</span>
        <h2 class="text-4xl sm:text-5xl font-black text-slate-900 tracking-tight mb-4">
          Hasil Karya<br />
          <span class="gradient-text">yang Kami Banggakan</span>
        </h2>
        <p class="text-slate-600 text-lg max-w-xl mx-auto">
          Setiap project adalah bukti komitmen kami terhadap kualitas dan kepuasan klien.
        </p>
      </div>

      <!-- Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="(proj, i) in projects"
          :key="proj.title"
          :id="`project-${i+1}`"
          class="glass-card glass-card-hover rounded-2xl overflow-hidden group cursor-default border border-slate-200"
        >
          <!-- Thumbnail -->
          <div :class="['h-44 bg-gradient-to-br flex items-center justify-center text-6xl relative overflow-hidden', proj.color]">
            <div class="absolute inset-0 opacity-20" style="background: repeating-linear-gradient(45deg, rgba(255,255,255,0.2) 0px, rgba(255,255,255,0.2) 1px, transparent 1px, transparent 12px);"></div>
            <span class="relative z-10 group-hover:scale-110 transition-transform duration-500 shadow-xl rounded-full bg-white/20 p-2">{{ proj.emoji }}</span>
            <div class="absolute top-3 right-3">
              <span class="text-xs font-bold px-3 py-1 rounded-full bg-white/90 text-slate-800 shadow-sm">
                {{ proj.category }}
              </span>
            </div>
          </div>

          <!-- Content -->
          <div class="p-6 bg-white">
            <h3 class="text-lg font-bold text-slate-900 mb-2">{{ proj.title }}</h3>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">{{ proj.desc }}</p>
            <div class="flex flex-wrap gap-2">
              <span
                v-for="tech in proj.tech"
                :key="tech"
                class="text-xs font-semibold px-2.5 py-1 rounded-full bg-violet-50 text-violet-700 border border-violet-100"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </article>
      </div>

      <!-- CTA -->
      <div class="text-center mt-12">
        <a href="#kontak" class="btn-ghost inline-flex">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M8 12h8M12 8l4 4-4 4"/>
          </svg>
          Diskusikan Project Anda
        </a>
      </div>
    </div>
  </section>
</template>
