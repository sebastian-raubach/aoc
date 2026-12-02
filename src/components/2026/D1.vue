<template>
  <span />
</template>

<script lang="ts" setup>
  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  interface Count {
    n: number
    count: number
  }

  const run = () => {
    if (props.input) {
      const counts: Record<number, Count> = {}
      props.input.forEach((s: string) => {
        const n = +s

        const count = counts[n] ?? { count: 0, n }
        count.count++
        counts[n] = count
      })

      const sorted = Object.values(counts).sort((a, b) => b.count - a.count)

      emit('onFinished', sorted.slice(0, 3).reduce((a, b) => a * b.n, 1), sorted.slice(-3).reduce((a, b) => a * b.n, 1))
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
