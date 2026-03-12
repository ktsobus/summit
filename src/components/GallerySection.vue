<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'

const vistas = [
  {
    title: 'Golden Dawn',
    subtitle: 'First light on the eastern ridge',
    span: 'md:row-span-2',
    bg: 'linear-gradient(to bottom, #1a0a2e 0%, #4a1942 25%, #c2544d 50%, #f4a261 70%, #e9c46a 85%, #264653 100%)',
    silhouetteColor: '#1a0a2e',
    silhouettePoints: '0,100 0,60 50,40 100,55 150,30 200,50 250,25 300,45 350,35 400,50 400,100',
  },
  {
    title: 'Arctic Twilight',
    subtitle: 'Blue hour at altitude',
    span: '',
    bg: 'linear-gradient(to bottom, #0c1445 0%, #1a3a6a 40%, #4a8bb5 70%, #6bb5c9 85%, #0f172a 100%)',
    silhouetteColor: '#0c1445',
    silhouettePoints: '0,100 0,50 60,35 120,55 180,25 240,45 300,30 360,50 400,40 400,100',
  },
  {
    title: 'Northern Lights',
    subtitle: 'Aurora above the glacier',
    span: '',
    bg: 'linear-gradient(to bottom, #0a0e1a 0%, #0d2818 30%, #1a5c3a 50%, rgba(45,212,191,0.25) 65%, #0a0e1a 100%)',
    silhouetteColor: '#0a0e1a',
    silhouettePoints: '0,100 0,55 40,40 100,50 160,30 220,48 280,28 340,42 400,35 400,100',
  },
  {
    title: 'Blood Moon Rise',
    subtitle: 'Lunar glow over the summit',
    span: '',
    bg: 'linear-gradient(to bottom, #0a0e1a 0%, #1a1a2e 30%, #2d1b2e 55%, #5c2d3e 75%, #0f172a 100%)',
    silhouetteColor: '#0a0e1a',
    silhouettePoints: '0,100 0,65 80,45 160,60 240,35 320,55 400,42 400,100',
  },
  {
    title: 'Storm Front',
    subtitle: 'Clouds rolling through the pass',
    span: 'md:row-span-2',
    bg: 'linear-gradient(to bottom, #1a1a2e 0%, #2a2a3e 30%, #4a4a5a 50%, #6a6a7a 65%, #3a3a4a 80%, #1a1a2e 100%)',
    silhouetteColor: '#1a1a2e',
    silhouettePoints: '0,100 0,50 70,38 140,52 210,28 280,48 350,32 400,45 400,100',
  },
  {
    title: 'Alpine Lake',
    subtitle: 'Still waters at 3,200m',
    span: '',
    bg: 'linear-gradient(to bottom, #1a2744 0%, #2a4a6a 35%, #4a7a9a 55%, #3a6a8a 60%, #4a7a9a 65%, #2a4a6a 80%, #1a2744 100%)',
    silhouetteColor: '#1a2744',
    silhouettePoints: '0,100 0,45 50,35 120,48 200,28 280,42 350,30 400,38 400,100',
  },
]

interface TiltQuickTo {
  rotateX: gsap.QuickToFunc
  rotateY: gsap.QuickToFunc
  innerX: gsap.QuickToFunc
  innerY: gsap.QuickToFunc
}

const cardRefs = ref<HTMLElement[]>([])
const tiltMap = new Map<HTMLElement, TiltQuickTo>()

let ctx: gsap.Context

