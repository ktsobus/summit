<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const links = [
  { id: 'hero', label: 'Home' },
  { id: 'about', label: 'About' },
  { id: 'gallery', label: 'Vistas' },
  { id: 'contact', label: 'Contact' },
]

const visible = ref(false)
const scrolled = ref(false)
const mobileOpen = ref(false)

function handleScroll() {
  visible.value = window.scrollY > window.innerHeight * 0.9
  scrolled.value = window.scrollY > 100
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav
    class="fixed top-0 left-0 w-full z-50 transition-all duration-300"
    :class="[
      visible ? 'translate-y-0' : '-translate-y-full',
      scrolled ? 'glass shadow-lg shadow-black/20' : 'bg-transparent',
    ]"
  >
    <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <a href="#hero" class="text-xl font-bold tracking-widest text-white uppercase">
        Summit<span class="text-amber-400">.</span>
      </a>

      <div class="hidden md:flex items-center gap-8">
        <a
          v-for="link in links"
          :key="link.id"
          :href="'#' + link.id"
          class="text-sm font-medium text-slate-300 hover:text-amber-400 transition-colors tracking-wide uppercase"
        >
          {{ link.label }}
        </a>
      </div>

      <a
        href="#contact"
        class="hidden md:inline-block px-5 py-2 text-sm font-semibold rounded-full bg-amber-500 text-[#0a0e1a] hover:bg-amber-400 transition-colors"
      >
        Book Now
      </a>

      <button class="md:hidden text-white" @click="mobileOpen = !mobileOpen">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="3" y1="6" x2="21" y2="6" />
          <line x1="3" y1="12" x2="21" y2="12" />
          <line x1="3" y1="18" x2="21" y2="18" />
        </svg>
      </button>
    </div>

    <div v-if="mobileOpen" class="md:hidden glass px-6 pb-4 flex flex-col gap-3">
      <a
        v-for="link in links"
        :key="link.id"
        :href="'#' + link.id"
        class="text-sm text-slate-300 hover:text-amber-400 py-2 uppercase tracking-wide"
        @click="mobileOpen = false"
      >
        {{ link.label }}
      </a>
    </div>
  </nav>
</template>
