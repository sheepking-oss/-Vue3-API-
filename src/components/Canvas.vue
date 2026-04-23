<template>
  <div 
    class="canvas-wrapper"
    ref="wrapperRef"
    @mousedown="handleMouseDown"
    @mousemove="handleMouseMove"
    @mouseup="handleMouseUp"
    @mouseenter="handleMouseEnter"
    @mouseleave="handleMouseLeave"
    @wheel="handleWheel"
    @touchstart="handleTouchStart"
    @touchmove="handleTouchMove"
    @touchend="handleTouchEnd"
    @touchcancel="handleTouchEnd"
  >
    <!-- 背景图片层 -->
    <div 
      class="background-layer"
      v-if="backgroundImage"
      :style="backgroundStyle"
    >
      <img 
        :src="backgroundImage" 
        alt="背景"
        class="background-image"
      />
    </div>
    
    <!-- 图层容器 -->
    <div 
      class="layers-container"
      :style="containerStyle"
    >
      <!-- 每个图层的 canvas -->
      <canvas
        v-for="layer in visibleLayers"
        :key="layer.id"
        :ref="el => setLayerCanvas(el, layer.id)"
        :width="layer.width"
        :height="layer.height"
        :style="{
          opacity: layer.opacity,
          zIndex: getLayerZIndex(layer.id)
        }"
        class="layer-canvas"
      ></canvas>
    </div>
    
    <!-- 光标预览（画笔/橡皮大小） -->
    <div 
      v-if="isMouseOverCanvas"
      class="cursor-preview"
      :class="currentTool === 'eraser' ? 'eraser-cursor' : 'brush-cursor'"
      :style="cursorStyle"
    ></div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, nextTick } from 'vue'

const props = defineProps({
  layers: {
    type: Array,
    default: () => []
  },
  currentLayerId: {
    type: String,
    default: null
  },
  currentTool: {
    type: String,
    default: 'brush'
  },
  brushSize: {
    type: Number,
    default: 5
  },
  brushOpacity: {
    type: Number,
    default: 1
  },
  currentColor: {
    type: String,
    default: '#000000'
  },
  canvasScale: {
    type: Number,
    default: 1
  },
  canvasOffset: {
    type: Object,
    default: () => ({ x: 0, y: 0 })
  },
  backgroundImage: {
    type: String,
    default: null
  },
  backgroundOpacity: {
    type: Number,
    default: 0.5
  },
  backgroundScale: {
    type: Number,
    default: 1
  },
  backgroundRotation: {
    type: Number,
    default: 0
  }
})

const emit = defineEmits([
  'update:layers',
  'update:currentLayerId',
  'update:canvasScale',
  'update:canvasOffset',
  'addHistory'
])

// 引用
const wrapperRef = ref(null)
const layerCanvases = ref({})

// 绘图状态
const isDrawing = ref(false)
const lastPoint = ref(null)
const points = ref([])

// 鼠标状态
const isMouseOverCanvas = ref(false)
const mousePosition = ref({ x: 0, y: 0 })

// 触摸状态
const isPinching = ref(false)
const initialPinchDistance = ref(0)
const initialScale = ref(1)
const initialOffset = ref({ x: 0, y: 0 })
const lastTouchCenter = ref({ x: 0, y: 0 })

// 用于撤销的绘图数据
const currentDrawingData = ref(null)

// 计算可见图层
const visibleLayers = computed(() => {
  return props.layers.filter(layer => layer.visible)
})

// 容器样式
const containerStyle = computed(() => {
  return {
    transform: `translate(${props.canvasOffset.x}px, ${props.canvasOffset.y}px) scale(${props.canvasScale})`,
    transformOrigin: 'center center'
  }
})

// 背景样式
const backgroundStyle = computed(() => {
  return {
    opacity: props.backgroundOpacity || 0.5,
    transform: `translate(${props.canvasOffset.x}px, ${props.canvasOffset.y}px) scale(${props.canvasScale * (props.backgroundScale || 1)}) rotate(${props.backgroundRotation || 0}deg)`,
    transformOrigin: 'center center'
  }
})

// 光标样式
const cursorStyle = computed(() => {
  const size = props.brushSize * 2
  return {
    width: `${size}px`,
    height: `${size}px`,
    borderColor: props.currentTool === 'brush' ? props.currentColor : '#ff0000',
    left: `${mousePosition.value.x}px`,
    top: `${mousePosition.value.y}px`
  }
})

