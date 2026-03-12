<script setup lang="ts">
import { onMounted, onUnmounted, ref, nextTick } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const follower = ref<HTMLElement | null>(null)
let ctx: gsap.Context

function createTimeline() {
  ctx?.revert()

  if (!follower.value) return

  const sections = ['#hero', '#about', '#gallery', '#contact']
  const points: { x: number; y: number }[] = []
  const contentEl = document.getElementById('smooth-content')
  if (!contentEl) return
  const contentRect = contentEl.getBoundingClientRect()
  const contentWidth = contentRect.width

  sections.forEach((sel, i) => {
    const el = document.querySelector(sel)
    if (!el) return
    const rect = el.getBoundingClientRect()
    const top = rect.top - contentRect.top
    const mid = top + rect.height / 2
    const xLeft = contentWidth * 0.1
    const xRight = contentWidth * 0.9

    // Alternate left/right at section boundaries
    points.push({ x: i % 2 === 0 ? xRight : xLeft, y: top + 50 })
    points.push({ x: i % 2 === 0 ? xLeft : xRight, y: mid })
  })

  ctx = gsap.context(() => {
    gsap.set(follower.value!, { x: points[0]?.x ?? 0, y: points[0]?.y ?? 0 })
    gsap.to(follower.value!, {
      motionPath: {
        path: points,
        curviness: 1.5,
        autoRotate: true,
      },
      ease: 'none',
      scrollTrigger: {
        trigger: '#smooth-content',
        start: 'top top',
        end: 'bottom bottom',
        scrub: 1,
      },
    })
  })
}

onMounted(() => {
  nextTick(() => {
    // Wait for ScrollSmoother to settle DOM positions
    ScrollTrigger.addEventListener('refresh', createTimeline)
    createTimeline()
  })
  window.addEventListener('resize', createTimeline)
})

onUnmounted(() => {
  ctx?.revert()
  ScrollTrigger.removeEventListener('refresh', createTimeline)
  window.removeEventListener('resize', createTimeline)
})
</script>

<template>
  <div ref="follower" class="path-follower hidden lg:block" aria-hidden="true">
    <!-- Compass rose SVG -->
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="12" cy="12" r="10" stroke="#f59e0b" stroke-width="1.5" fill="none" />
      <circle cx="12" cy="12" r="2" fill="#f59e0b" />
      <path d="M12 2 L13 8 L12 6 L11 8 Z" fill="#f59e0b" />
      <path d="M22 12 L16 13 L18 12 L16 11 Z" fill="#d97706" />
      <path d="M12 22 L11 16 L12 18 L13 16 Z" fill="#d97706" />
      <path d="M2 12 L8 11 L6 12 L8 13 Z" fill="#f59e0b" />
    </svg>
  </div>
</template>

<style scoped>
.path-follower {
  position: absolute;
  pointer-events: none;
  z-index: 5;
  filter: drop-shadow(0 0 6px rgba(245, 158, 11, 0.5));
}
</style>
