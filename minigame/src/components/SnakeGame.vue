<script setup lang="ts">
import { onMounted, onBeforeUnmount, ref, computed } from 'vue'

const BASE_SPEED_MS = 160
const SPEED_ACCELERATION = 4
const MIN_SPEED_MS = 60
const BOARD_COLS = 30
const BOARD_ROWS = 20

interface Point { x: number; y: number }

type Direction = 'UP' | 'DOWN' | 'LEFT' | 'RIGHT'

const canvasRef = ref<HTMLCanvasElement | null>(null)
const score = ref(0)
const highScore = ref<number>(Number(localStorage.getItem('snake_high_score')||0))
const tickMs = ref(BASE_SPEED_MS)
const isPaused = ref(false)
const isGameOver = ref(false)

let ctx: CanvasRenderingContext2D | null = null
let animationHandle: number | null = null
let logicTimer: number | null = null

let snake: Point[] = []
let direction: Direction = 'RIGHT'
let nextDirection: Direction = 'RIGHT'
let food: Point = { x: 10, y: 10 }

const cellSize = ref(20)
const canvasWidth = computed(() => BOARD_COLS * cellSize.value)
const canvasHeight = computed(() => BOARD_ROWS * cellSize.value)

function initGame() {
  score.value = 0
  tickMs.value = BASE_SPEED_MS
  isPaused.value = false
  isGameOver.value = false
  direction = 'RIGHT'
  nextDirection = 'RIGHT'
  snake = [
    { x: 5, y: 10 },
    { x: 4, y: 10 },
    { x: 3, y: 10 }
  ]
  spawnFood()
  startLoop()
  draw()
}

function spawnFood() {
  while (true) {
    const p: Point = {
      x: Math.floor(Math.random() * BOARD_COLS),
      y: Math.floor(Math.random() * BOARD_ROWS)
    }
    if (!snake.some(s => s.x === p.x && s.y === p.y)) {
      food = p
      break
    }
  }
}

function startLoop() {
  stopLoop()
  logicTimer = window.setInterval(step, tickMs.value)
}
function stopLoop() {
  if (logicTimer) {
    clearInterval(logicTimer)
    logicTimer = null
  }
  if (animationHandle) cancelAnimationFrame(animationHandle)
}

function step() {
  if (isPaused.value || isGameOver.value) return
  direction = nextDirection

  const head = { ...snake[0] }
  if (direction === 'UP') head.y -= 1
  else if (direction === 'DOWN') head.y += 1
  else if (direction === 'LEFT') head.x -= 1
  else if (direction === 'RIGHT') head.x += 1

  if (head.x < 0 || head.x >= BOARD_COLS || head.y < 0 || head.y >= BOARD_ROWS) {
    return gameOver()
  }
  if (snake.some(p => p.x === head.x && p.y === head.y)) {
    return gameOver()
  }

  snake.unshift(head)

  if (head.x === food.x && head.y === food.y) {
    score.value += 1
    if (score.value > highScore.value) {
      highScore.value = score.value
      localStorage.setItem('snake_high_score', String(highScore.value))
    }
    tickMs.value = Math.max(MIN_SPEED_MS, BASE_SPEED_MS - score.value * SPEED_ACCELERATION)
    spawnFood()
    startLoop()
  } else {
    snake.pop()
  }
  requestAnimationFrame(draw)
}

function draw() {
  if (!ctx) return
  ctx.fillStyle = '#111'
  ctx.fillRect(0, 0, canvasWidth.value, canvasHeight.value)

  ctx.strokeStyle = 'rgba(255,255,255,0.05)'
  for (let x = 0; x <= BOARD_COLS; x++) {
    ctx.beginPath()
    ctx.moveTo(x * cellSize.value + 0.5, 0)
    ctx.lineTo(x * cellSize.value + 0.5, canvasHeight.value)
    ctx.stroke()
  }
  for (let y = 0; y <= BOARD_ROWS; y++) {
    ctx.beginPath()
    ctx.moveTo(0, y * cellSize.value + 0.5)
    ctx.lineTo(canvasWidth.value, y * cellSize.value + 0.5)
    ctx.stroke()
  }

  ctx.fillStyle = '#e63946'
  roundRect(ctx, food.x * cellSize.value + 2, food.y * cellSize.value + 2, cellSize.value - 4, cellSize.value - 4, 4)
  ctx.fill()

  if (!ctx) return
  snake.forEach((seg, i) => {
    const hue = 140 + i * 2
    ctx!.fillStyle = `hsl(${hue},60%,45%)`
    roundRect(ctx!, seg.x * cellSize.value + 1, seg.y * cellSize.value + 1, cellSize.value - 2, cellSize.value - 2, 5)
    ctx!.fill()
  })

  if (isPaused.value) {
    overlayText('PAUSED')
  } else if (isGameOver.value) {
    overlayText('GAME OVER')
  }
}