// 设置图层 canvas 引用
function setLayerCanvas(el, layerId) {
  if (el) {
    layerCanvases.value[layerId] = el
    nextTick(() => {
      initializeLayerCanvas(layerId)
    })
  }
}

// 初始化图层 canvas
function initializeLayerCanvas(layerId) {
  const canvas = layerCanvases.value[layerId]
  if (!canvas) return
  
  const layer = props.layers.find(l => l.id === layerId)
  if (!layer) return
  
  // 如果图层还没有 canvas，创建一个
  if (!layer.canvas) {
    layer.canvas = document.createElement('canvas')
    layer.canvas.width = layer.width
    layer.canvas.height = layer.height
    const ctx = layer.canvas.getContext('2d')
    ctx.clearRect(0, 0, layer.width, layer.height)
  }
  
  // 绘制图层内容到显示 canvas
  const ctx = canvas.getContext('2d')
  ctx.clearRect(0, 0, layer.width, layer.height)
  ctx.drawImage(layer.canvas, 0, 0)
}

// 获取图层 z-index
function getLayerZIndex(layerId) {
  return props.layers.findIndex(l => l.id === layerId) + 1
}

// 获取当前图层
function getCurrentLayer() {
  return props.layers.find(l => l.id === props.currentLayerId)
}

// 获取当前图层的 canvas 上下文
function getCurrentContext() {
  const layer = getCurrentLayer()
  if (!layer || !layer.canvas) return null
  return layer.canvas.getContext('2d')
}

// 转换鼠标坐标到画布坐标
function getCanvasCoordinates(e) {
  if (!wrapperRef.value) return { x: 0, y: 0 }
  
  const rect = wrapperRef.value.getBoundingClientRect()
  const centerX = rect.width / 2
  const centerY = rect.height / 2
  
  // 计算鼠标相对于中心的位置
  const mouseX = e.clientX - rect.left - centerX
  const mouseY = e.clientY - rect.top - centerY
  
  // 应用反向变换
  const x = (mouseX - props.canvasOffset.x) / props.canvasScale + 400 // 800/2
  const y = (mouseY - props.canvasOffset.y) / props.canvasScale + 300 // 600/2
  
  return { x, y }
}

// 开始绘图
function handleMouseDown(e) {
  // 左键点击
  if (e.button !== 0) return
  
  const coords = getCanvasCoordinates(e)
  const layer = getCurrentLayer()
  
  if (!layer) return
  
  // 确保图层 canvas 存在
  if (!layer.canvas) {
    layer.canvas = document.createElement('canvas')
    layer.canvas.width = layer.width
    layer.canvas.height = layer.height
    const ctx = layer.canvas.getContext('2d')
    ctx.clearRect(0, 0, layer.width, layer.height)
  }
  
  // 记录当前图层状态用于撤销
  currentDrawingData.value = layer.canvas.toDataURL()
  
  isDrawing.value = true
  lastPoint.value = coords
  points.value = [coords]
  
  // 开始绘制
  startDrawing(coords)
}

// 鼠标移动
function handleMouseMove(e) {
  // 更新鼠标位置（用于光标预览）
  if (wrapperRef.value) {
    const rect = wrapperRef.value.getBoundingClientRect()
    mousePosition.value = {
      x: e.clientX - rect.left,
      y: e.clientY - rect.top
    }
  }
  
  if (!isDrawing.value) return
  
  const coords = getCanvasCoordinates(e)
  points.value.push(coords)
  
  // 使用贝塞尔曲线平滑绘制
  smoothDraw(coords)
  
  lastPoint.value = coords
  
  // 更新显示
  updateLayerDisplay(props.currentLayerId)
}

// 鼠标进入
function handleMouseEnter(e) {
  isMouseOverCanvas.value = true
  // 初始化鼠标位置
  if (wrapperRef.value) {
    const rect = wrapperRef.value.getBoundingClientRect()
    mousePosition.value = {
      x: e.clientX - rect.left,
      y: e.clientY - rect.top
    }
  }
}

// 鼠标离开
function handleMouseLeave() {
  isMouseOverCanvas.value = false
  // 如果正在绘制，结束绘制
  if (isDrawing.value) {
    handleMouseUp()
  }
}

