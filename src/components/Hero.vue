<script setup>
// Hero section
</script>

<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden pt-20 bg-white">
    <!-- Background glow orbs for light theme -->
    <div class="glow-orb w-96 h-96 bg-violet-400/20 top-20 -left-20"></div>
    <div class="glow-orb w-80 h-80 bg-cyan-300/30 bottom-20 -right-20"></div>
    <div class="glow-orb w-64 h-64 bg-violet-200/40 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"></div>

    <!-- Grid pattern overlay -->
    <div
      class="absolute inset-0 opacity-[0.05]"
      style="background-image: linear-gradient(rgba(15,23,42,0.5) 1px, transparent 1px), linear-gradient(90deg, rgba(15,23,42,0.5) 1px, transparent 1px); background-size: 60px 60px;"
    ></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <!-- Badge -->
      <div class="flex justify-center mb-6" style="animation: fadeInUp 0.6s ease forwards; opacity: 0;">
        <span class="section-label bg-violet-50 border-violet-200">
          <span class="w-1.5 h-1.5 rounded-full bg-green-500 inline-block animate-pulse"></span>
          Tersedia untuk project baru
        </span>
      </div>

      <!-- Headline -->
      <h1
        class="text-5xl sm:text-6xl lg:text-7xl font-black tracking-tight text-slate-900 leading-[1.05] mb-6"
        style="animation: fadeInUp 0.7s 0.1s ease forwards; opacity: 0;"
      >
        Website <span class="gradient-text">Profesional</span><br />
        untuk Bisnis<br />
        <span class="shimmer-text">yang Berkembang</span>
      </h1>

      <!-- Subheadline -->
      <p
        class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto mb-10 leading-relaxed"
        style="animation: fadeInUp 0.7s 0.2s ease forwards; opacity: 0;"
      >
        Kami merancang dan membangun website yang tidak hanya indah secara visual, 
        tetapi juga cepat, optimal di mesin pencari, dan mengkonversi pengunjung menjadi pelanggan.
      </p>

      <!-- CTA buttons -->
      <div
        class="flex flex-col sm:flex-row gap-4 justify-center items-center mb-16"
        style="animation: fadeInUp 0.7s 0.3s ease forwards; opacity: 0;"
      >
        <a href="#kontak" class="btn-primary text-base py-4 px-8 animate-pulse-glow">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.8 9.72a19.79 19.79 0 01-3.07-8.67A2 2 0 012.71 1h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 8.69a16 16 0 006.29 6.29l1.06-1.06a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/>
          </svg>
          Konsultasi Gratis
        </a>
        <a href="#portofolio" class="btn-ghost text-base py-4 px-8">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/>
          </svg>
          Lihat Portofolio
        </a>
      </div>

      <!-- Stats bar -->
      <div
        class="glass-card rounded-2xl p-6 max-w-3xl mx-auto grid grid-cols-3 gap-4"
        style="animation: fadeInUp 0.7s 0.4s ease forwards; opacity: 0;"
      >
        <div v-for="stat in stats" :key="stat.label" class="text-center">
          <div class="text-3xl font-black gradient-text mb-1">{{ stat.value }}</div>
          <div class="text-sm text-slate-500 font-medium">{{ stat.label }}</div>
        </div>
      </div>

      <!-- Scroll indicator -->
      <div class="mt-16 flex justify-center" style="animation: fadeIn 1s 0.8s ease forwards; opacity: 0;">
        <a href="#layanan" class="flex flex-col items-center gap-2 text-slate-400 hover:text-violet-600 transition-colors no-underline group">
          <span class="text-xs tracking-widest uppercase font-medium">Scroll</span>
          <div class="w-6 h-10 rounded-full border-2 border-slate-300 flex items-start justify-center p-1 group-hover:border-violet-500 transition-colors">
            <div class="w-1.5 h-2.5 rounded-full bg-violet-500" style="animation: float 1.8s ease-in-out infinite;"></div>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      stats: [
        { value: '50+', label: 'Project Selesai' },
        { value: '98%', label: 'Klien Puas' },
        { value: '3 Thn', label: 'Pengalaman' },
      ]
    }
  }
}
</script>
