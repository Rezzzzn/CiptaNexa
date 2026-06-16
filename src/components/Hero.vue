<script setup>
// Hero section in Monochrome style
</script>

<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden pt-24 bg-black text-white">
    <!-- Atmospheric neutral glow orbs for premium space feel -->
    <div class="glow-orb w-[500px] h-[500px] bg-neutral-800/15 top-10 -left-20"></div>
    <div class="glow-orb w-[400px] h-[400px] bg-neutral-700/10 bottom-10 -right-20"></div>
    <div class="glow-orb w-[300px] h-[300px] bg-neutral-600/10 top-1/3 left-1/3"></div>

    <!-- Minimal grid pattern overlay -->
    <div
      class="absolute inset-0 opacity-[0.03] pointer-events-none"
      style="background-image: linear-gradient(rgba(255,255,255,0.5) 1px, transparent 1px), linear-gradient(90deg, rgba(255,255,255,0.5) 1px, transparent 1px); background-size: 60px 60px;"
    ></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center pt-8">
      <!-- Status Badge -->
      <div class="flex justify-center mb-8" style="animation: fadeInUp 0.6s ease forwards; opacity: 0;">
        <span class="section-label bg-neutral-900/60 border border-neutral-800 text-neutral-300">
          <span class="w-1.5 h-1.5 rounded-full bg-white inline-block animate-pulse"></span>
          Tersedia untuk project baru
        </span>
      </div>

      <!-- Hero Title -->
      <h1
        class="text-5xl sm:text-7xl lg:text-8xl font-black tracking-tight text-white leading-[1.02] mb-8"
        style="animation: fadeInUp 0.7s 0.1s ease forwards; opacity: 0;"
      >
        Website <span class="gradient-text">Profesional</span><br />
        untuk Bisnis<br />
        <span class="shimmer-text">yang Berkembang</span>
      </h1>

      <!-- Hero Subtitle -->
      <p
        class="text-lg sm:text-xl text-neutral-400 max-w-2xl mx-auto mb-12 leading-relaxed"
        style="animation: fadeInUp 0.7s 0.2s ease forwards; opacity: 0;"
      >
        Kami merancang dan membangun website premium dengan estetika modern, performa tinggi, 
        serta optimasi mesin pencari untuk mengkonversi pengunjung menjadi pelanggan setia.
      </p>

      <!-- CTA Buttons -->
      <div
        class="flex flex-col sm:flex-row gap-4 justify-center items-center mb-20"
        style="animation: fadeInUp 0.7s 0.3s ease forwards; opacity: 0;"
      >
        <a href="#kontak" class="btn-primary text-base py-4 px-8 animate-pulse-glow">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
            <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.8 9.72a19.79 19.79 0 01-3.07-8.67A2 2 0 012.71 1h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 8.69a16 16 0 006.29 6.29l1.06-1.06a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/>
          </svg>
          Konsultasi Gratis
        </a>
        <a href="#portofolio" class="btn-ghost text-base py-4 px-8">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
            <rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/>
          </svg>
          Lihat Portofolio
        </a>
      </div>

      <!-- Premium Stats Bar -->
      <div
        class="glass-card rounded-2xl p-6 max-w-3xl mx-auto grid grid-cols-3 gap-6 border border-neutral-800"
        style="animation: fadeInUp 0.7s 0.4s ease forwards; opacity: 0;"
      >
        <div v-for="stat in stats" :key="stat.label" class="text-center">
          <div class="text-3xl sm:text-4xl font-black text-white mb-1.5">{{ stat.value }}</div>
          <div class="text-xs sm:text-sm text-neutral-400 font-semibold uppercase tracking-wider">{{ stat.label }}</div>
        </div>
      </div>

      <!-- Scroll indicator -->
      <div class="mt-20 flex justify-center" style="animation: fadeIn 1s 0.8s ease forwards; opacity: 0;">
        <a href="#layanan" class="flex flex-col items-center gap-2 text-neutral-500 hover:text-white transition-colors no-underline group">
          <span class="text-[10px] tracking-widest uppercase font-bold">Scroll</span>
          <div class="w-6 h-10 rounded-full border border-neutral-700 flex items-start justify-center p-1 group-hover:border-white transition-colors">
            <div class="w-1.5 h-2.5 rounded-full bg-white" style="animation: float 1.8s ease-in-out infinite;"></div>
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
