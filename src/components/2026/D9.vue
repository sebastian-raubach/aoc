<template>
  <div>
    <V9
      v-if="pOneViz"
      :grid="pOneViz"
    />
  </div>
</template>

<script lang="ts" setup>
  import { Position2d } from '@/plugins/types/Position2d'
  import V9 from './V9.vue'

  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  const pOneViz = ref<string[][]>()

  type Direction = 'l' | 'r' | 'u' | 'd'
  type Node = '#' | 'F' | '7' | 'J' | 'L' | '.' | '|' | '-'
  type PossNeighbors = (dir: Direction) => (Node | undefined)[]

  const costs: Record<string, number> = { '|': 2, '-': 3, F: 5, 7: 7, L: 11, J: 13 }

  // const possibleConnections: Record<Node, PossNeighbors> = {
  //   '|': dir => {
  //     if (dir === 'l') return []
  //     if (dir === 'r') return []
  //     if (dir === 'u') return ['F', '7', '|', '.']
  //     if (dir === 'd') return ['L', 'J', '|', '.']
  //     return []
  //   },
  //   '-': dir => {
  //     if (dir === 'u') return []
  //     if (dir === 'd') return []
  //     if (dir === 'l') return ['F', 'L', '-', '.']
  //     if (dir === 'r') return ['J', '7', '-', '.']
  //     return []
  //   },
  //   F: dir => {
  //     if (dir === 'u') return []
  //     if (dir === 'l') return []
  //     if (dir === 'd') return ['J', 'L', '|', '.']
  //     if (dir === 'r') return ['J', '7', '-', '.']
  //     return []
  //   },
  //   L: dir => {
  //     if (dir === 'l') return []
  //     if (dir === 'd') return []
  //     if (dir === 'u') return ['F', '7', '|', '.']
  //     if (dir === 'r') return ['J', '7', '-', '.']
  //     return []
  //   },
  //   J: dir => {
  //     if (dir === 'd') return []
  //     if (dir === 'r') return []
  //     if (dir === 'u') return ['F', '7', '|', '.']
  //     if (dir === 'l') return ['L', 'F', '-', '.']
  //     return []
  //   },
  //   7: dir => {
  //     if (dir === 'r') return []
  //     if (dir === 'u') return []
  //     if (dir === 'd') return ['J', 'L', '|', '.']
  //     if (dir === 'l') return ['L', 'F', '-', '.']
  //     return []
  //   },
  //   '#': () => [],
  //   '.': () => [],
  // }

  const possibleNeighbors: Record<Node, PossNeighbors> = {
    '|': dir => {
      if (dir === 'l') return ['J', '7', '|', '.', '#', undefined]
      if (dir === 'r') return ['F', 'L', '|', '.', '#', undefined]
      if (dir === 'u') return ['F', '7', '|', '.']
      if (dir === 'd') return ['L', 'J', '|', '.']
      return []
    },
    '-': dir => {
      if (dir === 'u') return ['L', 'J', '-', '.', '#', undefined]
      if (dir === 'd') return ['F', '7', '-', '.', '#', undefined]
      if (dir === 'l') return ['F', 'L', '-', '.']
      if (dir === 'r') return ['J', '7', '-', '.']
      return []
    },
    F: dir => {
      if (dir === 'u') return ['L', 'J', '-', '.', '#', undefined]
      if (dir === 'l') return ['J', '7', '|', '.', '#', undefined]
      if (dir === 'd') return ['J', 'L', '|', '.']
      if (dir === 'r') return ['J', '7', '-', '.']
      return []
    },
    L: dir => {
      if (dir === 'l') return ['J', '7', '|', '.', '#', undefined]
      if (dir === 'd') return ['F', '7', '-', '.', '#', undefined]
      if (dir === 'u') return ['F', '7', '|', '.']
      if (dir === 'r') return ['J', '7', '-', '.']
      return []
    },
    J: dir => {
      if (dir === 'd') return ['F', '7', '-', '.', '#', undefined]
      if (dir === 'r') return ['F', 'L', '|', '.', '#', undefined]
      if (dir === 'u') return ['F', '7', '|', '.']
      if (dir === 'l') return ['L', 'F', '-', '.']
      return []
    },
    7: dir => {
      if (dir === 'r') return ['F', 'L', '|', '.', '#', undefined]
      if (dir === 'u') return ['L', 'J', '-', '.', '#', undefined]
      if (dir === 'd') return ['J', 'L', '|', '.']
      if (dir === 'l') return ['L', 'F', '-', '.']
      return []
    },
    '#': () => [],
    '.': () => [],
  }
  const directions: Record<Direction, Position2d> = {
    u: { x: 0, y: -1 },
    d: { x: 0, y: 1 },
    l: { x: -1, y: 0 },
    r: { x: 1, y: 0 },
  }
  let width = 0
  let height = 0
  let grid: Record<string, Node> = {}
  // let start: Position2d
  const options = ['F', '7', 'J', 'L', '|', '-'] as Node[]

  function run () {
    if (props.input) {
      grid = {}
      height = props.input.length

      props.input.forEach((row, y) => {
        const parts = row.split('')
        width = parts.length
        parts.forEach((p, x) => {
          grid[`${x}|${y}`] = p as Node
        })
      })

      // Part 1, iterate the grid as many times as necessary and try to place valid parts
      let change = true
      while (change) {
        change = false
        for (let y = 0; y < height; y++) {
          for (let x = 0; x < width; x++) {
            if (grid[`${x}|${y}`] === '.') {
              // 1. Check for each symbol if it can fit there
              const valid = options.filter(o => {
                // Each direction has to be valid
                return Object.keys(directions).every(d => {
                  const pn = possibleNeighbors[o](d as Direction)

                  const neighbor = grid[`${x + directions[d as Direction].x}|${y + directions[d as Direction].y}`]
                  return pn.includes(neighbor)
                })
              })
              // 2. Check if it's the only one that can
              if (valid.length === 1) {
                // 3. If so, place
                grid[`${x}|${y}`] = valid[0]
                change = true
              }
            }
          }
        }
      }

      const pOne = Object.keys(grid).map(k => {
        const [x, y] = k.split('|').map(Number)

        const factor = 1 + y + (1000 * x)
        return (costs[grid[k]] ?? 0) * factor
      }).reduce((a, b) => a + b)

      const pTwo = null
      // Part 2: DFS starting from a randomly chosen start point
      // for (let x = 0; x < width; x++) {
      //   const c = grid[`${x}|0`]
      //   if (c !== '.' && c !== '#') {
      //     start = { x, y: 0 }
      //     break
      //   }
      // }

      // const solutionP2 = dfs(grid, new Set(), 0, `${start.x}|${start.y}`)
      // console.log(toGrid(solutionP2?.grid || {}, width, height).map(r => r.join('')).join('\n'))

      // const pTwo = solutionP2 ? Object.keys(solutionP2.grid).map(k => {
      //   const [x, y] = k.split('|').map(Number)

      //   const factor = 1 + y + (1000 * x)
      //   return (costs[solutionP2.grid[k]] ?? 0) * factor
      // }).reduce((a, b) => a + b) : 0

      emit('onFinished', pOne, pTwo)

      nextTick(() => {
        pOneViz.value = toGrid(grid, width, height)
      })
    }
  }

  // function dfs (grid: Record<string, Node>, seen: Set<string>, depth: number, current: string): { grid: Record<string, Node>, path: string[] } | undefined {
  //   const [x, y] = current.split('|').map(Number)

  //   const allPlaced = !Object.values(grid).some(n => n === '.')

  //   if (allPlaced) {
  //     // Start building up the path
  //     return { path: [current], grid }
  //   }

  //   seen.add(current)

  //   if (grid[current] === '.') {
  //     // Check for each symbol if it can fit there
  //     const valid = options.filter(o => {
  //       // Each direction has to be valid
  //       return Object.keys(directions).every(d => {
  //         const pn = possibleNeighbors[o](d as Direction)

  //         const neighbor = grid[`${x + directions[d as Direction].x}|${y + directions[d as Direction].y}`]
  //         return pn.includes(neighbor)
  //       })
  //     })

  //     if (valid.length === 0) {
  //       // No item fits, invalid solution
  //       return undefined
  //     }

  //     for (const v of valid) {
  //       const gridCopy = JSON.parse(JSON.stringify(grid)) as Record<string, Node>
  //       gridCopy[current] = v

  //       const dd = Object.keys(directions).map(d => {
  //         const pn = possibleConnections[v](d as Direction)

  //         const key = `${x + directions[d as Direction].x}|${y + directions[d as Direction].y}`
  //         const neighbor = grid[key]
  //         return (grid[key] !== undefined && pn.includes(neighbor) && !seen.has(key)) ? key : undefined
  //       }).filter(k => k !== undefined)
  //       if (dd && dd.length > 0) {
  //         const sub = dfs(gridCopy, new Set(seen), depth + 1, dd[0])

  //         if (sub !== undefined) {
  //           sub.path.push(current)
  //           return sub
  //         }
  //       }
  //     }
  //   } else {
  //     const v = grid[current]

  //     const dd = Object.keys(directions).map(d => {
  //       const pn = possibleConnections[v](d as Direction)

  //       const key = `${x + directions[d as Direction].x}|${y + directions[d as Direction].y}`
  //       const neighbor = grid[key]
  //       return (grid[key] !== undefined && pn.includes(neighbor) && !seen.has(key)) ? key : undefined
  //     }).filter(k => k !== undefined)
  //     if (dd && dd.length > 0) {
  //       const sub = dfs(grid, new Set(seen), depth + 1, dd[0])

  //       if (sub !== undefined) {
  //         sub.path.push(current)
  //         return sub
  //       }
  //     }
  //   }

  //   return undefined
  // }

  function toGrid (grid: Record<string, Node>, width: number, height: number) {
    const result = Array.from({ length: height }, () => Array(width).fill('.'))

    Object.keys(grid).forEach(k => {
      const [x, y] = k.split('|').map(Number)
      result[y][x] = grid[k]
    })

    return result
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
