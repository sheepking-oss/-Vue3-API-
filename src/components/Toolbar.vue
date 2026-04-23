<template>
  <div class="toolbar">
    <!-- 工具选择 -->
    <div class="tool-section">
      <h3>工具</h3>
      <div class="tool-buttons">
        <button 
          :class="['tool-btn', { active: currentTool === 'brush' }]"
          @click="$emit('update:currentTool', 'brush')"
          title="画笔 (B)"
        >
          <span class="tool-icon">✏️</span>
          画笔
        </button>
        <button 
          :class="['tool-btn', { active: currentTool === 'eraser' }]"
          @click="$emit('update:currentTool', 'eraser')"
          title="橡皮 (E)"
        >
          <span class="tool-icon">🧽</span>
          橡皮
        </button>
      </div>
    </div>
    
    <!-- 画笔设置 -->
    <div class="tool-section">
      <h3>画笔设置</h3>
      
      <!-- 画笔粗细 -->
      <div class="setting-group">
        <label>粗细: {{ brushSize }}px</label>
        <input 
          type="range" 
          min="1" 
          max="50" 
          :value="brushSize"
          @input="$emit('update:brushSize', Number($event.target.value))"
          class="slider"
        />
      </div>
      
      <!-- 画笔透明度 -->
      <div class="setting-group">
        <label>透明度: {{ Math.round(brushOpacity * 100) }}%</label>
        <input 
          type="range" 
          min="0.1" 
          max="1" 
          step="0.1" 
          :value="brushOpacity"
          @input="$emit('update:brushOpacity', Number($event.target.value))"
          class="slider"
        />
      </div>
    </div>
    
    <!-- 颜色选择 -->
    <div class="tool-section">
      <h3>颜色</h3>
      
      <!-- 取色板 -->
      <div class="color-palette">
        <div 
          v-for="color in presetColors" 
          :key="color"
          :class="['color-swatch', { active: currentColor === color }]"
          :style="{ backgroundColor: color }"
          @click="$emit('update:currentColor', color)"
        ></div>
      </div>
      
      <!-- 自定义颜色 -->
      <div class="custom-color">
        <label>自定义颜色:</label>
        <input 
          type="color" 
          :value="currentColor"
          @input="$emit('update:currentColor', $event.target.value)"
          class="color-input"
        />
        <div class="rgb-inputs">
          <div class="rgb-input">
            <label>R</label>
            <input 
              type="number" 
              min="0" 
              max="255" 
              :value="rgb.r"
              @input="updateRgb('r', $event.target.value)"
            />
          </div>
          <div class="rgb-input">
            <label>G</label>
            <input 
              type="number" 
              min="0" 
              max="255" 
              :value="rgb.g"
              @input="updateRgb('g', $event.target.value)"
            />
          </div>
          <div class="rgb-input">
            <label>B</label>
            <input 
              type="number" 
              min="0" 
              max="255" 
              :value="rgb.b"
              @input="updateRgb('b', $event.target.value)"
            />
          </div>
        </div>
      </div>
    </div>
    
    <!-- 撤销/重做 -->
    <div class="tool-section">
      <h3>历史</h3>
      <div class="history-buttons">
        <button 
          class="history-btn"
          @click="$emit('undo')"
          title="撤销 (Ctrl+Z)"
        >
          ↩️ 撤销
        </button>
        <button 
          class="history-btn"
          @click="$emit('redo')"
          title="重做 (Ctrl+Y)"
        >
          ↪️ 重做
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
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
  }
})

const emit = defineEmits([
  'update:currentTool',
  'update:brushSize',
  'update:brushOpacity',
  'update:currentColor',
  'undo',
  'redo'
])

// 预设颜色
const presetColors = [
  '#000000', '#FFFFFF', '#FF0000', '#00FF00', '#0000FF',
  '#FFFF00', '#FF00FF', '#00FFFF', '#FFA500', '#800080',
  '#008000', '#000080', '#808080', '#FFC0CB', '#A52A2A',
  '#DEB887', '#5F9EA0', '#7FFF00', '#D2691E', '#FF7F50'
]

// 计算 RGB 值
const rgb = computed(() => {
  // 将十六进制颜色转换为 RGB
  const hex = props.currentColor.replace('#', '')
  const r = parseInt(hex.substring(0, 2), 16)
  const g = parseInt(hex.substring(2, 4), 16)
  const b = parseInt(hex.substring(4, 6), 16)
  return { r, g, b }
})

// 更新 RGB 值
function updateRgb(channel, value) {
  const numValue = parseInt(value)
  if (isNaN(numValue) || numValue < 0 || numValue > 255) return
  
  const newRgb = { ...rgb.value }
  newRgb[channel] = numValue
  
  // 转换为十六进制
  const hex = '#' + 
    newRgb.r.toString(16).padStart(2, '0') +
    newRgb.g.toString(16).padStart(2, '0') +
    newRgb.b.toString(16).padStart(2, '0')
  
  emit('update:currentColor', hex.toUpperCase())
}
</script>

<style scoped>
.toolbar {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.tool-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.tool-section h3 {
  font-size: 14px;
  color: #666;
  margin: 0;
  padding-bottom: 5px;
  border-bottom: 1px solid #e0e0e0;
}

.tool-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.tool-btn {
  flex: 1;
  min-width: 80px;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: #fff;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.tool-btn:hover {
  border-color: #4a90d9;
}

.tool-btn.active {
  background-color: #4a90d9;
  color: white;
  border-color: #4a90d9;
}

.tool-icon {
  font-size: 20px;
}

.setting-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.setting-group label {
  font-size: 13px;
  color: #555;
}

.slider {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #ddd;
  outline: none;
  -webkit-appearance: none;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #4a90d9;
  cursor: pointer;
}

.slider::-moz-range-thumb {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #4a90d9;
  cursor: pointer;
  border: none;
}

.color-palette {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 5px;
}

.color-swatch {
  width: 30px;
  height: 30px;
  border-radius: 4px;
  cursor: pointer;
  border: 2px solid transparent;
  transition: transform 0.2s;
}

.color-swatch:hover {
  transform: scale(1.1);
}

.color-swatch.active {
  border-color: #333;
  box-shadow: 0 0 0 2px #fff, 0 0 0 4px #333;
}

.custom-color {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 10px;
}

.custom-color label {
  font-size: 13px;
  color: #555;
}

.color-input {
  width: 100%;
  height: 40px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.rgb-inputs {
  display: flex;
  gap: 10px;
}

.rgb-input {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.rgb-input label {
  font-size: 12px;
  color: #666;
}

.rgb-input input {
  width: 100%;
  padding: 5px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 13px;
}

.history-buttons {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.history-btn {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: #fff;
  cursor: pointer;
  transition: all 0.2s;
  font-size: 14px;
}

.history-btn:hover {
  border-color: #4a90d9;
  background-color: #f5f9ff;
}
</style>
