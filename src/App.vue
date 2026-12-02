<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import CardDetailModal from '@/components/CardDetailModal.vue'
import { useStellarUnlock } from '@/composables/useStellarUnlock'

const { unlockedCard } = useStellarUnlock()
const scrollY = ref(0)
let scrollFrame: number | undefined

function updateParallax() {
  scrollFrame = undefined
  scrollY.value = window.scrollY
}

function handleScroll() {
  if (scrollFrame === undefined) scrollFrame = window.requestAnimationFrame(updateParallax)
}

onMounted(() => window.addEventListener('scroll', handleScroll, { passive: true }))
onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
  if (scrollFrame !== undefined) window.cancelAnimationFrame(scrollFrame)
})
</script>

<template>
  <div
    class="magic-sky"
    aria-hidden="true"
  >
    <span
      v-for="star in 24"
      :key="star"
      class="magic-star"
      :style="{
        '--star-left': `${(star * 41) % 100}%`,
        '--star-top': `${(star * 67) % 100}%`,
        '--star-size': `${8 + (star % 4) * 3}px`,
        '--star-delay': `${(star % 7) * -0.8}s`,
        '--star-duration': `${3 + (star % 4)}s`,
      }"
    >✦</span>
    <div
      class="magic-sleigh"
      :style="{ transform: `translate3d(${scrollY * 0.16}px, ${scrollY * 0.035}px, 0)` }"
    >
      <span class="magic-sleigh__trail">✦　·　✧　·　✦</span>
      <span class="magic-sleigh__icon">🛷</span>
    </div>
  </div>
  <RouterView />
  <CardDetailModal
    v-if="unlockedCard"
    v-model="unlockedCard"
    :card="unlockedCard"
    :message="`You've unlocked ${unlockedCard.name}`"
  />
</template>

<style scoped></style>