function overlayText(text: string) {
  if (!ctx) return
  ctx.fillStyle = 'rgba(0,0,0,0.55)'
  ctx.fillRect(0, 0, canvasWidth.value, canvasHeight.value)
  ctx.fillStyle = '#fff'
  ctx.font = `${Math.floor(cellSize.value * 2)}px system-ui, sans-serif`
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  ctx.fillText(text, canvasWidth.value / 2, canvasHeight.value / 2)
}

function gameOver() {
  isGameOver.value = true
  stopLoop()
  draw()
}

function handleKey(e: KeyboardEvent) {
  if (e.key === ' ' || e.code === 'Space') {
    if (isGameOver.value) return
    isPaused.value = !isPaused.value
    return
  }
  if (e.key === 'Enter') {
    if (isGameOver.value) initGame()
    return
  }

  let desired: Direction | null = null
  switch (e.key) {
    case 'ArrowUp':
    case 'w':
    case 'W':
      desired = 'UP'; break
    case 'ArrowDown':
    case 's':
    case 'S':
      desired = 'DOWN'; break
    case 'ArrowLeft':
    case 'a':
    case 'A':
      desired = 'LEFT'; break
    case 'ArrowRight':
    case 'd':
    case 'D':
      desired = 'RIGHT'; break
  }
  if (!desired) return

  if ((direction === 'UP' && desired === 'DOWN') ||
      (direction === 'DOWN' && desired === 'UP') ||
      (direction === 'LEFT' && desired === 'RIGHT') ||
      (direction === 'RIGHT' && desired === 'LEFT')) {
    return
  }
  nextDirection = desired
}

function roundRect(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number) {
  ctx.beginPath()
  ctx.moveTo(x + r, y)
  ctx.lineTo(x + w - r, y)
  ctx.quadraticCurveTo(x + w, y, x + w, y + r)
  ctx.lineTo(x + w, y + h - r)
  ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h)
  ctx.lineTo(x + r, y + h)
  ctx.quadraticCurveTo(x, y + h, x, y + h - r)
  ctx.lineTo(x, y + r)
  ctx.quadraticCurveTo(x, y, x + r, y)
  ctx.closePath()
}

function adjustCellSize() {
  const maxWidth = window.innerWidth - 32
  const maxHeight = window.innerHeight - 240
  const sizeByWidth = Math.floor(maxWidth / BOARD_COLS)
  const sizeByHeight = Math.floor(maxHeight / BOARD_ROWS)
  const newSize = Math.max(10, Math.min(sizeByWidth, sizeByHeight, 32))
  if (newSize !== cellSize.value) {
    cellSize.value = newSize
    if (canvasRef.value) {
      canvasRef.value.width = canvasWidth.value
      canvasRef.value.height = canvasHeight.value
      draw()
    }
  }
}

onMounted(() => {
  ctx = canvasRef.value?.getContext('2d') || null
  adjustCellSize()
  window.addEventListener('resize', adjustCellSize)
  window.addEventListener('keydown', handleKey)
  initGame()
})

onBeforeUnmount(() => {
  stopLoop()
  window.removeEventListener('resize', adjustCellSize)
  window.removeEventListener('keydown', handleKey)
})
</script>

<template>
  <div class="snake-wrapper">
    <div class="hud">
      <div>Score: <strong>{{ score }}</strong></div>
      <div>High Score: <strong>{{ highScore }}</strong></div>
      <div>Speed: <strong>{{ (1000 / tickMs).toFixed(1) }}/s</strong></div>
      <div class="status" v-if="isPaused && !isGameOver">Paused (Space)</div>
      <div class="status gameover" v-if="isGameOver">Game Over (Enter to restart)</div>
    </div>
    <canvas ref="canvasRef" :width="canvasWidth" :height="canvasHeight" class="board" />
    <div class="instructions">
      <p>Sterowanie: Strzałki lub WASD. Spacja - pauza. Enter - restart po przegranej.</p>
    </div>
    <div class="controls-touch" v-if="isGameOver || isPaused">
      <button @click="initGame" v-if="isGameOver">Restart</button>
      <button @click="isPaused = !isPaused" v-else>{{ isPaused ? 'Wznów' : 'Pauza' }}</button>
    </div>
  </div>
</template>

<style scoped>
.snake-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  color: #eee;
}
.hud {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
  font-size: 0.95rem;
  background: #1d1d1d;
  padding: 0.5rem 0.75rem;
  border-radius: 8px;
  box-shadow: 0 0 0 1px #2a2a2a;
}
.hud strong { color: #fff; }
.status { color: #f1fa8c; font-weight: 600; }
.status.gameover { color: #ff5555; }
.board {
  background: #111;
  image-rendering: pixelated;
  border: 2px solid #333;
  border-radius: 10px;
  box-shadow: 0 0 12px rgba(0,0,0,0.6), 0 0 0 1px #222;
  max-width: 100%;
}
.instructions { font-size: 0.8rem; opacity: 0.7; }
.controls-touch { display: flex; gap: 0.5rem; }
.controls-touch button {
  background: #333;
  color: #fff;
  border: 1px solid #444;
  padding: 0.5rem 0.9rem;
  border-radius: 6px;
  cursor: pointer;
}
.controls-touch button:hover { background: #444; }
</style>
