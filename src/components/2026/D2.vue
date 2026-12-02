<template>
  <span />
</template>

<script lang="ts" setup>
  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  // The never-ending repeat of this string
  const waypointString = 'roygbv'
  const waypoints = waypointString.split('')

  // Map letter to index in this repeat
  const waypointIndices: Record<string, number> = {}
  waypoints.forEach((s, i) => { waypointIndices[s] = i })

  // For each current position, get the "best" next position
  const waypointOrder: Record<string, string[]> = {}
  waypoints.forEach((s, i) => {
    // Circularly assemble the waypoints, put self last, then reverse to get best->worst
    waypointOrder[s] = [...waypoints.slice(i + 1), ...waypoints.slice(0, i), s].reverse()
  })

  // Determine the distance (delta) between the current index and the target
  // Returns delta and new index
  function getDelta (from: number, to: number) {
    if (to === from) {
      return { index: from, delta: waypointString.length }
    } else if (to > from) {
      return { index: to, delta: to - from }
    } else {
      const delta = to + (waypointString.length - from)
      return { index: to, delta }
    }
  }

  const run = () => {
    if (props.input) {
      const program = props.input[0].split('')

      // For part 1, we get the current program letter, determine its index in the waypoint array
      // and depending on the delta between them, decide the distance
      let index = 0
      const pOne = program.map(p => {
        const pIndex = waypointIndices[p]

        const delta = getDelta(index, pIndex)
        index = delta.index
        return delta.delta
      }).reduce((a, b) => a + b, 0)

      // For part 2, we use the pre-calculated "best" letter object to always use the best available
      // option in each step. Take the input and calculate how many letters of each type there are.
      const programLetters: Record<string, number> = {}
      program.forEach(p => { programLetters[p] = (programLetters[p] ?? 0) + 1 })

      let pTwo = 0
      index = 0
      while (true) {
        // Get the best letters (with furthest distance) from starting position
        const bestLetters = waypointOrder[waypoints[index]]
        // Find the first one that's still available in the program
        const bestLetter = bestLetters.find(l => programLetters[l] > 0)

        if (bestLetter) {
          // If there is one, basically do part 1 for one step
          const delta = getDelta(index, waypointIndices[bestLetter])
          pTwo += delta.delta
          index = delta.index
          // Remember to decrease the availability of the letter
          programLetters[bestLetter] = programLetters[bestLetter] - 1
        } else {
          // If there are no more letters left in the program, terminate
          break
        }
      }

      emit('onFinished', pOne, pTwo)
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
