<script setup lang="ts">
import Viewer3D from './components/Viewer3D.vue'
import Controls from './components/Controls.vue'
import { ref } from 'vue'

const modelUrl = ref('https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/Duck/glTF-Binary/Duck.glb')
const showGrid = ref(true)
const autoRotate = ref(true)
</script>

<template>
  <div class="app">
    <!-- 3D 查看器 -->
    <Viewer3D 
      :model-url="modelUrl"
      :show-grid="showGrid"
      :auto-rotate="autoRotate"
    />
    
    <!-- 控制面板 -->
    <Controls 
      v-model:model-url="modelUrl"
      v-model:show-grid="showGrid"
      v-model:auto-rotate="autoRotate"
    />
  </div>
</template>

<style>
.app {
  width: 100vw;
  height: 100vh;
  position: relative;
}
</style>
