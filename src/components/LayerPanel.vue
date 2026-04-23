<template>
  <div class="layer-panel">
    <div class="panel-header">
      <h3>图层</h3>
      <button class="add-layer-btn" @click="addLayer" title="新建图层">
        + 新建图层
      </button>
    </div>
    
    <div class="layer-list">
      <div 
        v-for="(layer, index) in reversedLayers" 
        :key="layer.id"
        :class="['layer-item', { active: currentLayerId === layer.id }]"
        @click="selectLayer(layer.id)"
      >
        <div class="layer-preview">
          <canvas 
            :ref="el => setLayerPreview(el, layer.id)"
            :width="50"
            :height="40"
          ></canvas>
        </div>
        
        <div class="layer-info">
          <div class="layer-name">{{ layer.name }}</div>
          <div class="layer-opacity">不透明度: {{ Math.round(layer.opacity * 100) }}%</div>
        </div>
        
        <div class="layer-actions">
          <button 
            class="action-icon"
            :class="{ inactive: !layer.visible }"
            @click.stop="toggleVisibility(layer.id)"
            :title="layer.visible ? '隐藏图层' : '显示图层'"
          >
            {{ layer.visible ? '👁️' : '👁️‍🗨️' }}
          </button>
          
          <button 
            class="action-icon"
            @click.stop="moveLayerUp(layer.id)"
            title="上移图层"
            :disabled="index === layers.length - 1"
          >
            ▲
          </button>
          
          <button 
            class="action-icon"
            @click.stop="moveLayerDown(layer.id)"
            title="下移图层"
            :disabled="index === 0"
          >
            ▼
          </button>
          
          <button 
            class="action-icon delete"
            @click.stop="deleteLayer(layer.id)"
            title="删除图层"
            :disabled="layers.length <= 1"
          >
            🗑️
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick } from 'vue'

const props = defineProps({
  layers: {
    type: Array,
    default: () => []
  },
  currentLayerId: {
    type: String,
    default: null
  }
})

const emit = defineEmits([
  'update:layers',
  'update:currentLayerId',
  'addHistory'
])

// 图层预览画布引用
const layerPreviews = ref({})

// 反转图层顺序（从顶层到底层显示）
const reversedLayers = computed(() => {
  return [...props.layers].reverse()
})

// 设置图层预览画布引用
function setLayerPreview(el, layerId) {
  if (el) {
    layerPreviews.value[layerId] = el
    nextTick(() => {
      updateLayerPreview(layerId)
    })
  }
}

// 更新图层预览
function updateLayerPreview(layerId) {
  const previewCanvas = layerPreviews.value[layerId]
  if (!previewCanvas) return
  
  const layer = props.layers.find(l => l.id === layerId)
  if (!layer || !layer.canvas) return
  
  const ctx = previewCanvas.getContext('2d')
  const previewWidth = previewCanvas.width
  const previewHeight = previewCanvas.height
  
  // 清空预览
  ctx.clearRect(0, 0, previewWidth, previewHeight)
  
  // 绘制背景网格（表示透明）
  const gridSize = 5
  for (let x = 0; x < previewWidth; x += gridSize) {
    for (let y = 0; y < previewHeight; y += gridSize) {
      if ((x + y) / gridSize % 2 === 0) {
        ctx.fillStyle = '#e0e0e0'
      } else {
        ctx.fillStyle = '#ffffff'
      }
      ctx.fillRect(x, y, gridSize, gridSize)
    }
  }
  
  // 计算缩放比例
  const scaleX = previewWidth / layer.width
  const scaleY = previewHeight / layer.height
  const scale = Math.min(scaleX, scaleY)
  
  // 绘制图层内容
  ctx.save()
  ctx.scale(scale, scale)
  ctx.drawImage(layer.canvas, 0, 0)
  ctx.restore()
}

// 监听图层变化，更新预览
watch(() => props.layers, () => {
  nextTick(() => {
    props.layers.forEach(layer => {
      updateLayerPreview(layer.id)
    })
  })
}, { deep: true })

// 添加新图层
function addLayer() {
  const newLayer = {
    id: Date.now().toString(),
    name: `图层 ${props.layers.length + 1}`,
    visible: true,
    opacity: 1,
    canvas: null,
    width: 800,
    height: 600
  }
  
  const newLayers = [...props.layers, newLayer]
  
  // 添加到历史记录
  emit('addHistory', {
    type: 'addLayer',
    layerId: newLayer.id,
    previousLayers: JSON.parse(JSON.stringify(props.layers)),
    undo: () => {
      // 撤销：删除刚添加的图层
      const layersToRestore = JSON.parse(JSON.stringify(props.layers))
      emit('update:layers', layersToRestore)
    },
    redo: () => {
      // 重做：重新添加图层
      emit('update:layers', newLayers)
    }
  })
  
  emit('update:layers', newLayers)
  emit('update:currentLayerId', newLayer.id)
}

// 选择图层
function selectLayer(layerId) {
  if (props.currentLayerId !== layerId) {
    emit('update:currentLayerId', layerId)
  }
}

// 切换图层可见性
function toggleVisibility(layerId) {
  const newLayers = props.layers.map(layer => {
    if (layer.id === layerId) {
      return { ...layer, visible: !layer.visible }
    }
    return layer
  })
  
  // 添加到历史记录
  const layer = props.layers.find(l => l.id === layerId)
  emit('addHistory', {
    type: 'toggleVisibility',
    layerId,
    previousVisible: layer.visible,
    undo: () => {
      const layersToRestore = props.layers.map(l => {
        if (l.id === layerId) {
          return { ...l, visible: layer.visible }
        }
        return l
      })
      emit('update:layers', layersToRestore)
    },
    redo: () => {
      emit('update:layers', newLayers)
    }
  })
  
  emit('update:layers', newLayers)
}

