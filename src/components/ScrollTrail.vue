<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'

const trailPath = ref<SVGPathElement | null>(null)
const svgEl = ref<SVGSVGElement | null>(null)
let ctx: gsap.Context

onMounted(() => {
  if (!trailPath.value || !svgEl.value) return

  const totalHeight = document.documentElement.scrollHeight
  svgEl.value.setAttribute('viewBox', `0 0 200 ${totalHeight}`)
  svgEl.value.style.height = `${totalHeight}px`

  // Generate a winding S-curve path spanning the full page height
  const segmentHeight = totalHeight / 8
  let d = `M 100 0`
  for (let i = 0; i < 8; i++) {
    const y1 = i * segmentHeight + segmentHeight * 0.33
    const y2 = i * segmentHeight + segmentHeight * 0.66
    const yEnd = (i + 1) * segmentHeight
    const cx = i % 2 === 0 ? 30 : 170
    d += ` C ${cx} ${y1}, ${200 - cx} ${y2}, ${i % 2 === 0 ? 160 : 40} ${yEnd}`
  }
  trailPath.value.setAttribute('d', d)

  ctx = gsap.context(() => {
    gsap.set(trailPath.value!, { drawSVG: '0%' })
    gsap.to(trailPath.value!, {
      drawSVG: '100%',
      ease: 'none',
      scrollTrigger: {
        start: 0,
        end: 'max',
        scrub: 1,
      },
    })
  })
})

onUnmounted(() => {
  ctx?.revert()
})
</script>

<template>
  <div class="scroll-trail hidden md:block" aria-hidden="true">
    <svg ref="svgEl" xmlns="http://www.w3.org/2000/svg" class="w-full" preserveAspectRatio="none">
      <defs>
        <linearGradient id="trailGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#f59e0b" />
          <stop offset="50%" stop-color="#d97706" />
          <stop offset="100%" stop-color="#f59e0b" />
        </linearGradient>
      </defs>
      <path
        ref="trailPath"
        fill="none"
        stroke="url(#trailGrad)"
        stroke-width="2"
        stroke-linecap="round"
      />
    </svg>
  </div>
</template>

<style scoped>
.scroll-trail {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
  opacity: 0.4;
}
</style>
