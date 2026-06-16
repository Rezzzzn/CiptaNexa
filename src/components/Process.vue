<script setup>
const steps = [
  {
    num: '01',
    title: 'Konsultasi & Diskusi',
    desc: 'Kami mendengarkan kebutuhan dan tujuan bisnis Anda secara mendalam. Tidak ada biaya, tidak ada tekanan — hanya diskusi jujur untuk menemukan solusi terbaik.',
    icon: '💬',
    duration: '1-2 hari',
  },
  {
    num: '02',
    title: 'Perencanaan & Proposal',
    desc: 'Tim kami menyusun proposal detail yang mencakup scope pekerjaan, timeline, wireframe awal, dan estimasi biaya yang transparan.',
    icon: '📋',
    duration: '2-3 hari',
  },
  {
    num: '03',
    title: 'Desain UI/UX',
    desc: 'Kami membuat desain visual yang mencerminkan brand Anda. Setiap elemen dirancang dengan cermat untuk memberikan pengalaman pengguna yang intuitif dan memikat.',
    icon: '🎨',
    duration: '3-7 hari',
  },
  {
    num: '04',
    title: 'Pengembangan & Coding',
    desc: 'Desain diubah menjadi kode yang bersih, terstruktur, dan berperforma tinggi. Kami menggunakan teknologi terkini dan mengikuti best practice industri.',
    icon: '⚙️',
    duration: '7-21 hari',
  },
  {
    num: '05',
    title: 'Testing & QA',
    desc: 'Setiap fitur diuji secara menyeluruh di berbagai perangkat dan browser. Kami memastikan tidak ada bug dan website berjalan sempurna sebelum diluncurkan.',
    icon: '✅',
    duration: '2-3 hari',
  },
  {
    num: '06',
    title: 'Launch & Support',
    desc: 'Website diluncurkan! Kami memandu Anda melalui proses deployment, memberikan pelatihan penggunaan, dan menyediakan dukungan teknis pasca-launch.',
    icon: '🚀',
    duration: 'Ongoing',
  },
]
</script>

<template>
  <section id="proses" class="py-24 relative overflow-hidden bg-neutral-950 text-white border-t border-neutral-900">
    <!-- Background grid/glow -->
    <div class="glow-orb w-96 h-96 bg-neutral-800/10 top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-16">
        <span class="section-label bg-neutral-900 border border-neutral-800 shadow-sm text-neutral-300">Cara Kerja Kami</span>
        <h2 class="text-4xl sm:text-5xl font-black text-white tracking-tight mb-4">
          Proses yang<br />
          <span class="gradient-text">Transparan & Terstruktur</span>
        </h2>
        <p class="text-neutral-400 text-lg max-w-xl mx-auto">
          Dari konsultasi hingga launch — setiap langkah dikerjakan dengan metodologi yang terbukti menghasilkan website berkualitas tinggi.
        </p>
      </div>

      <!-- Steps grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="step in steps"
          :key="step.num"
          :id="`step-${step.num}`"
          class="relative glass-card glass-card-hover rounded-2xl p-8 bg-neutral-900/35 border border-neutral-900"
        >
          <!-- Step number watermark - large and elegant in dark grey -->
          <div class="absolute top-4 right-5 text-7xl font-black text-neutral-800/25 select-none leading-none z-0">
            {{ step.num }}
          </div>

          <div class="relative z-10">
            <div class="text-3xl mb-4">{{ step.icon }}</div>
            <div class="text-xs font-bold text-neutral-300 mb-2 tracking-wider uppercase">Langkah {{ step.num }}</div>
            <h3 class="text-lg font-bold text-white mb-3">{{ step.title }}</h3>
            <p class="text-neutral-400 text-sm leading-relaxed mb-5">{{ step.desc }}</p>

            <!-- Duration badge -->
            <div class="inline-flex items-center gap-1.5 text-xs font-semibold text-neutral-300 bg-neutral-900 border border-neutral-800 px-3 py-1.5 rounded-full">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <circle cx="12" cy="12" r="10"/><polyline points="12,6 12,12 16,14"/>
              </svg>
              Estimasi: {{ step.duration }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
