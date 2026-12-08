<template>
  <span />
</template>

<script lang="ts" setup>
  import { flipHorizontal, rotateRight } from '@/plugins/math'
  import { intersect } from '@/plugins/set'

  const props = defineProps<{
    input?: string[],
  }>()

  interface Node {
    id: number
    ns: Set<number>
    placed: boolean
    depth?: number
  }

  const emit = defineEmits(['onFinished'])

  function run () {
    if (props.input) {
      const nodeMap: Record<number, Node> = {}
      props.input.forEach(i => {
        const [from, to] = i.split('-')
        const tos = to.split(',').map(Number)

        // Map info to nodes with bidirectional edges
        const source = nodeMap[+from] ?? { id: +from, ns: new Set(), placed: false }
        tos.forEach(t => {
          source.ns.add(t)
          const target = nodeMap[t] ?? { id: t, ns: new Set(), placed: false }
          target.ns.add(+from)
          nodeMap[t] = target
        })
        nodeMap[+from] = source
      })

      const nodes = Object.values(nodeMap)

      // Part 1: Don't create the grid, just find the node with the highest depth
      // Start with the nodes around the outside (2 or 3 neighbors), then move inwards
      // while incrementing depth
      let outside = nodes.filter(n => n.ns.size < 4)
      outside.forEach(o => { o.depth = 0 })
      const queue = outside
      while (queue.length > 0) {
        const next = queue.shift()!

        next.ns.forEach(n => {
          const nn = nodeMap[n]

          if (nn.depth === undefined) {
            nn.depth = (next.depth ?? 0) + 1
            queue.push(nn)
          }
        })
      }
      const pOne = nodes.sort((a, b) => (b.depth ?? 0) - (a.depth ?? 0))[0].id

      // Part 2, we need the grid after all
      // Get corners and edges and determine grid size
      const corners = nodes.filter(n => n.ns.size === 2)
      const edges = nodes.filter(n => n.ns.size === 3)
      outside = nodes.filter(n => n.ns.size < 4)
      const outsideSet = new Set(outside.map(o => o.id))
      const sides = edges.length / 4 + 2

      // Initialize the grid
      const grid: Node[][] = Array.from({ length: sides }, () => Array.from({ length: sides }))
      grid[0][0] = corners[0]
      corners[0].placed = true
      let deltaIndex = 0
      const curr = { x: 0, y: 0 }

      // Find the outside edges
      const deltas = [[1, 0], [0, 1], [-1, 0], [0, -1]]
      let currNode = corners[0]
      while (true) {
        // Find the next edge
        const next = [...currNode.ns].find(n => outsideSet.has(n) && !nodeMap[n].placed)

        if (next) {
          curr.x += deltas[deltaIndex][0]
          curr.y += deltas[deltaIndex][1]
          grid[curr.y][curr.x] = nodeMap[next]
          currNode = nodeMap[next]
          currNode.placed = true

          if (currNode.ns.size === 2) {
            deltaIndex++

            if (deltaIndex > 3) {
              break
            }
          }
        } else {
          break
        }
      }

      // Now that we have the outside, fill the inside
      for (let y = 1; y < grid.length - 1; y++) {
        for (let x = 1; x < grid[y].length - 1; x++) {
          const candidates = [...intersect(nodeMap[grid[y][x - 1].id].ns, nodeMap[grid[y - 1][x].id].ns)]
            .filter(id => !nodeMap[id].placed)
          const target = nodeMap[candidates[0]]
          target.placed = true
          grid[y][x] = target
        }
      }

      // Get rotations and flips resulting in 8 combinations
      const rotations: Node[][][] = []
      let current: Node[][] = grid
      for (let i = 0; i < 4; i++) {
        rotations.push(current)
        current = rotateRight(current)
      }
      const flips: Node[][][] = rotations.map(r => flipHorizontal(r))
      const grids = [...rotations, ...flips]

      // Now find the one that matches
      const match = grids.find(g => {
        // Get coordinates of the three known nodes in this rotation/flip
        const one = findCoords(g, 1)
        const two = findCoords(g, 2)
        const three = findCoords(g, 3)

        if (!one || !two || !three) {
          return false
        }

        // Identify a matching grid based on the deltas between known nodes
        return (one.x - two.x === 18) && (one.x - three.x === -9) && (one.y - two.y === -29) && (one.y - three.y === -5)
      })

      let pTwo = ''
      if (match) {
        const target = findCoords(match, 2026)
        const one = findCoords(match, 1)

        if (target && one) {
          // Calculate delta in relation to node 1
          pTwo = `${47 + (target.x - one.x)},${30 + (target.y - one.y)}`
        }
      }

      emit('onFinished', pOne, pTwo)
    }
  }

  function findCoords (grid: Node[][], id: number) {
    for (let y = 0; y < grid.length; y++) {
      for (let x = 0; x < grid[y].length; x++) {
        if (grid[y][x].id === id) {
          return { x, y }
        }
      }
    }

    return undefined
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style>

</style>
