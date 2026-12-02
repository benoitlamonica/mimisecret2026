<script setup lang="ts">
type Variant = 'primary' | 'secondary' | 'ghost'

const props = withDefaults(defineProps<{
  variant?: Variant
  href?: string
  type?: 'button' | 'submit' | 'reset'
  disabled?: boolean
}>(), {
  variant: 'primary',
  type: 'button',
  disabled: false,
})

const variantClasses: Record<Variant, string> = {
  primary: 'bg-[var(--theme-primary)] text-[var(--theme-secondary)] shadow-[0_10px_30px_rgba(179,38,45,.18)] hover:bg-[var(--theme-primary-dark)]',
  secondary: 'border border-[var(--theme-primary)]/30 text-[var(--theme-primary)] hover:bg-[var(--theme-primary)] hover:text-[var(--theme-secondary)]',
  ghost: 'text-[var(--theme-primary)] underline decoration-[var(--theme-primary)]/40 underline-offset-8 hover:text-[var(--theme-primary-dark)]',
}

const classes = () => variantClasses[props.variant]
</script>

<template>
  <a
    v-if="href"
    :href="href"
    :class="classes()"
    class="inline-flex items-center justify-center rounded-full px-5 py-3 text-sm font-bold transition hover:-translate-y-0.5"
  >
    <slot />
  </a>
  <button
    v-else
    :type="type"
    :disabled="disabled"
    :class="classes()"
    class="inline-flex items-center justify-center rounded-full px-5 py-3 text-sm font-bold transition hover:-translate-y-0.5 disabled:cursor-not-allowed disabled:opacity-50"
  >
    <slot />
  </button>
</template>
