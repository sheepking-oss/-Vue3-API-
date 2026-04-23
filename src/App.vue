<template>
  <div class="app-container">
    <header class="app-header">
      <h1>Vue3 涂鸦工坊</h1>
      <div class="header-actions">
        <button @click="saveAsPng" class="action-btn">保存为 PNG</button>
        <button @click="saveAsJpg" class="action-btn">保存为 JPG</button>
        <button @click="clearCanvas" class="action-btn danger">清屏</button>
      </div>
    </header>
    
    <div class="main-content">
      <aside class="sidebar left-sidebar">
        <Toolbar 
          :currentTool="currentTool" 
          :brushSize="brushSize"
          :brushOpacity="brushOpacity"
          :currentColor="currentColor"
          @update:currentTool="currentTool = $event"
          @update:brushSize="brushSize = $event"
          @update:brushOpacity="brushOpacity = $event"
          @update:currentColor="currentColor = $event"
          @undo="undo"
          @redo="redo"
        />
      </aside>
      
      <main class="canvas-container">
        <Canvas 
          :layers="layers"
          :currentLayerId="currentLayerId"
          :currentTool="currentTool"
          :brushSize="brushSize"
          :brushOpacity="brushOpacity"
          :currentColor="currentColor"
          :canvasScale="canvasScale"
          :canvasOffset="canvasOffset"
          :backgroundImage="backgroundImage"
          :backgroundOpacity="backgroundOpacity"
          :backgroundScale="backgroundScale"
          :backgroundRotation="backgroundRotation"
          @update:layers="layers = $event"
          @update:currentLayerId="currentLayerId = $event"
          @update:canvasScale="canvasScale = $event"
          @update:canvasOffset="canvasOffset = $event"
          @addHistory="addToHistory"
        />
      </main>
      
      <aside class="sidebar right-sidebar">
        <LayerPanel 
          :layers="layers"
          :currentLayerId="currentLayerId"
          @update:layers="layers = $event"
          @update:currentLayerId="currentLayerId = $event"
          @addHistory="addToHistory"
        />
        
        <BackgroundImagePanel 
          :backgroundImage="backgroundImage"
          :backgroundOpacity="backgroundOpacity"
          :backgroundScale="backgroundScale"
          :backgroundRotation="backgroundRotation"
          @update:backgroundImage="backgroundImage = $event"
          @update:backgroundOpacity="backgroundOpacity = $event"
          @update:backgroundScale="backgroundScale = $event"
          @update:backgroundRotation="backgroundRotation = $event"
        />
      </aside>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'
import Toolbar from './components/Toolbar.vue'
import Canvas from './components/Canvas.vue'
import LayerPanel from './components/LayerPanel.vue'
import BackgroundImagePanel from './components/BackgroundImagePanel.vue'

// 工具类型
const currentTool = ref('brush') // 'brush', 'eraser'

// 画笔属性
const brushSize = ref(5)
const brushOpacity = ref(1)
const currentColor = ref('#000000')

// 图层管理
const layers = ref([])
const currentLayerId = ref(null)

// 撤销/重做栈
const historyStack = ref([])
const historyIndex = ref(-1)
const MAX_HISTORY = 100

// 画布变换
const canvasScale = ref(1)
const canvasOffset = reactive({ x: 0, y: 0 })

// 背景图片
const backgroundImage = ref(null)
const backgroundOpacity = ref(0.5)
const backgroundScale = ref(1)
const backgroundRotation = ref(0)

