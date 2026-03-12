<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const socials = [
  { label: 'Instagram', icon: 'IG' },
  { label: 'Twitter', icon: 'X' },
  { label: 'YouTube', icon: 'YT' },
]

const footerLinks = ['Privacy', 'Terms', 'Accessibility', 'Careers']

let ctx: gsap.Context

onMounted(() => {
  ctx = gsap.context(() => {
    gsap.from('.contact-header', {
      opacity: 0,
      y: 30,
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.contact-header', start: 'top 80%' },
    })
    gsap.from('.contact-form', {
      opacity: 0,
      x: -40,
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.contact-form', start: 'top 85%' },
    })
    gsap.from('.contact-info > div', {
      opacity: 0,
      x: 40,
      duration: 0.6,
      stagger: 0.15,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.contact-info', start: 'top 85%' },
    })
  })
})

onUnmounted(() => {
  ctx?.revert()
})
</script>

<template>
  <section
    id="contact"
    class="relative pt-32 pb-0 overflow-hidden"
    style="background: linear-gradient(to bottom, #1a2744 0%, #0f172a 15%, #0a0e1a 40%)"
  >
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-12">
      <!-- Header -->
      <div class="contact-header text-center mb-16">
        <p class="text-amber-400 text-sm tracking-[0.25em] uppercase font-medium mb-3">Get in Touch</p>
        <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white">
          Start Your Ascent
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-20">
        <!-- Form -->
        <form class="contact-form space-y-6" @submit.prevent>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
            <div>
              <label class="block text-sm text-slate-400 mb-2 uppercase tracking-wide">Name</label>
              <input
                type="text"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-amber-500 focus:ring-1 focus:ring-amber-500/50 transition-colors"
                placeholder="Your name"
              />
            </div>
            <div>
              <label class="block text-sm text-slate-400 mb-2 uppercase tracking-wide">Email</label>
              <input
                type="email"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-amber-500 focus:ring-1 focus:ring-amber-500/50 transition-colors"
                placeholder="you@example.com"
              />
            </div>
          </div>
          <div>
            <label class="block text-sm text-slate-400 mb-2 uppercase tracking-wide">Experience Level</label>
            <select class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-amber-500 focus:ring-1 focus:ring-amber-500/50 transition-colors appearance-none">
              <option value="" class="bg-[#0f172a]">Select level</option>
              <option value="beginner" class="bg-[#0f172a]">Beginner</option>
              <option value="intermediate" class="bg-[#0f172a]">Intermediate</option>
              <option value="advanced" class="bg-[#0f172a]">Advanced</option>
              <option value="expert" class="bg-[#0f172a]">Expert</option>
            </select>
          </div>
          <div>
            <label class="block text-sm text-slate-400 mb-2 uppercase tracking-wide">Message</label>
            <textarea
              rows="4"
              class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:border-amber-500 focus:ring-1 focus:ring-amber-500/50 transition-colors resize-none"
              placeholder="Tell us about your dream expedition..."
            ></textarea>
          </div>
          <button
            type="submit"
            class="w-full sm:w-auto px-10 py-4 bg-amber-500 hover:bg-amber-400 text-[#0a0e1a] font-bold rounded-full text-sm uppercase tracking-widest transition-all duration-300 hover:shadow-lg hover:shadow-amber-500/25 hover:-translate-y-0.5 active:translate-y-0"
          >
            Send Message
          </button>
        </form>

        <!-- Info cards -->
        <div class="contact-info space-y-6">
          <div class="glass rounded-2xl p-8">
            <h3 class="text-lg font-semibold text-white mb-2">Base Camp Location</h3>
            <p class="text-slate-400 text-sm leading-relaxed">
              Summit Ridge, Alpine Valley<br />
              Elevation 2,100m Base / 4,392m Peak
            </p>
          </div>
          <div class="glass rounded-2xl p-8">
            <h3 class="text-lg font-semibold text-white mb-2">Season</h3>
            <p class="text-slate-400 text-sm leading-relaxed">
              November through April<br />
              Night riding: Friday &amp; Saturday
            </p>
          </div>
          <div class="glass rounded-2xl p-8">
            <h3 class="text-lg font-semibold text-white mb-2">Connect</h3>
            <div class="flex gap-4 mt-3">
              <a
                v-for="social in socials"
                :key="social.label"
                href="#"
                class="w-10 h-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center text-slate-400 hover:text-amber-400 hover:border-amber-500/50 transition-all"
              >
                <span class="text-xs font-bold">{{ social.icon }}</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="relative z-10 mt-24 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-6 lg:px-12 py-8 flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-sm text-slate-500">
          &copy; 2026 Summit. All rights reserved.
        </p>
        <div class="flex gap-6">
          <a
            v-for="link in footerLinks"
            :key="link"
            href="#"
            class="text-sm text-slate-500 hover:text-slate-300 transition-colors"
          >
            {{ link }}
          </a>
        </div>
      </div>
    </footer>

    <!-- Decorative mountain silhouette -->
    <div class="absolute bottom-0 left-0 w-full pointer-events-none opacity-20" aria-hidden="true">
      <svg class="w-full" viewBox="0 0 1440 200" preserveAspectRatio="none">
        <polygon
          fill="#1a2744"
          points="0,200 0,160 120,130 240,150 360,100 480,140 600,80 720,120 840,70 960,110 1080,60 1200,100 1320,80 1440,110 1440,200"
        />
      </svg>
    </div>
  </section>
</template>