// 上移图层
function moveLayerUp(layerId) {
  const index = props.layers.findIndex(l => l.id === layerId)
  if (index < props.layers.length - 1) {
    const newLayers = [...props.layers]
    const temp = newLayers[index]
    newLayers[index] = newLayers[index + 1]
    newLayers[index + 1] = temp
    
    // 添加到历史记录
    emit('addHistory', {
      type: 'moveLayer',
      layerId,
      fromIndex: index,
      toIndex: index + 1,
      undo: () => {
        const layersToRestore = [...props.layers]
        const temp = layersToRestore[index + 1]
        layersToRestore[index + 1] = layersToRestore[index]
        layersToRestore[index] = temp
        emit('update:layers', layersToRestore)
      },
      redo: () => {
        emit('update:layers', newLayers)
      }
    })
    
    emit('update:layers', newLayers)
  }
}

// 下移图层
function moveLayerDown(layerId) {
  const index = props.layers.findIndex(l => l.id === layerId)
  if (index > 0) {
    const newLayers = [...props.layers]
    const temp = newLayers[index]
    newLayers[index] = newLayers[index - 1]
    newLayers[index - 1] = temp
    
    // 添加到历史记录
    emit('addHistory', {
      type: 'moveLayer',
      layerId,
      fromIndex: index,
      toIndex: index - 1,
      undo: () => {
        const layersToRestore = [...props.layers]
        const temp = layersToRestore[index - 1]
        layersToRestore[index - 1] = layersToRestore[index]
        layersToRestore[index] = temp
        emit('update:layers', layersToRestore)
      },
      redo: () => {
        emit('update:layers', newLayers)
      }
    })
    
    emit('update:layers', newLayers)
  }
}

// 删除图层
function deleteLayer(layerId) {
  if (props.layers.length <= 1) return
  
  const index = props.layers.findIndex(l => l.id === layerId)
  const layerToDelete = props.layers[index]
  const newLayers = props.layers.filter(l => l.id !== layerId)
  
  // 如果删除的是当前图层，选择上一个图层
  let newCurrentLayerId = props.currentLayerId
  if (props.currentLayerId === layerId) {
    const newIndex = Math.max(0, index - 1)
    newCurrentLayerId = newLayers[newIndex].id
  }
  
  // 添加到历史记录
  emit('addHistory', {
    type: 'deleteLayer',
    layerId,
    layerData: JSON.parse(JSON.stringify(layerToDelete)),
    index,
    previousCurrentLayerId: props.currentLayerId,
    undo: () => {
      const layersToRestore = [...props.layers]
      layersToRestore.splice(index, 0, layerToDelete)
      emit('update:layers', layersToRestore)
      emit('update:currentLayerId', props.currentLayerId)
    },
    redo: () => {
      emit('update:layers', newLayers)
      emit('update:currentLayerId', newCurrentLayerId)
    }
  })
  
  emit('update:layers', newLayers)
  emit('update:currentLayerId', newCurrentLayerId)
}
</script>

<style scoped>
.layer-panel {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background-color: #fff;
  border-radius: 4px;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 10px;
  border-bottom: 1px solid #e0e0e0;
}

.panel-header h3 {
  font-size: 14px;
  color: #666;
  margin: 0;
}

.add-layer-btn {
  padding: 5px 10px;
  border: none;
  border-radius: 4px;
  background-color: #4a90d9;
  color: white;
  font-size: 13px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-layer-btn:hover {
  background-color: #3a7bc8;
}

.layer-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 400px;
  overflow-y: auto;
}

.layer-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px;
  border: 2px solid #e0e0e0;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s;
}

.layer-item:hover {
  border-color: #c0c0c0;
  background-color: #f9f9f9;
}

.layer-item.active {
  border-color: #4a90d9;
  background-color: #f0f7ff;
}

.layer-preview {
  width: 50px;
  height: 40px;
  border: 1px solid #ddd;
  border-radius: 2px;
  overflow: hidden;
  background-color: #fff;
  background-image: 
    linear-gradient(45deg, #e0e0e0 25%, transparent 25%), 
    linear-gradient(-45deg, #e0e0e0 25%, transparent 25%), 
    linear-gradient(45deg, transparent 75%, #e0e0e0 75%), 
    linear-gradient(-45deg, transparent 75%, #e0e0e0 75%);
  background-size: 10px 10px;
  background-position: 0 0, 0 5px, 5px -5px, -5px 0px;
}

.layer-preview canvas {
  width: 100%;
  height: 100%;
}

.layer-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.layer-name {
  font-size: 13px;
  color: #333;
  font-weight: 500;
}

.layer-opacity {
  font-size: 11px;
  color: #888;
}

.layer-actions {
  display: flex;
  gap: 5px;
}

.action-icon {
  width: 24px;
  height: 24px;
  border: none;
  border-radius: 4px;
  background-color: #f0f0f0;
  cursor: pointer;
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.action-icon:hover {
  background-color: #e0e0e0;
}

.action-icon:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.action-icon.inactive {
  opacity: 0.5;
}

.action-icon.delete:hover {
  background-color: #ffebee;
}
</style>
