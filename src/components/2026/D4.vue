<template>
  <V4 :barcodes="barcodes" />
</template>

<script lang="ts" setup>
  import V4 from '@/components/2026/V4.vue'

  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  const barcodes = computed(() => {
    return (props.input ?? []).map(b => {
      return {
        colors: b.split(''),
        x: 0,
        y: 0,
      }
    })
  })

  function solve (barcode: string) {
    const colors = barcode.split('')

    // For each possible length
    outer: for (let len = 1; len < colors.length; len++) {
      // And each starting position
      for (let s = 0; s < colors.length; s++) {
        // We iterate through the input at the step length
        // and check if the letters at those positions
        // are all the same or '?'
        let curr = s
        let color = colors[s]

        while (curr < colors.length) {
          if (color === '?' && colors[curr] !== '?') {
            // This is the first non-'?' we've seen
            color = colors[curr]
          }
          if (color !== '?' && colors[curr] !== '?' && colors[curr] !== color) {
            // The current color isn't a '?' and it disagrees with
            // the starting color (or first non-'?') we can therefore
            // stop looking as this will not yield a valid result
            continue outer
          }

          // Agreed, move on
          curr += len
        }
      }

      // We get here if no disagreements have been found for this length, return
      return len
    }

    // We get here, if the shortest result is the full length
    return colors.length
  }

  const run = () => {
    if (props.input) {
      const pOne = props.input.map(barcode => solve(barcode)).reduce((a, b) => a + b)
      const pTwo = solve(props.input.join(''))

      emit('onFinished', pOne, pTwo)
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
