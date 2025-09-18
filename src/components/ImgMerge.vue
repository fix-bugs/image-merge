<template>
  <div class="image-montage-app">
    <h1>图片拼接工具</h1>

    <!-- 图片上传区域 -->
    <div class="upload-section">
      <div class="upload-area" @dragover.prevent @drop.prevent="handleDrop" @click="triggerFileInput">
        <input
          type="file"
          ref="fileInput"
          @change="handleFileSelect"
          multiple
          accept="image/*"
          style="display: none"
        />
        <div v-if="uploadedImages.length === 0" class="upload-placeholder">
          <p>点击或拖拽上传图片</p>
          <p class="hint">支持 JPG、PNG、GIF 格式</p>
        </div>
        <div v-else class="upload-info">
          <p>已上传 {{ uploadedImages.length }} 张图片</p>
          <button @click.stop="clearAllImages">清空图片</button>
        </div>
      </div>
    </div>

    <!-- 缩略图展示区域 -->
    <div v-if="uploadedImages.length > 0" class="thumbnails-section">
      <h2>已上传图片</h2>
      <div class="thumbnails-container">
        <div
          v-for="(image, index) in uploadedImages"
          :key="index"
          class="thumbnail-item"
        >
          <img :src="image.url" :alt="`上传图片 ${index + 1}`" />
          <button @click="removeImage(index)" class="remove-btn">×</button>
        </div>
      </div>
    </div>

    <!-- 模板选择区域 -->
    <div v-if="uploadedImages.length > 0" class="template-section">
      <h2>选择拼接模板</h2>
      <div class="template-options">
        <div
          v-for="template in templates"
          :key="template.id"
          :class="['template-option', { active: selectedTemplate === template.id }]"
          @click="selectTemplate(template.id)"
        >
          <div class="template-preview" :style="getTemplatePreviewStyle(template)">
            <div
              v-for="i in Math.min(template.cells, uploadedImages.length)"
              :key="i"
              class="template-cell"
            ></div>
          </div>
          <p>{{ template.name }}</p>
        </div>
      </div>
    </div>

    <!-- 拼接结果预览 -->
    <div v-if="selectedTemplate && uploadedImages.length > 0" class="preview-section">
      <h2>拼接预览</h2>

      <!-- 自由拼接模式下的拖拽排序 -->
      <div v-if="selectedTemplate === 'free'" class="free-drag-section">
        <h3>调整图片顺序（拖拽排序）</h3>
        <div
          class="free-drag-container"
          @dragover.prevent
        >
          <div
            v-for="(image, index) in uploadedImages"
            :key="`drag-${index}`"
            class="draggable-item"
            draggable="true"
            @dragstart="dragStart(index, $event)"
            @dragover.prevent="dragOver(index, $event)"
            @dragenter="dragEnter(index, $event)"
            @dragend="dragEnd"
          >
            <img :src="image.url" :alt="`图片 ${index + 1}`" />
            <span class="image-index">{{ index + 1 }}</span>
          </div>
        </div>
      </div>

      <div class="preview-container">
        <canvas ref="previewCanvas" class="preview-canvas"></canvas>
      </div>
      <div class="actions">
        <button @click="downloadMontage" class="download-btn">下载拼接图</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch, nextTick } from 'vue'

// 数据定义
const fileInput = ref(null)
const uploadedImages = ref([])
const selectedTemplate = ref('')
const previewCanvas = ref(null)

// 拖拽相关数据
const dragData = reactive({
  draggedIndex: null,
  targetIndex: null,
  isDragging: false
})

// 模板配置
const templates = reactive([
  { id: 'grid3x3', name: '九宫格', rows: 3, cols: 3, cells: 9 },
  { id: 'grid2x3', name: '六宫格', rows: 2, cols: 3, cells: 6 },
  { id: 'grid1x3', name: '三联屏', rows: 1, cols: 3, cells: 3 },
  { id: 'free', name: '自由拼接', rows: 0, cols: 0, cells: 0 } // 特殊处理
])

