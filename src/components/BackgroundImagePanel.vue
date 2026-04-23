<template>
  <div class="background-panel">
    <div class="panel-header">
      <h3>背景图片</h3>
    </div>
    
    <div class="panel-content">
      <!-- 导入图片按钮 -->
      <div class="import-section">
        <input 
          type="file" 
          ref="fileInput"
          accept="image/*"
          @change="handleFileSelect"
          style="display: none;"
        />
        <button class="import-btn" @click="fileInput.click()">
          📷 导入背景图片
        </button>
        
        <button 
          v-if="backgroundImage"
          class="remove-btn"
          @click="removeBackground"
        >
          🗑️ 移除背景
        </button>
      </div>
      
      <!-- 背景图片设置 -->
      <div v-if="backgroundImage" class="settings-section">
        <!-- 透明度 -->
        <div class="setting-group">
          <label>透明度: {{ Math.round(backgroundOpacity * 100) }}%</label>
          <input 
            type="range" 
            min="0.1" 
            max="1" 
            step="0.1" 
            :value="backgroundOpacity"
            @input="$emit('update:backgroundOpacity', Number($event.target.value))"
            class="slider"
          />
        </div>
        
        <!-- 缩放 -->
        <div class="setting-group">
          <label>缩放: {{ Math.round(backgroundScale * 100) }}%</label>
          <input 
            type="range" 
            min="0.1" 
            max="3" 
            step="0.1" 
            :value="backgroundScale"
            @input="$emit('update:backgroundScale', Number($event.target.value))"
            class="slider"
          />
        </div>
        
        <!-- 旋转 -->
        <div class="setting-group">
          <label>旋转: {{ backgroundRotation }}°</label>
          <input 
            type="range" 
            min="0" 
            max="360" 
            step="1" 
            :value="backgroundRotation"
            @input="$emit('update:backgroundRotation', Number($event.target.value))"
            class="slider"
          />
        </div>
        
        <!-- 重置按钮 -->
        <button class="reset-btn" @click="resetSettings">
          🔄 重置设置
        </button>
      </div>
      
      <!-- 预览 -->
      <div v-if="backgroundImage" class="preview-section">
        <h4>预览</h4>
        <div class="preview-container">
          <img :src="backgroundImage" alt="背景图片预览" class="preview-image" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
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
  'update:backgroundImage',
  'update:backgroundOpacity',
  'update:backgroundScale',
  'update:backgroundRotation'
])

const fileInput = ref(null)

// 处理文件选择
function handleFileSelect(event) {
  const file = event.target.files[0]
  if (!file) return
  
  // 检查是否为图片
  if (!file.type.startsWith('image/')) {
    alert('请选择图片文件')
    return
  }
  
  // 读取图片文件
  const reader = new FileReader()
  reader.onload = (e) => {
    emit('update:backgroundImage', e.target.result)
  }
  reader.readAsDataURL(file)
  
  // 重置文件输入
  event.target.value = ''
}

// 移除背景图片
function removeBackground() {
  emit('update:backgroundImage', null)
  resetSettings()
}

// 重置设置
function resetSettings() {
  emit('update:backgroundOpacity', 0.5)
  emit('update:backgroundScale', 1)
  emit('update:backgroundRotation', 0)
}
</script>

<style scoped>
.background-panel {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background-color: #fff;
  border-radius: 4px;
}

.panel-header {
  padding-bottom: 10px;
  border-bottom: 1px solid #e0e0e0;
}

.panel-header h3 {
  font-size: 14px;
  color: #666;
  margin: 0;
}

.panel-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.import-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.import-btn, .remove-btn {
  padding: 10px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.import-btn {
  background-color: #4a90d9;
  color: white;
}

.import-btn:hover {
  background-color: #3a7bc8;
}

.remove-btn {
  background-color: #f0f0f0;
  color: #e74c3c;
}

.remove-btn:hover {
  background-color: #ffebee;
}

.settings-section {
  display: flex;
  flex-direction: column;
  gap: 15px;
  padding-top: 10px;
  border-top: 1px solid #e0e0e0;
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

.reset-btn {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: #fff;
  color: #666;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
}

.reset-btn:hover {
  border-color: #4a90d9;
  background-color: #f5f9ff;
}

.preview-section {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-top: 10px;
  border-top: 1px solid #e0e0e0;
}

.preview-section h4 {
  font-size: 13px;
  color: #666;
  margin: 0;
}

.preview-container {
  width: 100%;
  height: 100px;
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f9f9f9;
}

.preview-image {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}
</style>
