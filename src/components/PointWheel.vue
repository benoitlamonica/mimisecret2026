<script setup lang="ts">
import { computed } from 'vue'
import UiButton from '@/components/UiButton.vue'
import {
  wheelSegmentCount,
  wheelSegments,
} from '@/composables/useDailyWheel'

defineProps<{
  spinning: boolean
  disabled: boolean
  rotation: number
}>()

const segments = computed(() => wheelSegments.map((reward, index) => ({
  ...reward,
  index,
  startAngle: index / wheelSegmentCount * 360,
  midpoint: (index + 0.5) / wheelSegmentCount * 360,
  endAngle: (index + 1) / wheelSegmentCount * 360,
})))
const wheelBackground = computed(() => {
  const separatorWidth = 0.8
  return `conic-gradient(${segments.value.map((segment) => {
    const separatorEnd = Math.min(segment.startAngle + separatorWidth, segment.endAngle)
    const segmentColor = segment.index % 2 === 0
      ? 'var(--theme-surface-muted)'
      : 'var(--theme-surface)'
    return `var(--theme-accent) ${segment.startAngle}deg ${separatorEnd}deg, ${segmentColor} ${separatorEnd}deg ${segment.endAngle}deg`
  }).join(', ')})`
})

const emit = defineEmits<{
  spin: []
}>()
</script>

<template>
  <div class="mx-auto w-full max-w-2xl text-center">
    <div
      class="relative mx-auto aspect-square w-full"
      style="--wheel-label-radius: clamp(100px, 35vw, 220px)"
    >
      <span class="absolute -top-3 left-1/2 z-10 -translate-x-1/2 text-3xl text-[#b3262d]">▼</span>
      <div
        :style="{ transform: `rotate(${rotation}deg)`, background: wheelBackground }"
        :class="{ 'point-wheel--spinning': spinning }"
        class="point-wheel relative h-full w-full overflow-hidden rounded-full border-8 border-[#b3262d] shadow-[0_0_50px_rgba(179,38,45,.18)]"
      >
        <div
          v-for="segment in segments"
          :key="segment.index"
          :style="{ transform: `rotate(${segment.midpoint}deg) translateY(calc(-1 * var(--wheel-label-radius))) rotate(${-segment.midpoint}deg)` }"
          class="pointer-events-none absolute left-1/2 top-1/2 flex w-20 -translate-x-1/2 -translate-y-1/2 items-center justify-center text-center text-[#f1f7ff]"
        >
          <span class="font-display text-sm font-bold leading-tight shadow-sm">{{ segment.points }} pts</span>
        </div>
        <div class="absolute left-1/2 top-1/2 h-8 w-8 -translate-x-1/2 -translate-y-1/2 rounded-full border-4 border-[#78c8f2] bg-[#f7fbff]"></div>
      </div>
    </div>
    <UiButton
      class="mt-8"
      :disabled="disabled || spinning"
      @click="emit('spin')"
    >
      {{ spinning ? 'La roue tourne…' : disabled ? 'Aucune roue disponible' : 'Lancer la roue' }}
    </UiButton>
  </div>
</template>
