<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

interface Props {
  modelUrl: string
  showGrid?: boolean
  autoRotate?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  showGrid: true,
  autoRotate: true
})

const emit = defineEmits<{
  loaded: []
  error: [error: Error]
  progress: [progress: number]
}>()

const containerRef = ref<HTMLElement | null>(null)

// Three.js 核心对象
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let controls: OrbitControls
let model: THREE.Group | null = null
let gridHelper: THREE.GridHelper
let animationId: number

// 加载状态
const loading = ref(true)
const loadProgress = ref(0)
const errorMessage = ref<string | null>(null)

// 初始化场景
function initScene() {
  if (!containerRef.value) return

  // 场景
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xf5f5f5)

  // 网格辅助
  gridHelper = new THREE.GridHelper(20, 20, 0x888888, 0xdddddd)
  scene.add(gridHelper)

  // 相机
  camera = new THREE.PerspectiveCamera(
    45,
    containerRef.value.clientWidth / containerRef.value.clientHeight,
    0.1,
    1000
  )
  camera.position.set(5, 3, 5)
  camera.lookAt(0, 0, 0)

  // 渲染器
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFSoftShadowMap
  renderer.outputColorSpace = THREE.SRGBColorSpace
  containerRef.value.appendChild(renderer.domElement)

  // 控制器
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.screenSpacePanning = false
  controls.minDistance = 1
  controls.maxDistance = 50
  controls.autoRotate = props.autoRotate
  controls.autoRotateSpeed = 2

  // 灯光
  setupLights()

  // 加载模型
  loadModel(props.modelUrl)

  // 开始渲染
  animate()
}

// 设置灯光
function setupLights() {
  // 环境光
  const ambientLight = new THREE.AmbientLight(0xffffff, 0.6)
  scene.add(ambientLight)

  // 主光源（平行光）
  const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
  directionalLight.position.set(5, 10, 7)
  directionalLight.castShadow = true
  directionalLight.shadow.mapSize.width = 2048
  directionalLight.shadow.mapSize.height = 2048
  scene.add(directionalLight)

  // 补光
  const fillLight = new THREE.DirectionalLight(0xffffff, 0.3)
  fillLight.position.set(-5, 5, -5)
  scene.add(fillLight)
}

// 加载模型
async function loadModel(url: string) {
  if (!url) return

  loading.value = true
  loadProgress.value = 0
  errorMessage.value = null

  // 清理旧模型
  if (model) {
    scene.remove(model)
    model.traverse((child) => {
      if (child instanceof THREE.Mesh) {
        child.geometry.dispose()
        if (Array.isArray(child.material)) {
          child.material.forEach(m => m.dispose())
        } else {
          child.material.dispose()
        }
      }
    })
    model = null
  }

  const loader = new GLTFLoader()
  
  try {
    const gltf = await new Promise<THREE.GLTF>((resolve, reject) => {
      loader.load(
        url,
        resolve,
        (xhr) => {
          loadProgress.value = xhr.loaded / xhr.total
          emit('progress', loadProgress.value)
        },
        reject
      )
    })

    model = gltf.scene
    
    // 计算模型中心并居中
    const box = new THREE.Box3().setFromObject(model)
    const center = box.getCenter(new THREE.Vector3())
    const size = box.getSize(new THREE.Vector3())
    
    model.position.sub(center)
    
    // 调整相机距离
    const maxDim = Math.max(size.x, size.y, size.z)
    const fov = camera.fov * (Math.PI / 180)
    let cameraZ = Math.abs(maxDim / 2 / Math.tan(fov / 2))
    cameraZ *= 2.5
    camera.position.set(cameraZ, cameraZ * 0.6, cameraZ)
    camera.lookAt(0, 0, 0)
    controls.target.set(0, 0, 0)
    controls.update()

    // 设置阴影
    model.traverse((child) => {
      if (child instanceof THREE.Mesh) {
        child.castShadow = true
        child.receiveShadow = true
      }
    })

    scene.add(model)
    loading.value = false
    emit('loaded')
  } catch (error) {
    console.error('模型加载失败:', error)
    errorMessage.value = error instanceof Error ? error.message : '加载失败'
    loading.value = false
    emit('error', error instanceof Error ? error : new Error('加载失败'))
  }
}

// 渲染循环
function animate() {
  animationId = requestAnimationFrame(animate)
  controls.update()
  renderer.render(scene, camera)
}

// 处理窗口大小变化
function handleResize() {
  if (!containerRef.value || !camera || !renderer) return
  
  camera.aspect = containerRef.value.clientWidth / containerRef.value.clientHeight
  camera.updateProjectionMatrix()
  renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight)
}

// 监听 props 变化
watch(() => props.modelUrl, (newUrl) => {
  if (newUrl) loadModel(newUrl)
})

watch(() => props.showGrid, (show) => {
  gridHelper.visible = show
})

watch(() => props.autoRotate, (rotate) => {
  controls.autoRotate = rotate
})

// 生命周期
onMounted(() => {
  initScene()
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', handleResize)
  
  // 清理资源
  if (model) {
    model.traverse((child) => {
      if (child instanceof THREE.Mesh) {
        child.geometry.dispose()
        if (Array.isArray(child.material)) {
          child.material.forEach(m => m.dispose())
        } else {
          child.material.dispose()
        }
      }
    })
  }
  
  gridHelper.geometry.dispose()
  renderer.dispose()
  if (containerRef.value) {
    containerRef.value.removeChild(renderer.domElement)
  }
})

// 暴露方法给父组件
defineExpose({
  resetView: () => {
    camera.position.set(5, 3, 5)
    controls.target.set(0, 0, 0)
    controls.update()
  },
  takeScreenshot: () => {
    renderer.render(scene, camera)
    return renderer.domElement.toDataURL('image/png')
  }
})
</script>

<template>
  <div class="viewer-3d">
    <!-- 3D 容器 -->
    <div ref="containerRef" class="viewer-container" />
    
    <!-- 加载状态 -->
    <div v-if="loading" class="loading-overlay">
      <div class="loading-spinner" />
      <p class="loading-text">加载中... {{ Math.round(loadProgress * 100) }}%</p>
    </div>

    <!-- 错误状态 -->
    <div v-else-if="errorMessage" class="error-overlay">
      <p class="error-text">{{ errorMessage }}</p>
      <button class="retry-btn" @click="$emit('loaded')">重试</button>
    </div>
  </div>
</template>

<style scoped lang="scss">
.viewer-3d {
  width: 100%;
  height: 100%;
  position: relative;
}

.viewer-container {
  width: 100%;
  height: 100%;
}

.loading-overlay,
.error-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.9);
  z-index: 10;
}

.loading-spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #e5e5e5;
  border-top-color: #0066ff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.loading-text {
  margin-top: 16px;
  font-size: 14px;
  color: #666;
}

.error-text {
  margin: 0 0 16px 0;
  font-size: 14px;
  color: #ff4444;
}

.retry-btn {
  padding: 8px 24px;
  border: none;
  background: #0066ff;
  color: white;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.2s;
  
  &:hover {
    background: #0052cc;
  }
}
</style>