// 鼠标抬起
function handleMouseUp() {
  if (!isDrawing.value) return
  
  isDrawing.value = false
  
  // 添加到历史记录
  if (currentDrawingData.value) {
    const layer = getCurrentLayer()
    if (layer) {
      // 保存当前值到局部变量，确保闭包使用正确的值
      const savedLayerId = props.currentLayerId
      const savedPreviousData = currentDrawingData.value
      const newData = layer.canvas.toDataURL()
      
      emit('addHistory', {
        type: 'draw',
        layerId: savedLayerId,
        previousData: savedPreviousData,
        newData,
        undo: () => {
          restoreLayerData(savedLayerId, savedPreviousData)
        },
        redo: () => {
          restoreLayerData(savedLayerId, newData)
        }
      })
    }
  }
  
  currentDrawingData.value = null
  points.value = []
  lastPoint.value = null
}

// 滚轮缩放
function handleWheel(e) {
  e.preventDefault()
  
  const delta = e.deltaY > 0 ? -0.1 : 0.1
  const newScale = Math.max(0.1, Math.min(5, props.canvasScale + delta))
  
  emit('update:canvasScale', newScale)
}

// 开始触摸
function handleTouchStart(e) {
  e.preventDefault()
  
  if (e.touches.length === 2) {
    // 双指捏合
    isPinching.value = true
    initialPinchDistance.value = getPinchDistance(e.touches)
    initialScale.value = props.canvasScale
    initialOffset.value = { ...props.canvasOffset }
    lastTouchCenter.value = getTouchCenter(e.touches)
  } else if (e.touches.length === 1) {
    // 单指绘制
    const touch = e.touches[0]
    const mouseEvent = {
      clientX: touch.clientX,
      clientY: touch.clientY,
      button: 0
    }
    handleMouseDown(mouseEvent)
  }
}

// 触摸移动
function handleTouchMove(e) {
  e.preventDefault()
  
  if (isPinching.value && e.touches.length === 2) {
    // 双指缩放和平移
    const currentDistance = getPinchDistance(e.touches)
    const currentCenter = getTouchCenter(e.touches)
    
    // 计算缩放
    const scaleRatio = currentDistance / initialPinchDistance.value
    const newScale = Math.max(0.1, Math.min(5, initialScale.value * scaleRatio))
    
    // 计算平移
    const deltaX = currentCenter.x - lastTouchCenter.value.x
    const deltaY = currentCenter.y - lastTouchCenter.value.y
    
    const newOffset = {
      x: props.canvasOffset.x + deltaX,
      y: props.canvasOffset.y + deltaY
    }
    
    emit('update:canvasScale', newScale)
    emit('update:canvasOffset', newOffset)
    
    lastTouchCenter.value = currentCenter
  } else if (e.touches.length === 1) {
    // 单指绘制
    const touch = e.touches[0]
    const mouseEvent = {
      clientX: touch.clientX,
      clientY: touch.clientY
    }
    handleMouseMove(mouseEvent)
  }
}

// 触摸结束
function handleTouchEnd(e) {
  if (e.touches.length < 2) {
    isPinching.value = false
  }
  
  if (e.touches.length === 0) {
    handleMouseUp()
  }
}

// 获取捏合距离
function getPinchDistance(touches) {
  const dx = touches[0].clientX - touches[1].clientX
  const dy = touches[0].clientY - touches[1].clientY
  return Math.sqrt(dx * dx + dy * dy)
}

// 获取触摸中心
function getTouchCenter(touches) {
  return {
    x: (touches[0].clientX + touches[1].clientX) / 2,
    y: (touches[0].clientY + touches[1].clientY) / 2
  }
}

// 开始绘制
function startDrawing(point) {
  const ctx = getCurrentContext()
  if (!ctx) return
  
  setupContext(ctx)
  
  ctx.beginPath()
  ctx.arc(point.x, point.y, props.brushSize / 2, 0, Math.PI * 2)
  
  if (props.currentTool === 'eraser') {
    ctx.save()
    ctx.globalCompositeOperation = 'destination-out'
    ctx.fill()
    ctx.restore()
  } else {
    ctx.fill()
  }
}

