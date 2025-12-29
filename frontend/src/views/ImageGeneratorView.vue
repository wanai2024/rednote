<template>
  <div class="container">
    <div class="page-header">
      <h1 class="page-title">图像生成</h1>
      <p class="page-subtitle">
        一键快速生成原创的封面图像素材
        
      </p>
    </div>

    <div class="generator-layout">
      <!-- 左侧表单区域 -->
      <div class="form-section">
        <div class="card">
          <h2 class="section-title">生成参数</h2>

          <!-- 图像尺寸选择 -->
          <div class="form-group">
            <label class="form-label">图像尺寸</label>
            <div class="size-options">
              <button
                v-for="size in sizeOptions"
                :key="size.value"
                :class="['size-btn', { active: formData.size === size.value }]"
                @click="handleSizeChange(size.value)"
              >
                <div class="size-label">{{ size.label }}</div>
                <div class="size-platform">{{ size.platform }}</div>
              </button>
            </div>
          </div>

          <!-- 画面描述 -->
          <div class="form-group">
            <label class="form-label">画面描述 <span class="required">*</span></label>
            <div class="preset-prompts">
              <button
                v-for="(prompt, index) in presetPrompts"
                :key="index"
                class="preset-btn"
                @click="handleApplyPreset(prompt)"
              >
                {{ prompt.label }}
              </button>
            </div>
            <textarea
              v-model="formData.description"
              class="form-textarea"
              placeholder="描述你想要生成的画面内容..."
              rows="4"
              maxlength="500"
            ></textarea>
            <div class="char-count">{{ formData.description.length }}/500</div>
          </div>

          <!-- 参考图上传 -->
          <div class="form-group">
            <label class="form-label">参考图（可选）</label>
            <div
              :class="['upload-area', { 'has-image': referenceImagePreview }]"
              @click="handleUploadClick"
              @dragover.prevent="handleDragOver"
              @dragleave.prevent="handleDragLeave"
              @drop.prevent="handleDrop"
            >
              <input
                ref="fileInput"
                type="file"
                accept="image/*"
                style="display: none"
                @change="handleFileChange"
              />
              <div v-if="!referenceImagePreview" class="upload-placeholder">
                <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                  <circle cx="8.5" cy="8.5" r="1.5"></circle>
                  <polyline points="21 15 16 10 5 21"></polyline>
                </svg>
                <p>点击或拖拽上传参考图</p>
                <span class="upload-hint">支持 JPG、PNG 格式</span>
              </div>
              <div v-else class="upload-preview">
                <img :src="referenceImagePreview" alt="参考图" />
                <button class="remove-btn" @click.stop="handleRemoveImage">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <line x1="18" y1="6" x2="6" y2="18"></line>
                    <line x1="6" y1="6" x2="18" y2="18"></line>
                  </svg>
                </button>
              </div>
            </div>
          </div>

          <!-- 生成数量 -->
          <div class="form-group">
            <label class="form-label">生成数量</label>
            <div class="quantity-selector">
              <button
                v-for="n in [1, 2, 3]"
                :key="n"
                :class="['quantity-btn', { active: formData.quantity === n }]"
                @click="handleQuantityChange(n)"
              >
                {{ n }}
              </button>
            </div>
          </div>

          <!-- 生成按钮 -->
          <button
            :class="['generate-btn', { loading: isGenerating }]"
            :disabled="!canGenerate || isGenerating"
            @click="handleGenerate"
          >
            <svg v-if="!isGenerating" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"/>
            </svg>
            <span v-if="!isGenerating">生成图像</span>
            <span v-else>生成中...</span>
          </button>
        </div>
      </div>

      <!-- 右侧结果区域 -->
      <div class="result-section">
        <div class="card">
          <div class="result-header">
            <h2 class="section-title">生成结果</h2>
            <span v-if="generatedImages.length > 0" class="result-count">{{ generatedImages.length }} 张图片</span>
          </div>

          <!-- 空状态 -->
          <div v-if="generatedImages.length === 0 && !isGenerating" class="empty-state">
            <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="#ddd" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
              <circle cx="8.5" cy="8.5" r="1.5"></circle>
              <polyline points="21 15 16 10 5 21"></polyline>
            </svg>
            <p>生成的图片将显示在这里</p>
          </div>

          <!-- 加载状态 -->
          <div v-if="isGenerating" class="loading-state">
            <div class="spinner"></div>
            <p>正在生成图片，请稍候...</p>
          </div>

          <!-- 图片网格 -->
          <div v-if="generatedImages.length > 0" class="image-grid">
            <div v-for="(image, index) in generatedImages" :key="index" class="image-item">
              <img :src="image" alt="生成的图片" />
              <div class="image-actions">
                <button class="action-btn" @click="handleDownload(image, index)" title="下载">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                    <polyline points="7 10 12 15 17 10"></polyline>
                    <line x1="12" y1="15" x2="12" y2="3"></line>
                  </svg>
                </button>
                <button class="action-btn" @click="handlePreview(image)" title="预览">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M15 3h6v6"></path>
                    <path d="M10 14L21 3"></path>
                    <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                  </svg>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 错误提示 -->
    <div v-if="error" class="error-toast">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="12" cy="12" r="10"></circle>
        <line x1="12" y1="8" x2="12" y2="12"></line>
        <line x1="12" y1="16" x2="12.01" y2="16"></line>
      </svg>
      {{ error }}
    </div>

    <!-- 图片预览弹窗 -->
    <div v-if="previewImage" class="preview-modal" @click="handleClosePreview">
      <img :src="previewImage" alt="预览" @click.stop />
      <button class="close-preview-btn" @click="handleClosePreview">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { generateSingleImage } from '../api'

