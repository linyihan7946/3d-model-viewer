<script setup lang="ts">
interface Props {
  modelUrl: string
  showGrid: boolean
  autoRotate: boolean
}

const props = defineProps<Props>()
const emit = defineEmits<{
  'update:modelUrl': [url: string]
  'update:showGrid': [show: boolean]
  'update:autoRotate': [rotate: boolean]
}>()

// 预设模型列表
const presetModels = [
  {
    name: '鸭子',
    url: 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/Duck/glTF-Binary/Duck.glb'
  },
  {
    name: '小卡车',
    url: 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/CesiumMilkTruck/glTF-Binary/CesiumMilkTruck.glb'
  },
  {
    name: '战损头盔',
    url: 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/DamagedHelmet/glTF-Binary/DamagedHelmet.glb'
  }
]

function selectModel(url: string) {
  emit('update:modelUrl', url)
}
</script>

<template>
  <div class="controls">
    <!-- 模型选择 -->
    <div class="control-group">
      <label class="control-label">选择模型:</label>
      <div class="model-buttons">
        <button
          v-for="model in presetModels"
          :key="model.url"
          class="model-btn"
          :class="{ active: props.modelUrl === model.url }"
          @click="selectModel(model.url)"
        >
          {{ model.name }}
        </button>
      </div>
    </div>

    <!-- 自定义 URL -->
    <div class="control-group">
      <label class="control-label">或输入 URL:</label>
      <input
        type="text"
        class="url-input"
        :value="props.modelUrl"
        @input="emit('update:modelUrl', ($event.target as HTMLInputElement).value)"
        placeholder="输入 glTF/GLB 模型 URL"
      />
    </div>

    <!-- 显示选项 -->
    <div class="control-group">
      <label class="control-label">显示选项:</label>
      <div class="toggle-buttons">
        <button
          class="toggle-btn"
          :class="{ active: props.showGrid }"
          @click="emit('update:showGrid', !props.showGrid)"
        >
          网格
        </button>
        <button
          class="toggle-btn"
          :class="{ active: props.autoRotate }"
          @click="emit('update:autoRotate', !props.autoRotate)"
        >
          自动旋转
        </button>
      </div>
    </div>

    <!-- 操作提示 -->
    <div class="control-group">
      <label class="control-label">操作说明:</label>
      <ul class="help-list">
        <li>🖱️ 左键拖拽：旋转模型</li>
        <li>🖱️ 右键拖拽：平移视图</li>
        <li>🖱️ 滚轮滚动：缩放</li>
      </ul>
    </div>
  </div>
</template>

<style scoped lang="scss">
.controls {
  position: absolute;
  top: 20px;
  left: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  backdrop-filter: blur(10px);
  max-width: 320px;
  z-index: 100;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-label {
  font-size: 13px;
  font-weight: 600;
  color: #333;
}

.model-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.model-btn {
  padding: 6px 12px;
  border: 1px solid #e5e5e5;
  background: white;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  
  &:hover {
    background: #f5f5f5;
  }
  
  &.active {
    background: #0066ff;
    color: white;
    border-color: #0066ff;
  }
}

.url-input {
  padding: 8px 12px;
  border: 1px solid #e5e5e5;
  border-radius: 6px;
  font-size: 13px;
  width: 100%;
  
  &:focus {
    outline: none;
    border-color: #0066ff;
  }
}

.toggle-buttons {
  display: flex;
  gap: 8px;
}

.toggle-btn {
  flex: 1;
  padding: 8px 16px;
  border: 1px solid #e5e5e5;
  background: white;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  
  &:hover {
    background: #f5f5f5;
  }
  
  &.active {
    background: #0066ff;
    color: white;
    border-color: #0066ff;
  }
}

.help-list {
  margin: 0;
  padding-left: 16px;
  font-size: 12px;
  color: #666;
  line-height: 1.8;
}
</style>
