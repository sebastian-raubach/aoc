<template>
  <div ref="holder" class="canvas-holder">
    <canvas id="partOne" class="canvas" height="1000" width="1000" />
  </div>
</template>

<script lang="ts" setup>
  import { useResizeObserver } from '@vueuse/core'

  export interface BarcodeState {
    colors: string[]
    x: number
    y: number
  }

  const props = defineProps<{
    barcodes: BarcodeState[]
  }>()

  let canvas: HTMLCanvasElement
  let ctx: CanvasRenderingContext2D

  const holder = useTemplateRef('holder')

  const colors: Record<string, string> = {
    r: '#e74c3c',
    o: '#e67e22',
    y: '#f1c40f',
    g: '#27ae60#',
    b: '#2980b9',
    v: '#8e44ad',
    '?': '#34495e',
  }

  interface DrawProps {
    fgGradient: string[]
    factor: number
  }

  const drawProps: DrawProps = {
    fgGradient: [],
    factor: 5,
  }

  useResizeObserver(holder, (entries: any) => {
    const entry = entries[0]
    const { width } = entry.contentRect
    draw(width)
  })

  const draw = (parentWidth?: number) => {
    // We're wrapping them at the max screen width (minus framework padding)
    const width = Math.floor((parentWidth || window.innerWidth) / drawProps.factor)
    const maxIndividualHeight = 5
    let height = 0

    let x = 0
    let maxX = 0
    props.barcodes.forEach(barcode => {
      if (x + barcode.colors.length >= width) {
        height += maxIndividualHeight + 2
        x = 0
      }

      barcode.x = x
      barcode.y = height

      maxX = Math.max(maxX, x + barcode.colors.length)

      x += (x === 0 ? 0 : 1) + barcode.colors.length
    })
    height -= 2

    // Initialise the canvas
    canvas = document.getElementById('partOne') as HTMLCanvasElement
    canvas.width = maxX * drawProps.factor
    canvas.height = height * drawProps.factor
    ctx = canvas.getContext('2d') as CanvasRenderingContext2D
    ctx.lineWidth = 1

    // Set the canvas size
    ctx.fillStyle = '#2c3e50'
    ctx.fillRect(0, 0, canvas.width, canvas.height)

    // let xStart = 0
    props.barcodes.forEach(barcode => {
      // xStart += i === 0 ? 0 : (props.machines[i - 1].indicators.length + 1) * drawProps.factor
      const xStart = barcode.x * drawProps.factor
      const yStart = barcode.y * drawProps.factor

      barcode.colors.forEach((c, i) => {
        const y = yStart

        const x = xStart + i * drawProps.factor

        ctx.fillStyle = colors[c]
        ctx.fillRect(x, y, drawProps.factor - 2, drawProps.factor * 5)
      })
    })
  }

  onMounted(() => draw())
</script>

<style scoped>
.canvas-holder {
  overflow: auto;
  height: 1040px;
  width: 100%;
}
</style>