interface FormData {
  size: string
  description: string
  quantity: number
}

const sizeOptions = [
  { label: '3:4', value: '3:4', platform: '小红书' },
  { label: '9:16', value: '9:16', platform: '抖音' }
]

const presetPrompts = [
  {
    label: '暗色调·索尼相机',
    text: '暗色调风格，背景虚化少量光斑，手持索尼相机局部特写，相机型号 索尼a7M4，24-70镜头'
  },
  {
    label: '暗色调·森林背景',
    text: '暗色调风格，森林背景虚化效果，手拿着索尼相机局部特写，相机型号佳能'
  },
  {
    label: '韩国女性·索尼相机',
    text: '一位25岁漂亮韩国女性，手中拿着一台索尼相机在拍照'
  }
]

const formData = ref<FormData>({
  size: '3:4',
  description: '',
  quantity: 1
})

const referenceImageBase64 = ref('')
const referenceImagePreview = ref('')
const isGenerating = ref(false)
const generatedImages = ref<string[]>([])
const error = ref('')
const previewImage = ref('')
const fileInput = ref<HTMLInputElement | null>(null)

const canGenerate = computed(() => {
  return formData.value.description.trim().length > 0
})

function handleSizeChange(size: string) {
  formData.value.size = size
}

function handleApplyPreset(prompt: { label: string; text: string }) {
  formData.value.description = prompt.text
}

function handleQuantityChange(quantity: number) {
  formData.value.quantity = quantity
}

function handleUploadClick() {
  fileInput.value?.click()
}

function handleFileChange(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    processFile(file)
  }
}

function handleDragOver(event: DragEvent) {
  event.preventDefault()
  const target = event.currentTarget as HTMLElement
  target.classList.add('drag-over')
}

function handleDragLeave(event: DragEvent) {
  const target = event.currentTarget as HTMLElement
  target.classList.remove('drag-over')
}

function handleDrop(event: DragEvent) {
  event.preventDefault()
  const target = event.currentTarget as HTMLElement
  target.classList.remove('drag-over')
  
  const file = event.dataTransfer?.files[0]
  if (file && file.type.startsWith('image/')) {
    processFile(file)
  }
}

function processFile(file: File) {
  const reader = new FileReader()
  reader.onload = (e) => {
    const result = e.target?.result as string
    referenceImageBase64.value = result
    referenceImagePreview.value = result
  }
  reader.readAsDataURL(file)
}

function handleRemoveImage() {
  referenceImageBase64.value = ''
  referenceImagePreview.value = ''
  if (fileInput.value) {
    fileInput.value.value = ''
  }
}

async function handleGenerate() {
  if (!canGenerate.value || isGenerating.value) return

  isGenerating.value = true
  error.value = ''
  generatedImages.value = []

  try {
    const result = await generateSingleImage({
      size: formData.value.size,
      description: formData.value.description.trim(),
      referenceImage: referenceImageBase64.value || undefined,
      quantity: formData.value.quantity
    })

    if (result.success && result.images) {
      generatedImages.value = result.images
    } else {
      error.value = result.error || '生成图片失败'
    }
  } catch (err: any) {
    error.value = err.message || '网络错误，请重试'
  } finally {
    isGenerating.value = false
  }
}

function handleDownload(imageUrl: string, index: number) {
  const link = document.createElement('a')
  link.href = imageUrl
  link.download = `generated-image-${index + 1}.png`
  link.click()
}

function handlePreview(imageUrl: string) {
  previewImage.value = imageUrl
}

function handleClosePreview() {
  previewImage.value = ''
}
</script>

<style scoped>
.premium-link {
  color: var(--primary);
  text-decoration: none;
  font-weight: 600;
  margin-left: 4px;
  transition: all 0.2s ease;
}

.premium-link:hover {
  color: var(--primary-hover);
  text-decoration: underline;
}

.generator-layout {
  display: grid;
  grid-template-columns: 380px 1fr;
  gap: 24px;
  align-items: start;
}

.form-section {
  position: sticky;
  top: 24px;
}

.section-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 20px;
  color: #1a1a1a;
}

.form-group {
  margin-bottom: 24px;
}

.form-label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

.required {
  color: #ff4d4f;
}

/* 尺寸选择 */
.size-options {
  display: flex;
  gap: 12px;
}

.size-btn {
  flex: 1;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  font-size: 14px;
  font-weight: 500;
  color: #666;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.size-label {
  font-size: 18px;
  font-weight: 600;
}

