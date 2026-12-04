<template>
  <v-row>
    <v-col cols="12" lg="6" v-if="p1Viz.length > 0">
      <V3 :trees="trees" :rects="p1Viz" :width="width" :height="height" />
    </v-col>
    <v-col cols="12" lg="6" v-if="p2Viz.length > 0">
      <V3 :trees="trees" :rects="p2Viz" :width="width" :height="height" />
    </v-col>
  </v-row>
</template>

<script lang="ts" setup>
  import V3, { type Square } from '@/components/2026/V3.vue'
  import { Position2d } from '@/plugins/types/Position2d'

  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  const trees = ref<Position2d[]>([])
  const p1Viz = ref<Square[]>([])
  const p2Viz = ref<Square[]>([])

  let width = 0
  let height = 0

  function findSquares (grid: Set<string>) {
    let count = 0

    const rects: Square[] = []
    // Iterate the trees
    trees.value?.forEach(t => {
      const x = t.x
      const y = t.y
      // Calculate max possible distance in both dimensions from here
      const md = Math.min(width - x, height - y)
      for (let d = 1; d < md; d++) {
        // Check for each of these distances if there's a square starting here
        if (grid.has(`${x + d}|${y}`) && grid.has(`${x + d}|${y + d}`) && grid.has(`${x}|${y + d}`)) {
          count++
          rects.push({ x, y, dx: d, dy: 0 })
        }
      }
    })

    return { count, rects }
  }

  function findRotatedSquares (grid: Set<string>) {
    let count = 0

    const rects: Square[] = []
    // Iterate the trees
    trees.value?.forEach(t => {
      const x = t.x
      const y = t.y
      // Calculate max deltas in both directions
      const mx = width - x
      const my = height - y

      // Start both deltas at 1 to skip non-rotated squares
      for (let dx = 1; dx < mx; dx++) {
        for (let dy = 1; dy < my; dy++) {
          // Calculate the other three corner points
          const tr = [x + dx, y + dy]
          const br = [tr[0] - dy, tr[1] + dx]
          const bl = [x - dy, y + dx]
          // Check for tree
          if (grid.has(`${tr[0]}|${tr[1]}`) && grid.has(`${br[0]}|${br[1]}`) && grid.has(`${bl[0]}|${bl[1]}`)) {
            count++

            rects.push({ x, y, dx, dy })
          }
        }
      }
    })

    return { count, rects }
  }

  const run = () => {
    if (props.input) {
      height = props.input.length
      width = props.input[0].length

      // Parse input into a set of tree positions
      const grid = new Set<string>()
      const ts: Position2d[] = []
      props.input.forEach((r, y) => {
        const parts = r.split('')
        parts.forEach((c, x) => {
          if (c === '#') {
            grid.add(`${x}|${y}`)
            ts.push({ x, y })
          }
        })
      })

      trees.value = ts

      const pOne = findSquares(grid)
      const pTwo = findRotatedSquares(grid)

      p1Viz.value = pOne.rects
      p2Viz.value = pOne.rects.concat(pTwo.rects)

      emit('onFinished', pOne.count, pOne.count + pTwo.count)
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