// 初始化
onMounted(() => {
  // 创建初始图层
  addLayer()
  
  // 监听键盘快捷键
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// 添加新图层
function addLayer() {
  const newLayer = {
    id: Date.now().toString(),
    name: `图层 ${layers.value.length + 1}`,
    visible: true,
    opacity: 1,
    canvas: null, // 每个图层都有自己的 canvas
    width: 800,
    height: 600
  }
  
  layers.value.push(newLayer)
  currentLayerId.value = newLayer.id
}

// 添加到历史记录
function addToHistory(action) {
  // 如果在撤销后添加新操作，删除后面的历史记录
  if (historyIndex.value < historyStack.value.length - 1) {
    historyStack.value = historyStack.value.slice(0, historyIndex.value + 1)
  }
  
  // 添加新操作
  historyStack.value.push(action)
  historyIndex.value++
  
  // 限制历史记录数量
  if (historyStack.value.length > MAX_HISTORY) {
    historyStack.value.shift()
    historyIndex.value--
  }
}

// 撤销
function undo() {
  if (historyIndex.value >= 0) {
    const action = historyStack.value[historyIndex.value]
    if (action.undo) {
      action.undo()
    }
    historyIndex.value--
  }
}

// 重做
function redo() {
  if (historyIndex.value < historyStack.value.length - 1) {
    historyIndex.value++
    const action = historyStack.value[historyIndex.value]
    if (action.redo) {
      action.redo()
    }
  }
}

// 合并所有图层为一个 canvas
function mergeLayers() {
  // 创建一个新的 canvas 用于合并
  const mergedCanvas = document.createElement('canvas')
  const width = 800
  const height = 600
  mergedCanvas.width = width
  mergedCanvas.height = height
  
  const ctx = mergedCanvas.getContext('2d')
  
  // 填充白色背景（用于 JPG 格式）
  ctx.fillStyle = '#ffffff'
  ctx.fillRect(0, 0, width, height)
  
  // 绘制背景图片（如果有）
  if (backgroundImage.value) {
    const bgImg = new Image()
    bgImg.src = backgroundImage.value
    
    // 计算背景图片的位置和大小
    const bgScale = backgroundScale.value
    const bgRotation = backgroundRotation.value * Math.PI / 180
    
    ctx.save()
    ctx.globalAlpha = backgroundOpacity.value
    ctx.translate(width / 2, height / 2)
    ctx.rotate(bgRotation)
    ctx.scale(bgScale, bgScale)
    
    // 绘制图片居中
    const imgWidth = bgImg.width || width
    const imgHeight = bgImg.height || height
    ctx.drawImage(bgImg, -imgWidth / 2, -imgHeight / 2)
    
    ctx.restore()
  }
  
  // 按顺序绘制所有可见图层
  layers.value.forEach(layer => {
    if (layer.visible && layer.canvas) {
      ctx.save()
      ctx.globalAlpha = layer.opacity
      ctx.drawImage(layer.canvas, 0, 0)
      ctx.restore()
    }
  })
  
  return mergedCanvas
}

// 清空画布
function clearCanvas() {
  // 记录每个图层的当前状态
  const layerStates = layers.value.map(layer => ({
    id: layer.id,
    data: layer.canvas ? layer.canvas.toDataURL() : null,
    width: layer.width,
    height: layer.height
  }))
  
  // 清空所有图层 - 创建新的 canvas 并替换引用，触发响应式更新
  layers.value.forEach(layer => {
    const newCanvas = document.createElement('canvas')
    newCanvas.width = layer.width
    newCanvas.height = layer.height
    layer.canvas = newCanvas
  })
  
  // 添加到历史记录
  addToHistory({
    type: 'clear',
    layerStates,
    undo: () => {
      // 恢复每个图层的状态
      layerStates.forEach(state => {
        const layer = layers.value.find(l => l.id === state.id)
        if (layer && state.data) {
          const img = new Image()
          img.onload = () => {
            // 创建新的 canvas 并替换引用，触发响应式更新
            const newCanvas = document.createElement('canvas')
            newCanvas.width = state.width
            newCanvas.height = state.height
            const ctx = newCanvas.getContext('2d')
            ctx.drawImage(img, 0, 0)
            layer.canvas = newCanvas
          }
          img.src = state.data
        }
      })
    },
    redo: () => {
      // 重新清空 - 创建新的 canvas 并替换引用
      layers.value.forEach(layer => {
        const newCanvas = document.createElement('canvas')
        newCanvas.width = layer.width
        newCanvas.height = layer.height
        layer.canvas = newCanvas
      })
    }
  })
}

// 保存为 PNG
function saveAsPng() {
  const mergedCanvas = mergeLayers()
  const dataUrl = mergedCanvas.toDataURL('image/png')
  
  // 创建下载链接
  const link = document.createElement('a')
  link.download = `drawing_${Date.now()}.png`
  link.href = dataUrl
  link.click()
}

// 保存为 JPG
function saveAsJpg() {
  const mergedCanvas = mergeLayers()
  const dataUrl = mergedCanvas.toDataURL('image/jpeg', 0.9)
  
  // 创建下载链接
  const link = document.createElement('a')
  link.download = `drawing_${Date.now()}.jpg`
  link.href = dataUrl
  link.click()
}

// 键盘快捷键处理
function handleKeyDown(e) {
  // Ctrl+Z 撤销
  if ((e.ctrlKey || e.metaKey) && e.key === 'z' && !e.shiftKey) {
    e.preventDefault()
    undo()
  }
  
  // Ctrl+Y 或 Ctrl+Shift+Z 重做
  if ((e.ctrlKey || e.metaKey) && (e.key === 'y' || (e.key === 'z' && e.shiftKey))) {
    e.preventDefault()
    redo()
  }
}
</script>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background-color: #f5f5f5;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  z-index: 100;
}

.app-header h1 {
  font-size: 24px;
  color: #333;
  margin: 0;
}

.header-actions {
  display: flex;
  gap: 10px;
}

.action-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background-color: #4a90d9;
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.action-btn:hover {
  background-color: #3a7bc8;
}

.action-btn.danger {
  background-color: #e74c3c;
}

.action-btn.danger:hover {
  background-color: #c0392b;
}

.main-content {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.sidebar {
  width: 250px;
  background-color: #fff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 15px;
  overflow-y: auto;
}

.left-sidebar {
  border-right: 1px solid #e0e0e0;
}

.right-sidebar {
  border-left: 1px solid #e0e0e0;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.canvas-container {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #e8e8e8;
  overflow: hidden;
  position: relative;
}
</style>
