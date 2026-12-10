<template>
  <div class="canvas-holder">
    <canvas id="partOne" class="canvas" height="1000" width="1000" />
  </div>
</template>

<script lang="ts" setup>
  import { createMultiColorGradient, VIRIDIS } from '@/plugins/color'

  const props = defineProps<{
    grid: string[][],
  }>()

  let canvas: HTMLCanvasElement
  let ctx: CanvasRenderingContext2D
  const factor = 7
  let gradient: string[]
  let width: number
  let height: number

  const draw = () => {
    gradient = createMultiColorGradient(VIRIDIS, Math.ceil(props.grid.length / 2))
    // Initialise the canvas
    canvas = document.getElementById('partOne') as HTMLCanvasElement
    ctx = canvas.getContext('2d') as CanvasRenderingContext2D

    // Set the canvas size
    width = props.grid[0].length
    height = props.grid.length
    canvas.width = width * factor
    canvas.height = height * factor
    ctx.fillStyle = '#222222'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    ctx.lineWidth = factor / 4

    for (let y = 0; y < height; y++) {
      for (let x = 0; x < width; x++) {
        const pipe = props.grid[y][x]
        ctx.fillStyle = '#34495e'
        drawPipe(x, y, pipe)
      }
    }
  }

  const drawPipe = (x: number, y: number, pipe: string) => {
    const dx = Math.min(x, width - x)
    const dy = Math.min(y, height - y)
    ctx.strokeStyle = gradient[Math.min(dx, dy)]
    switch (pipe) {
      case 'F':
        ctx.beginPath()
        ctx.arc((x + 1) * factor, (y + 1) * factor, factor / 2, Math.PI, 1.5 * Math.PI)
        ctx.stroke()
        break
      case 'J':
        ctx.beginPath()
        ctx.arc(x * factor, y * factor, factor / 2, 0, 0.5 * Math.PI)
        ctx.stroke()
        break
      case '7':
        ctx.beginPath()
        ctx.arc(x * factor, (y + 1) * factor, factor / 2, 1.5 * Math.PI, 0)
        ctx.stroke()
        break
      case 'L':
        ctx.beginPath()
        ctx.arc((x + 1) * factor, y * factor, factor / 2, 0.5 * Math.PI, Math.PI)
        ctx.stroke()
        break
      case '|':
        ctx.beginPath()
        ctx.moveTo(x * factor + factor / 2, y * factor)
        ctx.lineTo(x * factor + factor / 2, (y + 1) * factor)
        ctx.stroke()
        break
      case '-':
        ctx.beginPath()
        ctx.moveTo(x * factor, y * factor + factor / 2)
        ctx.lineTo((x + 1) * factor, y * factor + factor / 2)
        ctx.stroke()
        break
      case '.':
        ctx.beginPath()
        ctx.arc(x * factor + factor / 2, y * factor + factor / 2, factor / 4, 0, 2 * Math.PI)
        ctx.fill()
        break
      case '#':
        ctx.strokeStyle = '#34495e'
        ctx.beginPath()
        ctx.moveTo(x * factor, y * factor)
        ctx.lineTo((x + 1) * factor, (y + 1) * factor)
        ctx.moveTo(x * factor, (y + 1) * factor)
        ctx.lineTo((x + 1) * factor, y * factor)
        ctx.stroke()
        break
    }
  }

  onMounted(() => draw())
</script>

<style scoped>
.canvas-holder {
  overflow: auto;
  height: 1000px;
  width: 100%;
}
</style>
