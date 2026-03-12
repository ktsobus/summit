<script setup lang="ts">
import { onMounted } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

onMounted(() => {
  gsap.from('.hero-title', {
    opacity: 0,
    y: 40,
    duration: 1.2,
    ease: 'power3.out',
  })
})
</script>

<template>
  <main class="min-h-screen">
    <!-- Hero -->
    <section
      id="hero"
      class="relative flex items-center justify-center h-screen bg-gradient-to-b from-[#0a0e1a] via-[#1a2744] to-[#0f172a]"
    >
      <div class="text-center">
        <h1 class="hero-title text-7xl font-bold tracking-tight text-white">
          Feel the Mountain
        </h1>
        <p class="mt-4 text-lg text-slate-400">
          Carve through powder. Chase the horizon.
        </p>
      </div>
    </section>

    <!-- About -->
    <section
      id="about"
      class="flex items-center justify-center h-screen bg-[#0f172a]"
    >
      <h2 class="text-4xl font-semibold text-slate-300">About</h2>
    </section>

    <!-- Gallery -->
    <section
      id="gallery"
      class="flex items-center justify-center h-screen bg-[#1a2744]"
    >
      <h2 class="text-4xl font-semibold text-slate-300">Gallery</h2>
    </section>

    <!-- Contact -->
    <section
      id="contact"
      class="flex items-center justify-center h-screen bg-[#0a0e1a]"
    >
      <h2 class="text-4xl font-semibold text-slate-300">Contact</h2>
    </section>
  </main>
</template>