// 平滑绘制（使用贝塞尔曲线）
function smoothDraw(point) {
  const ctx = getCurrentContext()
  if (!ctx || points.value.length < 3) return
  
  setupContext(ctx)
  
  // 获取最近的三个点
  const pointsArray = points.value
  const lastIndex = pointsArray.length - 1
  
  // 使用二次贝塞尔曲线连接点
  const xc = (pointsArray[lastIndex - 1].x + pointsArray[lastIndex].x) / 2
  const yc = (pointsArray[lastIndex - 1].y + pointsArray[lastIndex].y) / 2
  
  ctx.beginPath()
  ctx.moveTo(pointsArray[lastIndex - 2].x, pointsArray[lastIndex - 2].y)
  ctx.quadraticCurveTo(pointsArray[lastIndex - 1].x, pointsArray[lastIndex - 1].y, xc, yc)
  
  if (props.currentTool === 'eraser') {
    ctx.save()
    ctx.globalCompositeOperation = 'destination-out'
    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'
    ctx.lineWidth = props.brushSize
    ctx.stroke()
    ctx.restore()
  } else {
    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'
    ctx.lineWidth = props.brushSize
    ctx.stroke()
  }
}

// 设置上下文
function setupContext(ctx) {
  ctx.globalAlpha = props.brushOpacity
  
  if (props.currentTool === 'brush') {
    ctx.globalCompositeOperation = 'source-over'
    ctx.fillStyle = props.currentColor
    ctx.strokeStyle = props.currentColor
  } else if (props.currentTool === 'eraser') {
    ctx.globalCompositeOperation = 'destination-out'
  }
}

// 更新图层显示
function updateLayerDisplay(layerId) {
  const displayCanvas = layerCanvases.value[layerId]
  const layer = props.layers.find(l => l.id === layerId)
  
  if (!displayCanvas || !layer || !layer.canvas) return
  
  const ctx = displayCanvas.getContext('2d')
  ctx.clearRect(0, 0, layer.width, layer.height)
  ctx.drawImage(layer.canvas, 0, 0)
}

// 恢复图层数据
function restoreLayerData(layerId, dataUrl) {
  const layer = props.layers.find(l => l.id === layerId)
  if (!layer) return
  
  const img = new Image()
  img.onload = () => {
    if (!layer.canvas) {
      layer.canvas = document.createElement('canvas')
      layer.canvas.width = layer.width
      layer.canvas.height = layer.height
    }
    
    const ctx = layer.canvas.getContext('2d')
    ctx.clearRect(0, 0, layer.width, layer.height)
    ctx.drawImage(img, 0, 0)
    
    updateLayerDisplay(layerId)
  }
  img.src = dataUrl
}

// 监听图层变化
watch(() => props.layers, (newLayers) => {
  nextTick(() => {
    newLayers.forEach(layer => {
      if (layer.id) {
        initializeLayerCanvas(layer.id)
      }
    })
  })
}, { deep: true })

// 监听当前图层变化
watch(() => props.currentLayerId, (newId) => {
  if (newId) {
    nextTick(() => {
      initializeLayerCanvas(newId)
    })
  }
})
</script>

<style scoped>
.canvas-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  cursor: crosshair;
  background-color: #e8e8e8;
  background-image: 
    linear-gradient(45deg, #d0d0d0 25%, transparent 25%), 
    linear-gradient(-45deg, #d0d0d0 25%, transparent 25%), 
    linear-gradient(45deg, transparent 75%, #d0d0d0 75%), 
    linear-gradient(-45deg, transparent 75%, #d0d0d0 75%);
  background-size: 20px 20px;
  background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
}

.background-layer {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
  z-index: 0;
}

.background-image {
  max-width: 800px;
  max-height: 600px;
  object-fit: contain;
}

.layers-container {
  position: absolute;
  top: 50%;
  left: 50%;
  transform-origin: center center;
  pointer-events: none;
}

.layer-canvas {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  border: 1px solid #ccc;
  background-color: transparent;
  pointer-events: none;
}

.cursor-preview {
  position: absolute;
  border: 2px solid;
  border-radius: 50%;
  pointer-events: none;
  transform: translate(-50%, -50%);
  z-index: 1000;
}

.brush-cursor {
  border-color: #000;
}

.eraser-cursor {
  border-color: #ff0000;
  background-color: rgba(255, 255, 255, 0.3);
}
</style>
