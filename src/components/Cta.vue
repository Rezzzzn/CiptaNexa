<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  service: 'Pilih Layanan',
  message: ''
})

const isSubmitting = ref(false)
const isSuccess = ref(false)

const submitForm = () => {
  isSubmitting.value = true
  
  // Simulasi pengiriman form
  setTimeout(() => {
    isSubmitting.value = false
    isSuccess.value = true
    
    // Reset form
    form.value = {
      name: '',
      email: '',
      service: 'Pilih Layanan',
      message: ''
    }
    
    // Hilangkan pesan sukses setelah 5 detik
    setTimeout(() => {
      isSuccess.value = false
    }, 5000)
  }, 1500)
}
</script>

<template>
  <section id="kontak" class="py-24 relative overflow-hidden bg-neutral-950 text-white border-t border-neutral-900">
    <!-- Subtle glow orb background -->
    <div class="glow-orb w-120 h-120 bg-neutral-800/10 bottom-0 left-1/2 -translate-x-1/2"></div>

    <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="glass-card rounded-3xl p-1 relative overflow-hidden bg-neutral-950 border border-neutral-900 shadow-2xl">
        <!-- Inner subtle gradient -->
        <div class="absolute inset-0 bg-gradient-to-br from-neutral-900/40 to-neutral-950/20 opacity-80 pointer-events-none"></div>
        
        <div class="bg-neutral-950 rounded-[22px] p-8 md:p-12 relative z-10 grid grid-cols-1 md:grid-cols-2 gap-12 border border-neutral-900/50">
          
          <!-- Text Content -->
          <div class="flex flex-col justify-center">
            <span class="section-label bg-neutral-900 border border-neutral-800 text-neutral-300 w-fit mb-6">Mulai Project Anda</span>
            <h2 class="text-3xl md:text-5xl font-black text-white leading-tight mb-6">
              Siap untuk <br />
              Mewujudkan <span class="gradient-text">Ide Anda?</span>
            </h2>
            <p class="text-neutral-400 text-sm sm:text-base mb-8 leading-relaxed">
              Ceritakan visi Anda, dan mari kita buat website yang luar biasa bersama. Konsultasi pertama 100% gratis.
            </p>
            
            <!-- Contact Info -->
            <div class="space-y-4">
              <div class="flex items-center gap-4 text-neutral-300 font-semibold text-sm">
                <div class="w-10 h-10 rounded-full bg-neutral-900 border border-neutral-800 flex items-center justify-center text-white">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                    <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/>
                  </svg>
                </div>
                <span>ciptanexastudio@gmail.com</span>
              </div>
              <div class="flex items-center gap-4 text-neutral-300 font-semibold text-sm">
                <div class="w-10 h-10 rounded-full bg-neutral-900 border border-neutral-800 flex items-center justify-center text-white">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                    <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.8 9.72a19.79 19.79 0 01-3.07-8.67A2 2 0 012.71 1h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 8.69a16 16 0 006.29 6.29l1.06-1.06a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/>
                  </svg>
                </div>
                <span>+62 878-4222-4421(WhatsApp)</span>
              </div>
            </div>
          </div>

          <!-- Contact Form -->
          <form @submit.prevent="submitForm" class="flex flex-col gap-4">
            
            <!-- Success Message -->
            <div v-if="isSuccess" class="p-4 rounded-xl bg-neutral-900 border border-neutral-800 text-white font-medium text-sm mb-2 flex items-center gap-3 shadow-sm">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>
              </svg>
              Pesan terkirim! Tim kami akan segera menghubungi Anda.
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="name" class="text-xs font-bold text-neutral-400 uppercase tracking-wider">Nama Lengkap</label>
              <input 
                id="name" 
                v-model="form.name"
                required
                type="text" 
                placeholder="Cth: Budi Santoso"
                class="bg-neutral-900 border border-neutral-800 rounded-xl px-4 py-3 text-white placeholder-neutral-650 focus:outline-none focus:border-white focus:ring-1 focus:ring-white transition-all focus:bg-neutral-900/80"
              />
            </div>
            
            <div class="flex flex-col gap-1.5">
              <label for="email" class="text-xs font-bold text-neutral-400 uppercase tracking-wider">Email atau WhatsApp</label>
              <input 
                id="email" 
                v-model="form.email"
                required
                type="text" 
                placeholder="Cth: budi@email.com / 0812..."
                class="bg-neutral-900 border border-neutral-800 rounded-xl px-4 py-3 text-white placeholder-neutral-650 focus:outline-none focus:border-white focus:ring-1 focus:ring-white transition-all focus:bg-neutral-900/80"
              />
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="service" class="text-xs font-bold text-neutral-400 uppercase tracking-wider">Layanan yang Dibutuhkan</label>
              <select 
                id="service" 
                v-model="form.service"
                class="bg-neutral-900 border border-neutral-800 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-white focus:ring-1 focus:ring-white transition-all appearance-none focus:bg-neutral-900/80 font-medium"
                style="background-image: url('data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23ffffff%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E'); background-repeat: no-repeat; background-position: right 1rem top 50%; background-size: 0.65rem auto;"
              >
                <option value="Pilih Layanan" disabled class="bg-neutral-900">Pilih Layanan</option>
                <option value="Company Profile" class="bg-neutral-900">Company Profile</option>
                <option value="Toko Online" class="bg-neutral-900">Toko Online (E-Commerce)</option>
                <option value="Landing Page" class="bg-neutral-900">Landing Page</option>
                <option value="Web Aplikasi" class="bg-neutral-900">Web Aplikasi Custom</option>
                <option value="Lainnya" class="bg-neutral-900">Lainnya</option>
              </select>
            </div>

            <div class="flex flex-col gap-1.5 mb-2">
              <label for="message" class="text-xs font-bold text-neutral-400 uppercase tracking-wider">Ceritakan Project Ini</label>
              <textarea 
                id="message" 
                v-model="form.message"
                required
                rows="3"
                placeholder="Cth: Saya butuh website untuk toko baju saya..."
                class="bg-neutral-900 border border-neutral-800 rounded-xl px-4 py-3 text-white placeholder-neutral-650 focus:outline-none focus:border-white focus:ring-1 focus:ring-white transition-all resize-none focus:bg-neutral-900/80"
              ></textarea>
            </div>

            <button 
              type="submit" 
              :disabled="isSubmitting"
              class="btn-primary w-full justify-center text-center disabled:opacity-75 disabled:cursor-not-allowed"
            >
              <span v-if="isSubmitting" class="w-5 h-5 border-2 border-black/30 border-t-black rounded-full animate-spin"></span>
              <span v-else class="flex items-center gap-2">
                Kirim Pesan
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>
                </svg>
              </span>
            </button>
          </form>
          
        </div>
      </div>
    </div>
  </section>
</template>
