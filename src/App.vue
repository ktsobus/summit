<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { gsap } from 'gsap'
import { ScrollSmoother } from 'gsap/ScrollSmoother'
import NavBar from './components/NavBar.vue'
import ScrollIndicator from './components/ScrollIndicator.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import GallerySection from './components/GallerySection.vue'
import ContactSection from './components/ContactSection.vue'
import ScrollTrail from './components/ScrollTrail.vue'
import PathFollower from './components/PathFollower.vue'

const loadingOverlay = ref<HTMLElement | null>(null)

onMounted(() => {
  const tl = gsap.timeline()
  tl.to('.loading-bar', { width: '6rem', duration: 0.8, ease: 'power2.inOut' })
    .to('.loading-logo', { y: -10, opacity: 0, duration: 0.4, ease: 'power2.in' }, '+=0.2')
    .to('.loading-bar', { opacity: 0, duration: 0.3 }, '-=0.3')
    .to(loadingOverlay.value, { yPercent: -100, duration: 0.8, ease: 'power3.inOut' })
    .call(() => {
      // Only enable ScrollSmoother on desktop
      const mm = gsap.matchMedia()
      mm.add('(min-width: 768px)', () => {
        ScrollSmoother.create({
          wrapper: '#smooth-wrapper',
          content: '#smooth-content',
          smooth: 2,
          effects: true,
          normalizeScroll: true,
        })
      })
    })
})
</script>

<template>
  <div>
    <!-- Loading overlay -->
    <div ref="loadingOverlay" class="loading-overlay">
      <div class="flex flex-col items-center gap-4">
        <div class="loading-logo text-3xl font-bold tracking-widest text-white uppercase">
          Summit<span class="text-amber-400">.</span>
        </div>
        <div class="loading-bar w-16 h-0.5 bg-amber-500"></div>
      </div>
    </div>

    <NavBar />
    <ScrollIndicator />

    <div id="smooth-wrapper">
      <div id="smooth-content">
        <ScrollTrail />
        <PathFollower />
        <HeroSection />
        <AboutSection />
        <GallerySection />
        <ContactSection />
      </div>
    </div>
  </div>
</template>
