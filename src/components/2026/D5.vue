<template>
  <span />
</template>

<script lang="ts" setup>
  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  let buttons: string[]
  let seen: Set<number>
  let isPartTwo = false

  // Handle the operations
  function applyOp (curr: number, op: string): number {
    let res: number
    if (op.includes('/')) { // Simple floor division
      res = Math.floor(curr / +op.slice(1))
    } else if (op.startsWith('*')) { // Multiplication
      res = curr * +op.slice(1)
    } else if (op.includes('->')) { // Replacement
      const p = op.split('->')
      res = +(`${curr}`.replaceAll(p[0], p[1]))
    } else if (op === 'oct') { // To octal
      res = +(curr.toString(8))
    } else if (op === 'bksp') { // Remove last digit
      res = Math.floor(curr / 10)
    } else { // Append
      res = curr * 10 + (+op)
    }

    // Part 2 check
    return isPartTwo ? (res > 9999 ? curr : res) : res
  }

  // DFS with seen check
  function dfs (curr: number, depth: number): void {
    // Remember as seen
    seen.add(curr)
    if (!isPartTwo && depth > 2) {
      // Part 1 termination, reach depth 3
      return
    }

    for (const b of buttons) {
      // Apply each button
      const next = applyOp(curr, b)
      if (!isPartTwo || !seen.has(next)) {
        // If not part 2 OR not seen, continue
        dfs(next, depth + 1)
      }
    }
  }

  const run = () => {
    if (props.input) {
      // Parse buttons
      buttons = props.input[0].split(' ').map(p => p.replaceAll(/[[\]]/g, ''))

      // Part 1
      seen = new Set<number>()
      dfs(0, 0)
      const pOne = [...seen].reduce((a, b) => a + b)

      // Part 2
      isPartTwo = true
      seen = new Set<number>()
      dfs(0, 0)
      const pTwo = [...seen].reduce((a, b) => a + b)

      emit('onFinished', pOne, pTwo)
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
