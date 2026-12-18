<script setup lang="ts">
/**
 * "Lights off" night overlay + Christmas string lights over the viewport.
 * Purely decorative: pointer-events are off so the editor stays usable.
 */
const COLORS = ['#ff3b3b', '#ffd23f', '#3bff6a', '#3bb5ff', '#ff5ce1', '#ff9f1c']

/** Bulbs along one sagging strand, as % positions across its width. */
function strand(count: number, sag: number) {
  return Array.from({ length: count }, (_, i) => {
    const t = (i + 0.5) / count
    return {
      x: t * 100,
      // Parabola: 0 at the ends, `sag` px in the middle.
      y: 4 * sag * t * (1 - t),
      color: COLORS[i % COLORS.length],
      delay: `${((i * 0.37) % 1.6).toFixed(2)}s`,
    }
  })
}

const top = strand(28, 26)
const side = strand(14, 18)
</script>

<template>
  <div class="xmas" aria-hidden="true">
    <div class="xmas__night" />

    <!-- Top strand -->
    <div class="xmas__strand xmas__strand--top">
      <svg class="xmas__wire" viewBox="0 0 100 40" preserveAspectRatio="none">
        <path d="M0,0 Q50,52 100,0" />
      </svg>
      <span
        v-for="(b, i) in top"
        :key="'t' + i"
        class="xmas__bulb"
        :style="{ left: b.x + '%', top: b.y + 'px', '--c': b.color, animationDelay: b.delay }"
      />
    </div>

    <!-- Side strands (rotated copies of the same strand) -->
    <div v-for="pos in ['left', 'right']" :key="pos" :class="['xmas__strand', 'xmas__strand--' + pos]">
      <svg class="xmas__wire" viewBox="0 0 100 40" preserveAspectRatio="none">
        <path d="M0,0 Q50,36 100,0" />
      </svg>
      <span
        v-for="(b, i) in side"
        :key="pos + i"
        class="xmas__bulb"
        :style="{ left: b.x + '%', top: b.y + 'px', '--c': b.color, animationDelay: b.delay }"
      />
    </div>

    <!-- A few snowflakes -->
    <span
      v-for="n in 40"
      :key="'s' + n"
      class="xmas__snow"
      :style="{
        left: ((n * 37) % 100) + '%',
        animationDuration: 6 + (n % 7) + 's',
        animationDelay: -((n * 0.9) % 10) + 's',
        opacity: 0.4 + (n % 5) / 10,
      }"
    />
  </div>
</template>

<style scoped>
.xmas {
  position: fixed;
  inset: 0;
  z-index: 1000;
  pointer-events: none;
  overflow: hidden;
  animation: xmas-fade-in 1.2s ease-out;
}

/* Lights off: a navy "night" multiplied over the page, darker at the edges. */
.xmas__night {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 40%, rgba(40, 50, 110, 0.55), rgba(5, 8, 30, 0.88) 75%);
  mix-blend-mode: multiply;
}

.xmas__strand {
  position: absolute;
  height: 40px;
}
.xmas__strand--top {
  top: 0;
  left: 0;
  right: 0;
}
.xmas__strand--left,
.xmas__strand--right {
  width: 100vh;
  top: 0;
}
.xmas__strand--left {
  left: 0;
  transform-origin: top left;
  transform: rotate(90deg) scaleY(-1);
}
.xmas__strand--right {
  right: 0;
  transform-origin: top right;
  transform: rotate(-90deg) scaleY(-1);
}

.xmas__wire {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}
.xmas__wire path {
  fill: none;
  stroke: #1d2a1d;
  stroke-width: 2;
  vector-effect: non-scaling-stroke;
}

.xmas__bulb {
  position: absolute;
  width: 10px;
  height: 16px;
  margin-left: -5px;
  border-radius: 50% 50% 50% 50% / 40% 40% 60% 60%;
  background: var(--c);
  box-shadow:
    0 0 6px 2px var(--c),
    0 0 18px 6px color-mix(in srgb, var(--c) 60%, transparent);
  animation: xmas-twinkle 1.6s ease-in-out infinite alternate;
}
/* Socket */
.xmas__bulb::before {
  content: '';
  position: absolute;
  top: -4px;
  left: 2px;
  width: 6px;
  height: 5px;
  border-radius: 1px;
  background: #2a2a2a;
}

.xmas__snow {
  position: absolute;
  top: -10px;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 4px #fff;
  animation: xmas-fall linear infinite;
}

@keyframes xmas-twinkle {
  from {
    opacity: 1;
    filter: brightness(1.2);
  }
  to {
    opacity: 0.35;
    filter: brightness(0.7);
  }
}
@keyframes xmas-fall {
  to {
    transform: translate(30px, 105vh);
  }
}
@keyframes xmas-fade-in {
  from {
    opacity: 0;
  }
}
</style>
