<template>
  <div class="canvas-holder">
    <canvas :id="`partOne-${id}`" class="canvas" height="1040" width="1040" />
  </div>
</template>

<script lang="ts" setup>
  import { createColorGradient, createMultiColorGradient, VIRIDIS } from '@/plugins/color'
  import { getId } from '@/plugins/id'
  import { manhattan } from '@/plugins/math'
  import { Position2d } from '@/plugins/types/Position2d'

  export interface Grid {
    width: number
    height: number
    grid: Record<string, string>
    paths: Position2d[][]
  }

  const props = defineProps<{
    grid: Grid
    paths: Position2d[][]
  }>()

  let canvas: HTMLCanvasElement
  let ctx: CanvasRenderingContext2D
  const id = ref(getId())

  interface DrawProps {
    bgGradient: string[]
    fgGradient: string[]
    factor: number
    pathIndex: number
    obstacleIndex: number
  }

  const drawProps: DrawProps = {
    bgGradient: [],
    fgGradient: [],
    factor: 8,
    pathIndex: 0,
    obstacleIndex: 0,
  }

  const drawPath = () => {
    const i = drawProps.pathIndex

    ctx.fillStyle = drawProps.fgGradient[i]

    let atLeastOne = false
    props.paths.forEach(p => {
      if (i > p.length - 1) {
        return
      }

      atLeastOne = true

      ctx.fillRect(p[i].x * drawProps.factor, p[i].y * drawProps.factor, drawProps.factor, drawProps.factor)
    })

    if (atLeastOne) {
      drawProps.pathIndex++
      window.requestAnimationFrame(() => drawPath())
    }
  }

  const draw = () => {
    const maxDistance = Math.ceil(props.grid.width / 2) + Math.ceil(props.grid.height / 2)

    const maxLength = Math.max.apply(null, props.paths.map(p => p.length))
    drawProps.pathIndex = 0
    drawProps.obstacleIndex = 0
    drawProps.bgGradient = createColorGradient('#57606f', '#2f3542', maxDistance)
    drawProps.fgGradient = createMultiColorGradient(VIRIDIS, maxLength)

    // Initialise the canvas
    canvas = document.getElementById(`partOne-${id.value}`) as HTMLCanvasElement
    canvas.width = props.grid.width * drawProps.factor
    canvas.height = props.grid.height * drawProps.factor
    ctx = canvas.getContext('2d') as CanvasRenderingContext2D
    // Offset for better drawing accuracy
    ctx.translate(0.5, 0.5)
    ctx.lineWidth = 1

    // Set the canvas size
    ctx.fillStyle = '#222222'
    ctx.fillRect(0, 0, canvas.width, canvas.height)

    // Background
    for (let y = 0; y < props.grid.height; y++) {
      for (let x = 0; x < props.grid.width; x++) {
        const distance = manhattan({ x, y }, { x: props.grid.width / 2, y: props.grid.height / 2 })
        ctx.fillStyle = drawProps.bgGradient[distance]
        ctx.fillRect(x * drawProps.factor, y * drawProps.factor, drawProps.factor, drawProps.factor)
      }
    }

    const walls = Object.keys(props.grid.grid).filter(c => props.grid.grid[c] === '#')

    ctx.fillStyle = '#a4b0be'
    walls.forEach(o => {
      const [x, y] = o.split('|').map(Number)
      ctx.fillRect(x * drawProps.factor, y * drawProps.factor, drawProps.factor, drawProps.factor)
    })

    window.requestAnimationFrame(() => drawPath())
  }

  onMounted(() => draw())
</script>

<style scoped>
.canvas-holder {
  overflow: auto;
  /* height: 1040px; */
  height: auto;
  width: 100%;
}
</style>