.size-platform {
  font-size: 12px;
  color: #999;
}

.size-btn:hover {
  border-color: var(--primary);
  color: var(--primary);
}

.size-btn:hover .size-platform {
  color: var(--primary);
}

.size-btn.active {
  border-color: var(--primary);
  background: rgba(255, 36, 66, 0.05);
  color: var(--primary);
}

.size-btn.active .size-platform {
  color: var(--primary);
}

/* 预设提示词 */
.preset-prompts {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
}

.preset-btn {
  padding: 6px 12px;
  background: #f5f5f5;
  border: 1px solid #e0e0e0;
  border-radius: 100px;
  font-size: 12px;
  color: #666;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.preset-btn:hover {
  background: #e8e8e8;
  border-color: #ccc;
  color: #333;
}

.preset-btn:active {
  background: #d8d8d8;
  transform: scale(0.98);
}

/* 文本域 */
.form-textarea {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 14px;
  line-height: 1.5;
  resize: vertical;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-textarea:focus {
  outline: none;
  border-color: var(--primary);
}

.form-textarea::placeholder {
  color: #999;
}

.char-count {
  text-align: right;
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}

/* 上传区域 */
.upload-area {
  border: 2px dashed #e0e0e0;
  border-radius: 8px;
  padding: 32px;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
  background: #fafafa;
}

.upload-area:hover,
.upload-area.drag-over {
  border-color: var(--primary);
  background: rgba(255, 36, 66, 0.02);
}

.upload-area.has-image {
  padding: 12px;
}

.upload-placeholder {
  color: #999;
}

.upload-placeholder svg {
  color: #ccc;
  margin-bottom: 12px;
}

.upload-placeholder p {
  font-size: 14px;
  margin-bottom: 4px;
}

.upload-hint {
  font-size: 12px;
  color: #bbb;
}

.upload-preview {
  position: relative;
  display: inline-block;
}

.upload-preview img {
  max-width: 100%;
  max-height: 200px;
  border-radius: 6px;
  object-fit: contain;
}

.remove-btn {
  position: absolute;
  top: -8px;
  right: -8px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #ff4d4f;
  color: white;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(255, 77, 79, 0.3);
}

.remove-btn:hover {
  background: #ff7875;
}

/* 数量选择 */
.quantity-selector {
  display: flex;
  gap: 12px;
}

.quantity-btn {
  flex: 1;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: white;
  font-size: 16px;
  font-weight: 600;
  color: #666;
  cursor: pointer;
  transition: all 0.2s;
}

.quantity-btn:hover {
  border-color: var(--primary);
  color: var(--primary);
}

.quantity-btn.active {
  border-color: var(--primary);
  background: rgba(255, 36, 66, 0.05);
  color: var(--primary);
}

/* 生成按钮 */
.generate-btn {
  width: 100%;
  padding: 14px 24px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: all 0.2s;
}

.generate-btn:hover:not(:disabled) {
  background: #e6335a;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(255, 36, 66, 0.3);
}

.generate-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.generate-btn.loading {
  opacity: 0.8;
  cursor: wait;
}

/* 结果区域 */
.result-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.result-count {
  font-size: 14px;
  color: #666;
  background: #f0f0f0;
  padding: 4px 12px;
  border-radius: 100px;
}

.empty-state {
  text-align: center;
  padding: 80px 20px;
  color: #999;
}

.empty-state svg {
  margin-bottom: 16px;
}

.empty-state p {
  font-size: 14px;
}

.loading-state {
  text-align: center;
  padding: 80px 20px;
  color: #666;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #f0f0f0;
  border-top-color: var(--primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  margin: 0 auto 16px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* 图片网格 */
.image-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

.image-item {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  background: #f5f5f5;
  aspect-ratio: 3/4;
}

.image-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.image-item:hover img {
  transform: scale(1.05);
}

.image-actions {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 12px;
  background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
  display: flex;
  gap: 8px;
  opacity: 0;
  transition: opacity 0.2s;
}

.image-item:hover .image-actions {
  opacity: 1;
}

.action-btn {
  flex: 1;
  padding: 8px;
  background: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #333;
  transition: all 0.2s;
}

.action-btn:hover {
  background: var(--primary);
  color: white;
}

/* 错误提示 */
.error-toast {
  position: fixed;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
  background: #ff4d4f;
  color: white;
  padding: 12px 24px;
  border-radius: 50px;
  box-shadow: 0 8px 24px rgba(255, 77, 79, 0.3);
  display: flex;
  align-items: center;
  gap: 8px;
  z-index: 1000;
  animation: slideUp 0.3s ease-out;
}

/* 预览弹窗 */
.preview-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 40px;
}

.preview-modal img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  border-radius: 8px;
}

.close-preview-btn {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.close-preview-btn:hover {
  background: rgba(255, 255, 255, 0.2);
}

@keyframes slideUp {
  from { opacity: 0; transform: translate(-50%, 20px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}

/* 响应式 */
@media (max-width: 900px) {
  .generator-layout {
    grid-template-columns: 1fr;
  }

  .form-section {
    position: static;
  }
}
</style>
