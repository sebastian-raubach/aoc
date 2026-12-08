<template>
  <div v-if="heliumFile">
    <p class="text-info">The output below can be saved as a text file and loaded into <a href="https://helium.hutton.ac.uk">Helium</a> to visualize the graph structure.</p>

    <div class="markdown mh-50">
      <pre>
<code v-html="heliumFile" />
      </pre>
    </div>
  </div>
</template>

<script lang="ts" setup>
  import { Position2d } from '@/plugins/types/Position2d'
  import { PriorityQueue } from '@datastructures-js/priority-queue'

  const props = defineProps<{
    input?: string[],
  }>()

  const emit = defineEmits(['onFinished'])

  const heliumFile = ref<string>()

  interface Delta {
    dx: number
    dy: number
    target: string
  }

  interface Node {
    name: string
    priority?: number
    x?: number
    y?: number
    delta?: Delta
    between?: string[]
  }

  // Use a priority queue to keep track of the node with highest priority
  const queue = new PriorityQueue((a: Node, b: Node) => (b.priority ?? 0) - (a.priority ?? 0))
  const positions = new Map<string, Position2d>()
  const nodes: Map<string, Node> = new Map()

  function run () {
    if (props.input) {
      let helium = 'Line\tParen\tParentType'
      props.input.forEach(i => {
        // Parse the three different kinds of dependencies
        if (i.includes('is at')) {
          const [name, coords] = i.split(' is at ')
          const [x, y] = coords.split(',').map(Number)
          nodes.set(name, { name, x, y })
        } else if (i.includes('is between')) {
          const [name, others] = i.split(' is between ')
          const [a, b] = others.split(' and ')
          nodes.set(name, { name, between: [a, b] })
          helium += `\n${name}\t${a}\tM`
          helium += `\n${name}\t${b}\tM`
        } else {
          const [name, rest] = i.split(' is ')
          const [delta, target] = rest.split(' from ')
          const [dx, dy] = delta.split(',').map(Number)
          nodes.set(name, { name, delta: { dx, dy, target } })
          helium += `\n${name}\t${target}\tF`
        }
      })

      heliumFile.value = helium

      // Get the shovel and pop it on the queue
      const shovel = nodes.get('SHOVEL')
      if (shovel) {
        queue.enqueue(shovel)
        solve()

        // Z3 for part 2

        emit('onFinished', `${shovel.x},${shovel.y}`, 'Z3 won\'t run in this setup...')
      }
    }
  }

  function enqueueIfNeeded (node: Node, priority: number) {
    if (!positions.has(node.name) && !queue.contains(item => item.name === node.name)) {
      node.priority = priority
      queue.enqueue(node)
    }
  }

  function solve () {
    while (queue.size() > 0) {
      const current = queue.dequeue()!

      if (current.x !== undefined && current.y !== undefined) {
        // The node itself has a position, remember it
        positions.set(current.name, { x: current.x, y: current.y })
      } else if (current.delta !== undefined) {
        const next = nodes.get(current.delta.target)
        if (next) {
          if (positions.has(current.delta.target)) {
            // The node who we depend on has a position, apply delta
            current.x = (next.x ?? 0) + current.delta.dx
            current.y = (next.y ?? 0) + current.delta.dy
            positions.set(current.name, { x: current.x, y: current.y })
          } else {
            current.priority = (current.priority ?? 0) + 1
            queue.enqueue(current)
            // It is unknown, add it to the queue and then add this node again with lower priority
            enqueueIfNeeded(next, current.priority + 1)
          }
        }
      } else if (current.between) {
        const one = nodes.get(current.between[0])
        const two = nodes.get(current.between[1])

        if (one && two) {
          if (positions.has(one.name) && positions.has(two!.name)) {
            // Both nodes we depend on have locations, use them
            current.x = (one.x! + two.x!) / 2
            current.y = (one.y! + two.y!) / 2
            positions.set(current.name, { x: current.x, y: current.y })
          } else {
            // Either is unknown, add it to the queue and then add this node again with lower priority
            current.priority = (current.priority ?? 0) + 1
            enqueueIfNeeded(one, current.priority + 1)
            enqueueIfNeeded(two, current.priority + 1)
            queue.enqueue(current)
          }
        }
      }
    }
  }

  watch(() => props.input, () => run(), { immediate: true })
</script>

<style scoped>
.year-2026-day-7-code {
  background-color: #2c3e50;
  color: #7f8c8d;
  max-height: 300px;
}
</style>
