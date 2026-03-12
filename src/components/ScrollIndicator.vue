<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const progressBar = ref<HTMLElement | null>(null)

function handleScroll() {
  const scrollTop = window.scrollY
  const docHeight = document.documentElement.scrollHeight - window.innerHeight
  const pct = Math.min((scrollTop / docHeight) * 100, 100)
  if (progressBar.value) {
    progressBar.value.style.height = `${pct}%`
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <div class="fixed right-3 top-1/2 -translate-y-1/2 z-50 hidden md:flex flex-col items-center gap-2">
    <div class="w-0.5 h-24 bg-white/10 rounded-full overflow-hidden">
      <div
        ref="progressBar"
        class="w-full bg-gradient-to-b from-amber-400 to-amber-600 rounded-full"
        style="height: 0%; transition: height 0.1s linear"
      ></div>
    </div>
  </div>
</template>
