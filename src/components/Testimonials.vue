<script setup>
const testimonials = [
  {
    name: 'Budi Santoso',
    role: 'Owner, Warung Pak Budi',
    text: 'Sangat puas dengan hasilnya! Website restoran saya jadi terlihat jauh lebih profesional. Banyak pelanggan yang booking meja lewat website sekarang.',
    avatar: 'BS',
    rating: 5,
    color: 'from-orange-400 to-red-500'
  },
  {
    name: 'Sari Wulandari',
    role: 'Founder, TokoKu Fashion',
    text: 'CiptaNexa benar-benar paham apa yang saya butuhkan. Proses pembuatannya cepat, harganya transparan, dan hasilnya melebihi ekspektasi. Terima kasih tim!',
    avatar: 'SW',
    rating: 5,
    color: 'from-pink-400 to-purple-500'
  },
  {
    name: 'Ahmad Faisal',
    role: 'Direktur, PT Karya Nusantara',
    text: 'Kami butuh company profile yang elegan, dan CiptaNexa berhasil mengeksekusinya dengan sempurna. Desainnya modern dan loadingnya sangat cepat.',
    avatar: 'AF',
    rating: 5,
    color: 'from-blue-400 to-cyan-500'
  }
]
</script>

<template>
  <section id="testimoni" class="py-24 relative overflow-hidden bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-slate-50 shadow-sm border-slate-200">Testimoni</span>
        <h2 class="text-4xl sm:text-5xl font-black text-slate-900 tracking-tight mb-4">
          Apa Kata <span class="gradient-text">Klien Kami</span>
        </h2>
        <p class="text-slate-600 text-lg max-w-xl mx-auto">
          Jangan hanya percaya pada kami. Dengarkan langsung pengalaman mereka yang telah bekerja sama dengan CiptaNexa.
        </p>
      </div>

      <!-- Testimonial Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="(testi, i) in testimonials"
          :key="i"
          class="glass-card glass-card-hover rounded-2xl p-8 relative bg-white border-slate-200 shadow-sm"
        >
          <!-- Quote Icon -->
          <div class="absolute top-6 right-8 text-5xl text-slate-100 font-serif leading-none z-0">
            "
          </div>

          <div class="relative z-10">
            <!-- Stars -->
            <div class="flex gap-1 mb-6 text-amber-400">
              <svg v-for="n in testi.rating" :key="n" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
              </svg>
            </div>

            <!-- Text -->
            <p class="text-slate-700 font-medium text-base leading-relaxed mb-8 italic">
              "{{ testi.text }}"
            </p>

            <!-- Author -->
            <div class="flex items-center gap-4">
              <div :class="['w-12 h-12 rounded-full flex items-center justify-center font-bold text-white shadow-md bg-gradient-to-br', testi.color]">
                {{ testi.avatar }}
              </div>
              <div>
                <div class="font-bold text-slate-900">{{ testi.name }}</div>
                <div class="text-xs text-slate-500 font-medium">{{ testi.role }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
