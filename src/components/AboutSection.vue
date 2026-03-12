<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

const stats = [
  { value: '4,392m', label: 'Peak Elevation' },
  { value: '12m', label: 'Annual Snowfall' },
  { value: '47', label: 'Expert Trails' },
  { value: '186', label: 'Days Open' },
]

const features = [
  {
    title: 'Backcountry Access',
    description: 'Helicopter drops into untouched terrain. Guided expeditions through glacial corridors and alpine bowls.',
  },
  {
    title: 'Night Riding',
    description: 'LED-lit runs under the stars. Experience the mountain in a way few ever have, with our illuminated descent program.',
  },
  {
    title: 'Summit Lodge',
    description: 'Panoramic dining at 3,800m. Handcrafted cuisine paired with views that stretch beyond the horizon.',
  },
]

let ctx: gsap.Context

onMounted(() => {
  ctx = gsap.context(() => {
    gsap.from('.about-accent-bar', {
      scaleY: 0,
      transformOrigin: 'top',
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.about-headline', start: 'top 80%' },
    })
    gsap.from('.about-label', {
      opacity: 0,
      x: -20,
      duration: 0.6,
      ease: 'power2.out',
      scrollTrigger: { trigger: '.about-headline', start: 'top 80%' },
    })
    gsap.from('.about-title', {
      opacity: 0,
      y: 30,
      duration: 0.8,
      delay: 0.2,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.about-headline', start: 'top 80%' },
    })
    gsap.from('.about-description', {
      opacity: 0,
      y: 20,
      duration: 0.8,
      delay: 0.4,
      ease: 'power2.out',
      scrollTrigger: { trigger: '.about-headline', start: 'top 80%' },
    })

    gsap.from('.stat-card', {
      opacity: 0,
      y: 40,
      scale: 0.95,
      duration: 0.6,
      stagger: 0.15,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.stat-card', start: 'top 85%' },
    })

    gsap.from('.feature-card', {
      opacity: 0,
      y: 50,
      duration: 0.7,
      stagger: 0.2,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.feature-card', start: 'top 85%' },
    })
  })
})

onUnmounted(() => {
  ctx?.revert()
})
</script>

<template>
  <section id="about" class="relative py-32 md:py-40 bg-[#0f172a] overflow-hidden">
    <!-- Subtle diagonal line texture -->
    <div
      class="absolute inset-0 opacity-[0.03]"
      style="background: repeating-linear-gradient(45deg, transparent, transparent 40px, rgba(255,255,255,0.1) 40px, rgba(255,255,255,0.1) 41px)"
      aria-hidden="true"
    ></div>

    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-12">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 lg:gap-24 items-start">
        <!-- Left: Headline -->
        <div class="about-headline">
          <div class="flex items-start gap-4">
            <div class="about-accent-bar w-1 h-24 bg-amber-500 rounded-full shrink-0 mt-2"></div>
            <div>
              <p class="about-label text-amber-400 text-sm tracking-[0.25em] uppercase font-medium mb-3">
                The Summit Experience
              </p>
              <h2 class="about-title text-4xl md:text-5xl lg:text-6xl font-bold text-white leading-tight">
                Where the <br />
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-400 to-orange-500">
                  sky meets snow
                </span>
              </h2>
            </div>
          </div>
          <p class="about-description mt-8 text-lg text-slate-400 leading-relaxed max-w-lg">
            Nestled among the highest peaks, our trails offer an unmatched blend of adrenaline
            and serenity. From untouched powder fields to precision-groomed runs, every descent
            tells a story.
          </p>
        </div>

        <!-- Right: Stat cards -->
        <div class="grid grid-cols-2 gap-4 md:gap-6">
          <div
            v-for="(stat, i) in stats"
            :key="i"
            class="stat-card glass rounded-2xl p-6 md:p-8 flex flex-col items-start"
          >
            <div class="w-10 h-10 rounded-lg bg-amber-500/10 flex items-center justify-center mb-4">
              <svg v-if="i === 0" class="w-5 h-5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M12 2L2 22h20L12 2z" />
              </svg>
              <svg v-else-if="i === 1" class="w-5 h-5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M12 2v20M2 12h20M4.93 4.93l14.14 14.14M19.07 4.93L4.93 19.07" />
              </svg>
              <svg v-else-if="i === 2" class="w-5 h-5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 17l6-6 4 4 8-8" />
              </svg>
              <svg v-else class="w-5 h-5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10" /><path d="M12 6v6l4 2" />
              </svg>
            </div>
            <span class="text-3xl md:text-4xl font-bold text-white">{{ stat.value }}</span>
            <span class="text-sm text-slate-400 mt-1 tracking-wide uppercase">{{ stat.label }}</span>
          </div>
        </div>
      </div>

      <!-- Feature cards -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-20">
        <div
          v-for="(feature, i) in features"
          :key="i"
          class="feature-card glass rounded-2xl p-8 border-t-2 border-amber-500/30 hover:border-amber-500 transition-colors duration-300"
          data-lag="0.2"
        >
          <h3 class="text-xl font-semibold text-white mb-3">{{ feature.title }}</h3>
          <p class="text-slate-400 text-sm leading-relaxed">{{ feature.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.stat-card {
  transition: transform 0.3s ease;
}
.stat-card:hover {
  transform: translateY(-4px);
}
</style>