onMounted(() => {
  ctx = gsap.context(() => {
    gsap.from('.gallery-header', {
      opacity: 0,
      y: 30,
      duration: 0.8,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.gallery-header', start: 'top 80%' },
    })

    gsap.from('.vista-card', {
      opacity: 0,
      y: 60,
      scale: 0.9,
      duration: 0.7,
      stagger: 0.12,
      ease: 'power3.out',
      scrollTrigger: { trigger: '.vista-card', start: 'top 85%' },
    })

    // 3D tilt quickTo instances per card
    cardRefs.value.forEach((card) => {
      const inner = card.querySelector('.card-inner') as HTMLElement
      if (!inner) return
      tiltMap.set(card, {
        rotateX: gsap.quickTo(card, 'rotateX', { duration: 0.4, ease: 'power3' }),
        rotateY: gsap.quickTo(card, 'rotateY', { duration: 0.4, ease: 'power3' }),
        innerX: gsap.quickTo(inner, 'x', { duration: 0.4, ease: 'power3' }),
        innerY: gsap.quickTo(inner, 'y', { duration: 0.4, ease: 'power3' }),
      })
    })
  })
})

onUnmounted(() => {
  ctx?.revert()
})

function onPointerMove(e: PointerEvent, card: HTMLElement) {
  if (e.pointerType === 'touch') return
  const qt = tiltMap.get(card)
  if (!qt) return
  const rect = card.getBoundingClientRect()
  const nx = (e.clientX - rect.left) / rect.width - 0.5
  const ny = (e.clientY - rect.top) / rect.height - 0.5
  qt.rotateY(nx * 24)
  qt.rotateX(-ny * 24)
  qt.innerX(nx * 20)
  qt.innerY(ny * 20)
}

function onPointerLeave(card: HTMLElement) {
  const qt = tiltMap.get(card)
  if (!qt) return
  qt.rotateX(0)
  qt.rotateY(0)
  qt.innerX(0)
  qt.innerY(0)
}
</script>

<template>
  <section
    id="gallery"
    class="relative py-32 md:py-40 overflow-hidden"
    style="background: linear-gradient(to bottom, #0f172a 0%, #1a2744 15%, #1a2744 100%)"
  >
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-12">
      <!-- Section header -->
      <div class="gallery-header text-center mb-16">
        <p class="text-amber-400 text-sm tracking-[0.25em] uppercase font-medium mb-3">Gallery</p>
        <h2 class="text-4xl md:text-5xl lg:text-6xl font-bold text-white">
          Mountain Vistas
        </h2>
        <p class="mt-4 text-slate-400 max-w-xl mx-auto">
          Each view captured in gradient and geometry. No photograph needed.
        </p>
      </div>

      <!-- Masonry grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 auto-rows-[200px] md:auto-rows-[220px]">
        <div
          v-for="(vista, i) in vistas"
          :key="i"
          :ref="(el) => { if (el) cardRefs[i] = el as HTMLElement }"
          class="vista-card rounded-2xl overflow-hidden relative group cursor-pointer"
          :class="[vista.span]"
          style="perspective: 800px"
          data-lag="0.1"
          @pointermove="onPointerMove($event, cardRefs[i])"
          @pointerleave="onPointerLeave(cardRefs[i])"
        >
          <div class="card-inner absolute inset-0">
            <!-- CSS gradient landscape -->
            <div class="absolute inset-0" :style="{ background: vista.bg }"></div>

            <!-- Mountain silhouette -->
            <svg class="absolute bottom-0 w-full h-1/3" viewBox="0 0 400 100" preserveAspectRatio="none">
              <polygon :fill="vista.silhouetteColor" :points="vista.silhouettePoints" />
            </svg>

            <!-- Hover overlay -->
            <div class="absolute inset-0 bg-black/0 group-hover:bg-black/30 transition-all duration-500 flex items-end p-6">
              <div class="translate-y-4 opacity-0 group-hover:translate-y-0 group-hover:opacity-100 transition-all duration-500">
                <h3 class="text-lg font-semibold text-white">{{ vista.title }}</h3>
                <p class="text-sm text-slate-300 mt-1">{{ vista.subtitle }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.vista-card {
  min-height: 200px;
  transform-style: preserve-3d;
}
.vista-card:hover {
  z-index: 2;
}
</style>
