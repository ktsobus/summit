<script setup lang="ts">
import { onMounted, onUnmounted } from 'vue'
import { gsap } from 'gsap'

let ctx: gsap.Context

onMounted(() => {
  ctx = gsap.context(() => {
    // Set initial positions for text elements
    gsap.set(['.hero-tagline', '.hero-title', '.hero-subtitle'], { y: 30 })

    // Staggered entry sequence
    const tl = gsap.timeline({ delay: 1.2 })
    tl.to('.hero-tagline', { opacity: 1, y: 0, duration: 0.8, ease: 'power3.out' })
      .to('.hero-title', { opacity: 1, y: 0, duration: 1.2, ease: 'power3.out' }, '-=0.4')
      .to('.hero-subtitle', { opacity: 1, y: 0, duration: 1, ease: 'power3.out' }, '-=0.6')
      .to('.scroll-cue', { opacity: 1, duration: 0.8, ease: 'power2.out' }, '-=0.3')
  })
})

onUnmounted(() => {
  ctx?.revert()
})
</script>

<template>
  <section id="hero" class="hero-section">
    <!-- Layer 0: Sky gradient -->
    <div class="sky-layer" data-speed="0.95" aria-hidden="true"></div>

    <!-- Layer 1: Stars -->
    <div class="stars-layer" data-speed="0.92" aria-hidden="true"></div>

    <!-- Layer 2: Distant mountain range -->
    <div class="mountain-far-layer" data-speed="0.85" aria-hidden="true">
      <svg class="absolute bottom-0 w-full" viewBox="0 0 1440 600" preserveAspectRatio="none">
        <polygon fill="#1a2744" opacity="0.5"
          points="0,600 0,450 100,380 200,420 350,300 500,370 650,280 800,340 950,250 1100,320 1250,270 1400,350 1440,310 1440,600"/>
      </svg>
    </div>

    <!-- Layer 3: Mid mountain range -->
    <div class="mountain-mid-layer" data-speed="0.75" aria-hidden="true">
      <svg class="absolute bottom-0 w-full" viewBox="0 0 1440 600" preserveAspectRatio="none">
        <defs>
          <linearGradient id="midMtnGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#2a3a5c"/>
            <stop offset="100%" stop-color="#0f172a"/>
          </linearGradient>
        </defs>
        <polygon fill="url(#midMtnGrad)"
          points="0,600 0,400 60,370 180,420 300,310 420,380 540,260 620,350 720,220 840,300 960,240 1080,310 1180,200 1300,280 1380,250 1440,290 1440,600"/>
      </svg>
    </div>

    <!-- Layer 4: Snow caps -->
    <div class="snowcap-layer" data-speed="0.75" aria-hidden="true">
      <svg class="absolute bottom-0 w-full" viewBox="0 0 1440 600" preserveAspectRatio="none">
        <polygon fill="rgba(240,244,255,0.3)" points="720,220 700,250 740,250"/>
        <polygon fill="rgba(240,244,255,0.25)" points="1180,200 1160,230 1200,230"/>
        <polygon fill="rgba(240,244,255,0.2)" points="540,260 520,285 560,285"/>
        <polygon fill="rgba(240,244,255,0.15)" points="300,310 280,335 320,335"/>
      </svg>
    </div>

    <!-- Layer 5: Sunset glow at horizon -->
    <div class="glow-layer" data-speed="0.80" aria-hidden="true"></div>

    <!-- Layer 6: Fog / mist band -->
    <div class="fog-layer" data-speed="0.60" aria-hidden="true"></div>

    <!-- Layer 7: Foreground silhouette ridge -->
    <div class="silhouette-layer" data-speed="0.40" aria-hidden="true">
      <svg class="absolute bottom-0 w-full" viewBox="0 0 1440 400" preserveAspectRatio="none">
        <polygon fill="#0f172a"
          points="0,400 0,320 80,280 160,310 240,260 320,290 400,220 480,270 560,200 640,250
                  720,180 800,230 880,160 960,210 1040,150 1120,190 1200,130 1280,170 1360,140 1440,180 1440,400"/>
      </svg>
    </div>

    <!-- Layer 8: Text overlay -->
    <div class="text-layer" data-speed="0.50">
      <p class="hero-tagline text-sm md:text-base tracking-[0.3em] uppercase text-amber-400 font-medium mb-4 opacity-0">
        Elevation 4,392m
      </p>
      <h1 class="hero-title text-6xl md:text-7xl lg:text-9xl font-bold tracking-tight text-white drop-shadow-lg opacity-0">
        Feel the Mountain
      </h1>
      <p class="hero-subtitle mt-4 text-lg md:text-xl text-slate-300 drop-shadow-md opacity-0">
        Carve through powder. Chase the horizon.
      </p>
      <div class="scroll-cue mt-16 flex flex-col items-center gap-2 opacity-0">
        <span class="text-xs tracking-widest uppercase text-slate-400">Scroll</span>
        <div class="w-px h-12 bg-gradient-to-b from-slate-400 to-transparent scroll-line"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-section {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.sky-layer,
.stars-layer,
.mountain-far-layer,
.mountain-mid-layer,
.snowcap-layer,
.glow-layer,
.fog-layer,
.silhouette-layer,
.text-layer {
  position: absolute;
  inset: 0;
  will-change: transform;
}

.sky-layer {
  background: linear-gradient(
    to bottom,
    #050810 0%,
    #0a1628 30%,
    #152244 55%,
    #1a2744 70%,
    #2a3a5c 100%
  );
}

.stars-layer {
  background-image:
    radial-gradient(1px 1px at 10% 15%, rgba(255,255,255,0.7), transparent),
    radial-gradient(1px 1px at 25% 8%, rgba(255,255,255,0.5), transparent),
    radial-gradient(1.5px 1.5px at 40% 20%, rgba(255,255,255,0.8), transparent),
    radial-gradient(1px 1px at 55% 5%, rgba(255,255,255,0.6), transparent),
    radial-gradient(1px 1px at 70% 18%, rgba(255,255,255,0.4), transparent),
    radial-gradient(1.5px 1.5px at 85% 12%, rgba(255,255,255,0.7), transparent),
    radial-gradient(1px 1px at 15% 30%, rgba(255,255,255,0.3), transparent),
    radial-gradient(1px 1px at 60% 25%, rgba(255,255,255,0.5), transparent),
    radial-gradient(1px 1px at 90% 28%, rgba(255,255,255,0.6), transparent),
    radial-gradient(2px 2px at 35% 3%, rgba(255,255,255,0.9), transparent),
    radial-gradient(1px 1px at 78% 7%, rgba(255,255,255,0.4), transparent),
    radial-gradient(1px 1px at 5% 22%, rgba(255,255,255,0.5), transparent);
  pointer-events: none;
}

.mountain-far-layer { z-index: 1; pointer-events: none; }
.mountain-mid-layer { z-index: 1; pointer-events: none; }
.snowcap-layer { z-index: 1; pointer-events: none; }

.glow-layer {
  z-index: 1;
  background: linear-gradient(
    to bottom,
    transparent 50%,
    rgba(245, 158, 11, 0.06) 65%,
    rgba(249, 115, 22, 0.1) 75%,
    rgba(245, 158, 11, 0.05) 85%,
    transparent 95%
  );
  pointer-events: none;
}

.fog-layer {
  z-index: 2;
  background: linear-gradient(
    to bottom,
    transparent 40%,
    rgba(255, 255, 255, 0.03) 55%,
    rgba(255, 255, 255, 0.06) 65%,
    rgba(255, 255, 255, 0.03) 75%,
    transparent 85%
  );
  pointer-events: none;
}

.silhouette-layer { z-index: 3; pointer-events: none; }

.text-layer {
  z-index: 4;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  pointer-events: none;
  padding: 0 1.5rem;
}

@keyframes scrollPulse {
  0%, 100% { opacity: 1; transform: scaleY(1); }
  50% { opacity: 0.4; transform: scaleY(0.6); }
}

.scroll-line {
  animation: scrollPulse 2s ease-in-out infinite;
  transform-origin: top;
}
</style>
