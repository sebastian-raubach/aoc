<template>
  <span />
</template>

<script lang="ts" setup>
  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  function run () {
    if (props.input) {
      let seed: string[] = props.input[0].split(': ')[1].split('')
      const pStart = +props.input[1].split(': ')[1]
      const length = +props.input[2].split(': ')[1]

      let i = 0
      while (seed.length < pStart + length) {
        seed = seed.concat(seed.slice(i, 2 * i + 1).reverse())
        i++
      }

      let pTwo = ''
      const joined = props.input[0].split(': ')[1]
      for (let i = 0; i < length; i++) {
        pTwo += perm(joined, 100000000000000 + pStart + i - 1)
      }

      emit('onFinished', seed.slice(pStart - 1, pStart - 1 + length).join(''), pTwo)
    }
  }

  // MAFTHS
  function perm (seed: string, st: number): string {
    const slen = seed.length

    // Easy termination criterion
    if (st < slen) {
      return seed.at(st) ?? ''
    }

    // Find which expansion chunk (step n = 0, 1, 2, ...) contains index `st`.
    // Each step n adds (n + 1) characters, so cumulative added length is
    // n(n + 1)/2. Solving slen + n(n + 1)/2 <= st for n gives
    const n = Math.floor(-0.5 + Math.pow(0.25 - 2.0 * (-st + slen), 0.5))

    // Find the exact ending index of chunk `n` in the combined sequence.
    // After step n finishes, total length is slen + (n + 1)(n + 2)/2,
    // so the last index belonging to chunk n is one less than that.
    const endsAt = slen + Math.ceil(((n + 1) * (n + 2)) / 2) - 1

    // Measure how far `st` is from the end of chunk `n`.
    // Because chunk `n` was reversed when appended, reading from the end
    // of chunk `n` (idxInPerm = 0) corresponds to the *start* of the source
    // window that was copied at step `n`.
    const idxInPerm = endsAt - st

    // Map back to the source index before step `n` reversed it.
    // At step `n`, `n` characters had already been shifted off the front,
    // so the source window started at index `n` and ran forward by `idxInPerm`.
    return perm(seed, n + idxInPerm)
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
