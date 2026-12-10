<template>
  <v-row v-if="vizGrids">
    <v-col cols="12" lg="6">
      <V10
        :grid="grid"
        :paths="pOnePaths[index]"
        v-for="(grid, index) in vizGrids"
        :key="`grid-1-${index}`"
      />
    </v-col>
    <v-col cols="12" lg="6">
      <V10
        :grid="grid"
        :paths="pTwoPaths[index]"
        v-for="(grid, index) in vizGrids"
        :key="`grid-2-${index}`"
      />
    </v-col>
  </v-row>
</template>

<script lang="ts" setup>
  import { Position2d } from '@/plugins/types/Position2d'
  import { PriorityQueue } from '@datastructures-js/priority-queue'
  import V10, { Grid } from './V10.vue'

  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  const vizGrids = ref<Grid[]>([])
  const pOnePaths = ref<Position2d[][][]>([])
  const pTwoPaths = ref<Position2d[][][]>([])

  function run () {
    if (props.input) {
      const grids: Grid[] = []
      pOnePaths.value = []
      pTwoPaths.value = []

      let grid: Grid = { width: 0, height: 0, grid: {}, paths: [] }
      let y = 0
      props.input.forEach(i => {
        if (i.length === 0) {
          grid.height = y
          grids.push(grid)
          grid = { width: 0, height: 0, grid: {}, paths: [] }
          y = 0
        } else {
          const parts = i.split('')
          grid.width = parts.length
          parts.forEach((p, x) => {
            grid.grid[toKey({ x, y })] = p
          })
          y++
        }
      })
      grid.height = y
      grids.push(grid)

      // Solve each vertical grid individually
      const pOne = grids.map(g => {
        const res = solve(g, 1)
        pOnePaths.value.push(g.paths)
        return res
      }).reduce((a, b) => a * b, 1)

      grids.forEach(g => { g.paths = [] })
      const pTwo = grids.map(g => {
        const res = solve(g, 2)
        pTwoPaths.value.push(g.paths)
        return res
      }).reduce((a, b) => a * b, 1)

      vizGrids.value = grids

      nextTick(() => emit('onFinished', pOne, pTwo))
    }
  }

  function solve (grid: Grid, part: 1 | 2) {
    // Locate robots and shelters (we know they are top left and bottom right,
    // so parsing them like this is fine)
    const robots: Position2d[] = []
    const shelters: Position2d[] = []
    for (let y = 0; y < grid.height; y++) {
      for (let x = 0; x < grid.width; x++) {
        const cell = grid.grid[toKey({ x, y })]
        if (cell === '@') {
          robots.push({ x, y })
        } else if (cell === 'S') {
          shelters.push({ x, y })
        }
      }
    }

    // Then solve each "part" of this grid
    if (part === 1) {
      return robots.map((r, i) => {
        solveIndividually(r, shelters[i], grid)
        return grid.paths.at(-1) ?? []
      }).reduce((a, b) => a + b.length - 1, 0)
    } else {
      return solveTogether(robots, shelters, grid)
    }
  }

  const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]]
  const toKey = (p: Position2d): string => `${p.x}|${p.y}`

  interface Position extends Position2d {
    path: Position2d[]
  }

  interface AStarState {
    positions: Position2d[]
    g: number
    h: number
  }

  interface ParentStep {
    prevKey: string | null
    positions: Position2d[]
  }

  function solveTogether (start: Position2d[], end: Position2d[], grid: Grid): number {
    const shelterDists = computeShelterDistances(grid, end)

    // The maximum of all "ideal" paths to the shelter
    const heuristic = (positions: Position2d[]) => Math.max.apply(null, positions.map((p, i) => shelterDists[i][toKey(p)] ?? Infinity))

    const bestG = new Map<string, number>()
    // Mapping to more efficiently get the path
    const parents = new Map<string, ParentStep>()
    // Adjusted priority that incorporates heuristic based on shortest ideal path
    const queue = new PriorityQueue<AStarState>((a, b) => (a.g + a.h) - (b.g + b.h) || b.g - a.g)

    const startKey = start.map(toKey).join(';')
    bestG.set(startKey, 0)
    parents.set(startKey, { prevKey: null, positions: start })
    queue.enqueue({ positions: start, g: 0, h: heuristic(start) })

    while (queue.size() > 0) {
      const curr = queue.dequeue()!
      const currKey = curr.positions.map(toKey).join(';')

      if (curr.g > (bestG.get(currKey) ?? Infinity)) {
        // We've reached this point more efficiently before
        continue
      }

      // Check if we've reached the shelter for each robot
      if (curr.positions.every((p, i) => p.x === end[i].x && p.y === end[i].y)) {
        // Reconstruct the timeline of positions from start to goal
        const timeline: Position2d[][] = []
        let walkKey: string | null = currKey

        while (walkKey !== null) {
          const entry: ParentStep = parents.get(walkKey)!
          timeline.push(entry.positions)
          walkKey = entry.prevKey
        }

        timeline.reverse()

        // Transpose into one Position2d[] path per robot (matching Part 1's grid.paths format)
        grid.paths = start.map((_, robotIdx) =>
          timeline.map(stepPositions => stepPositions[robotIdx]),
        )

        return curr.g
      }

      const nextG = curr.g + 1

      for (const d of directions) {
        let moved = false
        const nextPositions: Position2d[] = curr.positions.map(p => {
          const pos: Position2d = { x: p.x + d[0], y: p.y + d[1] }
          const cell = grid.grid[toKey(pos)]
          if (cell === undefined || cell === '#') {
            return p
          }
          moved = true
          return pos
        })

        const nextH = heuristic(nextPositions)

        if (!moved || nextH === Infinity) {
          continue
        }

        const key = nextPositions.map(toKey).join(';')
        if (nextG < (bestG.get(key) ?? Infinity)) {
          // New best found
          bestG.set(key, nextG)
          parents.set(key, { prevKey: currKey, positions: nextPositions })
          queue.enqueue({ positions: nextPositions, g: nextG, h: nextH })
        }
      }
    }

    return 0
  }

  // Find the shortest distance from each not to the shelter. This could probably be done as part of p1, but hey...
  function computeShelterDistances (grid: Grid, shelters: Position2d[]): Record<string, number>[] {
    return shelters.map(shelter => {
      const dist: Record<string, number> = {}
      const startKey = toKey(shelter)
      dist[startKey] = 0
      const bfsQueue: Position2d[] = [shelter]

      let head = 0
      while (head < bfsQueue.length) {
        const curr = bfsQueue[head++]
        const nextDist = dist[toKey(curr)] + 1

        for (const m of directions) {
          const next: Position2d = { x: curr.x + m[0], y: curr.y + m[1] }
          const key = toKey(next)

          if (!grid.grid[key]) {
            continue
          }

          if (grid.grid[key] !== '#' && (dist[key] === undefined || dist[key] > nextDist)) {
            dist[key] = nextDist
            bfsQueue.push(next)
          }
        }
      }

      return dist
    })
  }

  function solveIndividually (start: Position2d, end: Position2d, grid: Grid) {
    const seen = new Set<string>()
    // Use a priority queue to keep track of the node with shortest distance
    const queue = new PriorityQueue((a: Position, b: Position) => b.path.length - a.path.length)

    queue.enqueue({ ...start, path: [start] })

    while (queue.size() > 0) {
      const curr = queue.dequeue()!
      seen.add(toKey(curr))

      if (curr.x === end.x && curr.y === end.y) {
        // Found it! This will be the shortest path!
        grid.paths.push(curr.path)
        return
      } else {
        for (const d of directions) {
          const next = { x: curr.x + d[0], y: curr.y + d[1], path: curr.path.concat() }
          const key = toKey(next)
          if ((grid.grid[key] === '.' || grid.grid[key] === 'S') && !seen.has(key)) {
            next.path.push({ x: next.x, y: next.y })
            queue.enqueue(next)
          }
        }
      }
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
