<template>
  <div id="holder" class="canvas-holder">
    <canvas ref="canvas" class="canvas" height="550" width="550" />
  </div>
</template>

<script lang="ts" setup>
  import { createMultiColorGradient, VIRIDIS } from '@/plugins/color'
  import { Position2d } from '@/plugins/types/Position2d'

  interface CanvasState {
    canvas: HTMLCanvasElement
    ctx: CanvasRenderingContext2D
    factor: number
    index: number
  }

  export interface Square {
    x: number
    y: number
    dx: number
    dy: number
  }

  const props = defineProps<{
    rects: Square[]
    trees: Position2d[]
    width: number
    height: number
  }>()

  const canvasElement = useTemplateRef('canvas')

  let gridState: CanvasState
  let fg: string[] = []

  function drawBg (): CanvasState {
    const factor = Math.max(1, Math.floor(canvasElement.value?.offsetWidth || 1) / props.width)

    const canvas: HTMLCanvasElement = canvasElement.value as HTMLCanvasElement
    const ctx: CanvasRenderingContext2D = canvas.getContext('2d') as CanvasRenderingContext2D

    // Initialise the canvas
    canvas.width = props.width * factor + 1
    canvas.height = props.height * factor + 1
    // Offset for better drawing accuracy
    ctx.translate(0.5, 0.5)
    ctx.lineWidth = 1

    ctx.fillStyle = '#2f3542'
    ctx.strokeStyle = '#57606f'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    ctx.strokeRect(0, 0, canvas.width - 1, canvas.height - 1)

    ctx.fillStyle = '#57606f'

    props.trees.forEach(t => {
      ctx.beginPath()
      ctx.arc(t.x * factor + 1, t.y * factor + 1, factor / 2, 0, 2 * Math.PI)
      ctx.fill()
    })

    return {
      canvas,
      ctx,
      factor,
      index: 0,
    }
  }

  function drawRects () {
    const cs = gridState

    if (cs.index < props.rects.length) {
      const rect = props.rects[cs.index++]

      cs.ctx.strokeStyle = fg[Math.max(rect.dx, rect.dy)]

      cs.ctx.beginPath()
      cs.ctx.moveTo(rect.x * cs.factor, rect.y * cs.factor)
      cs.ctx.lineTo((rect.x + rect.dx) * cs.factor, (rect.y + rect.dy) * cs.factor)
      cs.ctx.lineTo((rect.x + rect.dx - rect.dy) * cs.factor, (rect.y + rect.dy + rect.dx) * cs.factor)
      cs.ctx.lineTo((rect.x - rect.dy) * cs.factor, (rect.y + rect.dx) * cs.factor)
      cs.ctx.lineTo(rect.x * cs.factor, rect.y * cs.factor)
      cs.ctx.stroke()

      window.requestAnimationFrame(drawRects)
    }
  }

  function draw () {
    gridState = drawBg()

    window.requestAnimationFrame(drawRects)
  }

  onMounted(() => {
    const maxDelta = Math.max.apply(null, props.rects.map(r => Math.max(r.dx, r.dy)))
    fg = createMultiColorGradient(VIRIDIS, maxDelta)

    nextTick(() => draw())
  })
</script>

<style scoped>
.canvas-holder {
  overflow: auto;
  height: auto;
  width: 100%;
}
</style>