// 触发文件选择
const triggerFileInput = () => {
  fileInput.value.click()
}

// 处理文件选择
const handleFileSelect = (event) => {
  const files = Array.from(event.target.files)
  processFiles(files)
}

// 处理拖拽上传
const handleDrop = (event) => {
  const files = Array.from(event.dataTransfer.files)
  processFiles(files)
}

// 处理文件
const processFiles = (files) => {
  files.filter(file => file.type.startsWith('image/')).forEach(file => {
    const reader = new FileReader()
    reader.onload = (e) => {
      uploadedImages.value.push({
        url: e.target.result,
        file: file,
        name: file.name
      })
    }
    reader.readAsDataURL(file)
  })
}

// 移除图片
const removeImage = (index) => {
  uploadedImages.value.splice(index, 1)
}

// 清空所有图片
const clearAllImages = () => {
  uploadedImages.value = []
  selectedTemplate.value = ''
}

// 选择模板
const selectTemplate = (templateId) => {
  selectedTemplate.value = templateId
  nextTick(() => {
    generateMontage()
  })
}

// 获取模板预览样式
const getTemplatePreviewStyle = (template) => {
  if (template.id === 'free') {
    return {
      gridTemplateColumns: 'repeat(3, 1fr)',
      gridTemplateRows: 'repeat(2, 1fr)'
    }
  }
  return {
    gridTemplateColumns: `repeat(${template.cols}, 1fr)`,
    gridTemplateRows: `repeat(${template.rows}, 1fr)`
  }
}

// 拖拽开始
const dragStart = (index, event) => {
  dragData.draggedIndex = index
  dragData.isDragging = true
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.setData('text/plain', index)

  // 添加视觉反馈
  event.target.classList.add('dragging')
}

// 拖拽经过
const dragOver = (index, event) => {
  event.preventDefault()
  dragData.targetIndex = index
}

// 拖拽进入
const dragEnter = (index, event) => {
  event.preventDefault()
}

// 拖拽结束
const dragEnd = (event) => {
  dragData.isDragging = false
  event.target.classList.remove('dragging')

  // 如果有有效的拖拽操作，则交换图片位置
  if (dragData.draggedIndex !== null && dragData.targetIndex !== null &&
      dragData.draggedIndex !== dragData.targetIndex) {

    const newImages = [...uploadedImages.value]
    const draggedItem = newImages[dragData.draggedIndex]

    // 从原位置移除
    newImages.splice(dragData.draggedIndex, 1)
    // 插入到新位置
    newImages.splice(dragData.targetIndex, 0, draggedItem)

    uploadedImages.value = newImages

    // 重新生成拼接图
    nextTick(() => {
      generateMontage()
    })
  }

  // 重置拖拽数据
  dragData.draggedIndex = null
  dragData.targetIndex = null
}

// 生成拼接图
const generateMontage = () => {
  if (!selectedTemplate.value || uploadedImages.value.length === 0) return

  const canvas = previewCanvas.value
  const ctx = canvas.getContext('2d')

  const template = templates.find(t => t.id === selectedTemplate.value)
  const images = uploadedImages.value

  // 设置画布尺寸
  const canvasWidth = 600
  const canvasHeight = 600
  canvas.width = canvasWidth
  canvas.height = canvasHeight

  // 清空画布
  ctx.fillStyle = '#f0f0f0'
  ctx.fillRect(0, 0, canvasWidth, canvasHeight)

  if (template.id === 'free') {
    // 自由拼接模式 - 简化为瀑布流布局
    const rows = 2
    const cols = Math.ceil(images.length / 2)
    const cellWidth = canvasWidth / cols
    const cellHeight = canvasHeight / rows

    images.forEach((image, index) => {
      const row = Math.floor(index / cols)
      const col = index % cols

      const img = new Image()
      img.onload = () => {
        ctx.drawImage(
          img,
          col * cellWidth,
          row * cellHeight,
          cellWidth,
          cellHeight
        )
      }
      img.src = image.url
    })
  } else {
    // 网格布局
    const rows = template.rows
    const cols = template.cols
    const totalCells = rows * cols
    const cellWidth = canvasWidth / cols
    const cellHeight = canvasHeight / rows

    // 计算实际使用的图片数量
    const imageCount = Math.min(images.length, totalCells)

    for (let i = 0; i < imageCount; i++) {
      const row = Math.floor(i / cols)
      const col = i % cols

      const img = new Image()
      img.onload = () => {
        ctx.drawImage(
          img,
          col * cellWidth,
          row * cellHeight,
          cellWidth,
          cellHeight
        )
      }
      img.src = images[i].url
    }
  }
}

