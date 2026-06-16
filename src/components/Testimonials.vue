<script setup>
const testimonials = [
  {
    name: 'Budi Santoso',
    role: 'Owner, Warung Pak Budi',
    text: 'Sangat puas dengan hasilnya! Website restoran saya jadi terlihat jauh lebih profesional. Banyak pelanggan yang booking meja lewat website sekarang.',
    avatar: 'BS',
    rating: 5,
    color: 'from-neutral-700 to-neutral-900'
  },
  {
    name: 'Sari Wulandari',
    role: 'Founder, TokoKu Fashion',
    text: 'CiptaNexa benar-benar paham apa yang saya butuhkan. Proses pembuatannya cepat, harganya transparan, dan hasilnya melebihi ekspektasi. Terima kasih tim!',
    avatar: 'SW',
    rating: 5,
    color: 'from-neutral-800 to-neutral-950'
  },
  {
    name: 'Ahmad Faisal',
    role: 'Direktur, PT Karya Nusantara',
    text: 'Kami butuh company profile yang elegan, dan CiptaNexa berhasil mengeksekusinya dengan sempurna. Desainnya modern dan loadingnya sangat cepat.',
    avatar: 'AF',
    rating: 5,
    color: 'from-neutral-900 to-neutral-750'
  }
]
</script>

<template>
  <section id="testimoni" class="py-24 relative overflow-hidden bg-black text-white border-t border-neutral-900">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-neutral-900 border border-neutral-800 shadow-sm text-neutral-300">Testimoni</span>
        <h2 class="text-4xl sm:text-5xl font-black text-white tracking-tight mb-4">
          Apa Kata <span class="gradient-text">Klien Kami</span>
        </h2>
        <p class="text-neutral-400 text-lg max-w-xl mx-auto">
          Jangan hanya percaya pada kami. Dengarkan langsung pengalaman mereka yang telah bekerja sama dengan CiptaNexa.
        </p>
      </div>

      <!-- Testimonial Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="(testi, i) in testimonials"
          :key="i"
          class="glass-card glass-card-hover rounded-2xl p-8 relative bg-neutral-950 border-neutral-900 shadow-sm"
        >
          <!-- Quote Icon -->
          <div class="absolute top-6 right-8 text-6xl text-neutral-800/20 font-serif leading-none z-0">
            "
          </div>

          <div class="relative z-10">
            <!-- Stars (White/Silver) -->
            <div class="flex gap-1 mb-6 text-white">
              <svg v-for="n in testi.rating" :key="n" width="14" height="14" viewBox="0 0 24 24" fill="currentColor">
                <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
              </svg>
            </div>

            <!-- Text -->
            <p class="text-neutral-300 font-medium text-sm sm:text-base leading-relaxed mb-8 italic">
              "{{ testi.text }}"
            </p>

            <!-- Author -->
            <div class="flex items-center gap-4">
              <div :class="['w-10 h-10 rounded-full flex items-center justify-center font-bold text-white shadow-md bg-gradient-to-br border border-white/10', testi.color]">
                {{ testi.avatar }}
              </div>
              <div>
                <div class="font-bold text-white text-sm sm:text-base">{{ testi.name }}</div>
                <div class="text-xs text-neutral-500 font-medium">{{ testi.role }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
