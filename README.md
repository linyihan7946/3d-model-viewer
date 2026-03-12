# 3D 模型展示网站

基于 Three.js + Vue 3 的 3D 模型展示网站。

## 功能特性

- ✅ 加载 glTF/GLB 格式 3D 模型
- ✅ 支持旋转、缩放、平移交互
- ✅ 自动旋转展示
- ✅ 网格辅助线
- ✅ 加载进度显示
- ✅ 响应式布局（PC + 移动端）
- ✅ 预设模型快速切换

## 技术栈

- **前端框架**: Vue 3.4 + TypeScript
- **3D 引擎**: Three.js r162
- **构建工具**: Vite 5
- **工具库**: @vueuse/core

## 快速开始

### 1. 安装依赖

```bash
cd 3d-model-viewer
npm install
```

### 2. 启动开发服务器

```bash
npm run dev
```

浏览器会自动打开 http://localhost:3000

### 3. 构建生产版本

```bash
npm run build
```

构建产物在 `dist/` 目录

### 4. 预览生产版本

```bash
npm run preview
```

## 使用说明

### 选择预设模型

点击控制面板上的模型按钮快速切换：
- 🦆 鸭子
- 🚚 飞机
- 🤖 机器人

### 加载自定义模型

在输入框中输入 glTF/GLB 模型 URL，例如：
```
https://example.com/models/my-model.gltf
```

### 操作说明

| 操作 | 功能 |
|------|------|
| 左键拖拽 | 旋转模型 |
| 右键拖拽 | 平移视图 |
| 滚轮滚动 | 缩放 |

### 显示选项

- **网格**: 显示/隐藏地面网格辅助线
- **自动旋转**: 开启/关闭模型自动旋转

## 项目结构

```
3d-model-viewer/
├── index.html              # 主页面
├── package.json            # 项目配置
├── vite.config.ts          # Vite 配置
├── tsconfig.json           # TypeScript 配置
├── src/
│   ├── main.ts            # 入口文件
│   ├── App.vue            # 根组件
│   └── components/
│       ├── Viewer3D.vue   # 3D 查看器组件
│       └── Controls.vue   # 控制面板组件
└── README.md              # 说明文档
```

## 自定义配置

### 修改默认模型

编辑 `src/App.vue`:
```vue
const modelUrl = ref('你的模型 URL')
```

### 修改背景颜色

编辑 `src/components/Viewer3D.vue`:
```typescript
scene.background = new THREE.Color(0x你的颜色)
```

### 修改相机位置

编辑 `src/components/Viewer3D.vue`:
```typescript
camera.position.set(x, y, z)
```

## 部署

### Vercel

```bash
npm install -g vercel
vercel deploy
```

### Netlify

```bash
npm run build
netlify deploy --dir dist
```

### 静态服务器

```bash
npm install -g serve
serve dist
```

## 常见问题

### Q: 模型加载失败？
A: 检查：
1. 模型 URL 是否正确
2. 是否有 CORS 跨域限制
3. 模型格式是否为 glTF/GLB

### Q: 性能优化？
A: 建议：
1. 使用 Draco 压缩模型
2. 限制模型面数（移动端≤5 万面）
3. 使用纹理压缩（KTX2/WebP）

### Q: 如何添加热点标注？
A: 参考 `Viewer3D.vue` 中的模型加载逻辑，在模型加载完成后添加 Sprite 或 HTML 标注。

## License

MIT