// 下载拼接图
const downloadMontage = () => {
  const canvas = previewCanvas.value
  const link = document.createElement('a')
  link.download = 'image-montage.png'
  link.href = canvas.toDataURL('image/png')
  link.click()
}

// 监听图片和模板变化，重新生成预览
watch([uploadedImages, selectedTemplate], () => {
  if (selectedTemplate.value && uploadedImages.value.length > 0) {
    nextTick(() => {
      generateMontage()
    })
  }
}, { deep: true })
</script>

<style scoped>
.image-montage-app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

h2 {
  color: #555;
  margin-bottom: 15px;
}

h3 {
  color: #666;
  margin-bottom: 15px;
  font-size: 16px;
}

.upload-section {
  margin-bottom: 30px;
}

.upload-area {
  border: 2px dashed #ccc;
  border-radius: 10px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  transition: border-color 0.3s;
}

.upload-area:hover {
  border-color: #007bff;
}

.upload-placeholder p {
  font-size: 18px;
  color: #666;
  margin: 10px 0;
}

.upload-placeholder .hint {
  font-size: 14px;
  color: #999;
}

.upload-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

.upload-info button {
  background-color: #dc3545;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}

.thumbnails-section {
  margin-bottom: 30px;
}

.thumbnails-container {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.thumbnail-item {
  position: relative;
  width: 120px;
  height: 120px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.thumbnail-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.remove-btn {
  position: absolute;
  top: 5px;
  right: 5px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background-color: rgba(255, 255, 255, 0.8);
  border: 1px solid #ddd;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.template-section {
  margin-bottom: 30px;
}

.template-options {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.template-option {
  flex: 1;
  min-width: 150px;
  border: 2px solid #eee;
  border-radius: 8px;
  padding: 15px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
}

.template-option:hover {
  border-color: #007bff;
}

.template-option.active {
  border-color: #007bff;
  background-color: #f8f9fa;
}

.template-preview {
  display: grid;
  gap: 2px;
  width: 100%;
  height: 120px;
  margin-bottom: 10px;
  background-color: #eee;
  border-radius: 4px;
  overflow: hidden;
}

.template-cell {
  background-color: #ddd;
  border: 1px solid #ccc;
}

.preview-section {
  margin-bottom: 30px;
}

.free-drag-section {
  margin-bottom: 20px;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 8px;
}

.free-drag-container {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  min-height: 100px;
  padding: 10px;
  border: 1px dashed #ccc;
  border-radius: 4px;
}

.draggable-item {
  position: relative;
  width: 100px;
  height: 100px;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  cursor: move;
  transition: transform 0.2s, box-shadow 0.2s;
}

.draggable-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.draggable-item.dragging {
  opacity: 0.5;
  transform: scale(0.95);
}

.draggable-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-index {
  position: absolute;
  top: 4px;
  left: 4px;
  background-color: rgba(0, 0, 0, 0.6);
  color: white;
  font-size: 12px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.preview-container {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.preview-canvas {
  max-width: 100%;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.actions {
  text-align: center;
}

.download-btn {
  background-color: #28a745;
  color: white;
  border: none;
  padding: 12px 24px;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.download-btn:hover {
  background-color: #218838;
}

@media (max-width: 768px) {
  .template-options {
    flex-direction: column;
  }

  .template-option {
    min-width: auto;
  }

  .thumbnails-container {
    justify-content: center;
  }

  .free-drag-container {
    justify-content: center;
  }
}
</style>
