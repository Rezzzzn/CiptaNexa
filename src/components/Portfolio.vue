<script setup>
const projects = [
  {
    title: 'Warung Makan Pak Budi',
    category: 'Landing Page',
    desc: 'Landing page restoran dengan menu digital, sistem reservasi online, dan integrasi WhatsApp untuk pemesanan.',
    tech: ['Vue.js', 'Tailwind', 'Firebase'],
    color: 'from-neutral-900 to-neutral-950',
    emoji: '🍜',
  },
  {
    title: 'TokoKu Fashion',
    category: 'E-Commerce',
    desc: 'Platform toko online fashion dengan 500+ produk, payment gateway Midtrans, dan dashboard penjualan real-time.',
    tech: ['Laravel', 'Vue.js', 'Midtrans'],
    color: 'from-neutral-950 to-neutral-800',
    emoji: '👗',
  },
  {
    title: 'PT Karya Nusantara',
    category: 'Company Profile',
    desc: 'Website company profile untuk perusahaan konstruksi dengan showcase proyek, tim, dan form inquiry terintegrasi CRM.',
    tech: ['Next.js', 'Tailwind', 'Sanity'],
    color: 'from-neutral-900 to-neutral-850',
    emoji: '🏗️',
  },
  {
    title: 'KlinikSehat App',
    category: 'Web Aplikasi',
    desc: 'Platform manajemen klinik dengan modul pendaftaran pasien, rekam medis digital, dan laporan dokter.',
    tech: ['React', 'Node.js', 'PostgreSQL'],
    color: 'from-neutral-850 to-neutral-950',
    emoji: '🏥',
  },
  {
    title: 'EduPintar LMS',
    category: 'Web Aplikasi',
    desc: 'Platform belajar online dengan fitur video course, kuis interaktif, sertifikat digital, dan sistem referral.',
    tech: ['Vue.js', 'Laravel', 'MySQL'],
    color: 'from-neutral-900 to-neutral-900',
    emoji: '📚',
  },
  {
    title: 'PropertiKu',
    category: 'Landing Page',
    desc: 'Website properti dengan listing rumah, filter pencarian canggih, virtual tour 360°, dan CRM untuk agen.',
    tech: ['Nuxt.js', 'Tailwind', 'Supabase'],
    color: 'from-neutral-950 to-neutral-900',
    emoji: '🏠',
  },
]
</script>

<template>
  <section id="portofolio" class="py-24 relative overflow-hidden bg-black text-white border-t border-neutral-900">
    <div class="glow-orb w-80 h-80 bg-neutral-800/10 bottom-0 left-0"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-neutral-900 border border-neutral-800 shadow-sm text-neutral-300">Portofolio</span>
        <h2 class="text-4xl sm:text-5xl font-black text-white tracking-tight mb-4">
          Hasil Karya<br />
          <span class="gradient-text">yang Kami Banggakan</span>
        </h2>
        <p class="text-neutral-400 text-lg max-w-xl mx-auto">
          Setiap project adalah bukti komitmen kami terhadap kualitas dan kepuasan klien.
        </p>
      </div>

      <!-- Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="(proj, i) in projects"
          :key="proj.title"
          :id="`project-${i+1}`"
          class="glass-card glass-card-hover rounded-2xl overflow-hidden group cursor-default border border-neutral-900"
        >
          <!-- Thumbnail -->
          <div :class="['h-44 bg-gradient-to-br flex items-center justify-center text-6xl relative overflow-hidden', proj.color]">
            <div class="absolute inset-0 opacity-10" style="background: repeating-linear-gradient(45deg, rgba(255,255,255,0.2) 0px, rgba(255,255,255,0.2) 1px, transparent 1px, transparent 12px); pointer-events: none;"></div>
            <span class="relative z-10 group-hover:scale-110 transition-transform duration-500 shadow-xl rounded-full bg-white/5 p-3 backdrop-blur-sm border border-white/10">{{ proj.emoji }}</span>
            <div class="absolute top-3 right-3">
              <span class="text-xs font-bold px-3 py-1 rounded-full bg-black/80 text-white border border-neutral-800 shadow-sm">
                {{ proj.category }}
              </span>
            </div>
          </div>

          <!-- Content -->
          <div class="p-6 bg-neutral-950">
            <h3 class="text-lg font-bold text-white mb-2">{{ proj.title }}</h3>
            <p class="text-neutral-400 text-sm leading-relaxed mb-5">{{ proj.desc }}</p>
            <div class="flex flex-wrap gap-2">
              <span
                v-for="tech in proj.tech"
                :key="tech"
                class="text-xs font-semibold px-2.5 py-1 rounded-full bg-neutral-900 text-neutral-300 border border-neutral-800"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </article>
      </div>

      <!-- CTA -->
      <div class="text-center mt-14">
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
