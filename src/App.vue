<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { VueDatePicker } from '@vuepic/vue-datepicker'
import '@vuepic/vue-datepicker/dist/main.css'

interface Task {
  id: string
  title: string
  description: string
  notify_time: string
  created_at: string
  notified: boolean
}

const ws = ref<WebSocket | null>(null)
const connected = ref(false)
const tasks = ref<Task[]>([])
const newTask = ref({
  title: '',
  description: '',
  notifyDateTime: null as Date | null
})
const selectedTask = ref<Task | null>(null)
const showPreviewModal = ref(false)
const isEditing = ref(false)
const editFromPreview = ref(false)
const editForm = ref({
  title: '',
  description: '',
  notifyDateTime: null as Date | null
})
const statusMessage = ref('')

const setDefaultDateTime = () => {
  const now = new Date()
  now.setHours(now.getHours() + 1)
  now.setMinutes(0)
  now.setSeconds(0)
  now.setMilliseconds(0)
  newTask.value.notifyDateTime = now
}

const connectWebSocket = () => {
  ws.value = new WebSocket('ws://rustsocket.ganto.cn')

  ws.value.onopen = () => {
    console.log('WebSocket connected')
    connected.value = true
    statusMessage.value = '已连接到服务器'
    
    const registerMsg = {
      Register: {
        client_type: 'Admin'
      }
    }
    ws.value?.send(JSON.stringify(registerMsg))
  }

  ws.value.onmessage = (event) => {
    const message = JSON.parse(event.data)
    console.log('Received:', message)

    if (message.TaskList) {
      tasks.value = message.TaskList.tasks
    } else if (message.Acknowledge) {
      statusMessage.value = isEditing.value ? '任务更新成功' : '任务发布成功'
      if (isEditing.value) {
        closePreviewModal()
      }
      getTasks()
    } else if (message.Error) {
      statusMessage.value = `错误: ${message.Error.message}`
    }
  }

  ws.value.onclose = () => {
    console.log('WebSocket disconnected')
    connected.value = false
    statusMessage.value = '连接已断开'
  }

  ws.value.onerror = (error) => {
    console.error('WebSocket error:', error)
    statusMessage.value = '连接错误'
  }
}

const publishTask = () => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    statusMessage.value = '未连接到服务器'
    return
  }

  if (!newTask.value.title || !newTask.value.notifyDateTime) {
    statusMessage.value = '请填写完整的任务信息'
    return
  }

  const notifyTime = newTask.value.notifyDateTime.toISOString()
  
  const publishMsg = {
    PublishTask: {
      title: newTask.value.title,
      description: newTask.value.description,
      notify_time: notifyTime
    }
  }

  ws.value.send(JSON.stringify(publishMsg))
  
  newTask.value = {
    title: '',
    description: '',
    notifyDateTime: null
  }
  setDefaultDateTime()
}

const openPreviewModal = (task: Task) => {
  selectedTask.value = task
  isEditing.value = false
  editFromPreview.value = false
  editForm.value = {
    title: task.title,
    description: task.description,
    notifyDateTime: new Date(task.notify_time)
  }
  showPreviewModal.value = true
}

const openEditModal = (task: Task) => {
  selectedTask.value = task
  isEditing.value = true
  editFromPreview.value = false
  editForm.value = {
    title: task.title,
    description: task.description,
    notifyDateTime: new Date(task.notify_time)
  }
  showPreviewModal.value = true
}

const closePreviewModal = () => {
  selectedTask.value = null
  showPreviewModal.value = false
  isEditing.value = false
  editFromPreview.value = false
  editForm.value = {
    title: '',
    description: '',
    notifyDateTime: null
  }
}

const startEditing = () => {
  editFromPreview.value = true
  isEditing.value = true
}

const cancelEditing = () => {
  if (selectedTask.value) {
    editForm.value = {
      title: selectedTask.value.title,
      description: selectedTask.value.description,
      notifyDateTime: new Date(selectedTask.value.notify_time)
    }
  }
  if (editFromPreview.value) {
    isEditing.value = false
  } else {
    closePreviewModal()
  }
}

const updateTask = () => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    statusMessage.value = '未连接到服务器'
    return
  }

  if (!selectedTask.value || !editForm.value.title || !editForm.value.notifyDateTime) {
    statusMessage.value = '请填写完整的任务信息'
    return
  }

  const updateMsg = {
    UpdateTask: {
      task_id: selectedTask.value.id,
      title: editForm.value.title,
      description: editForm.value.description,
      notify_time: editForm.value.notifyDateTime.toISOString()
    }
  }

  ws.value.send(JSON.stringify(updateMsg))
}

const remindTask = () => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    statusMessage.value = '未连接到服务器'
    return
  }

  if (!selectedTask.value) {
    statusMessage.value = '未选择任务'
    return
  }

  const remindMsg = {
    RemindTask: {
      task_id: selectedTask.value.id
    }
  }

  ws.value.send(JSON.stringify(remindMsg))
  statusMessage.value = '提醒已发送'
}

const getTasks = () => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    statusMessage.value = '未连接到服务器'
    return
  }

  const getTasksMsg = { GetTasks: null }
  ws.value.send(JSON.stringify(getTasksMsg))
}

const formatDate = (dateStr: string) => {
  return new Date(dateStr).toLocaleString('zh-CN')
}

onMounted(() => {
  setDefaultDateTime()
  connectWebSocket()
})

onUnmounted(() => {
  if (ws.value) {
    ws.value.close()
  }
})
</script>

<template>
  <div class="admin-panel">
    <header>
      <h1>📋 任务管理端</h1>
      <div class="status" :class="{ connected: connected }">
        {{ connected ? '🟢 已连接' : '🔴 未连接' }}
      </div>
    </header>

    <main>
      <section class="publish-section">
        <h2>发布新任务</h2>
        <div class="form">
          <div class="form-group">
            <label>任务标题:</label>
            <input 
              v-model="newTask.title" 
              type="text" 
              placeholder="输入任务标题"
            />
          </div>
          
          <div class="form-group">
            <label>任务描述:</label>
            <textarea 
              v-model="newTask.description" 
              placeholder="输入任务描述"
              rows="3"
            ></textarea>
          </div>
          
          <div class="form-group">
            <label>通知时间:</label>
            <VueDatePicker
              v-model="newTask.notifyDateTime"
              :min-date="new Date()"
              :enable-time-picker="true"
              :is-24="true"
              :dark="true"
              placeholder="选择通知日期和时间"
              format="yyyy-MM-dd HH:mm"
              auto-apply
              :clearable="false"
              :close-on-auto-apply="true"
            />
          </div>
          
          <button @click="publishTask" :disabled="!connected" class="btn-primary">
            发布任务
          </button>
        </div>
        
        <div v-if="statusMessage" class="status-message">
          {{ statusMessage }}
        </div>
      </section>

      <section class="tasks-section">
        <h2>任务列表</h2>
        <button @click="getTasks" :disabled="!connected" class="btn-secondary">
          刷新列表
        </button>
        
        <div class="tasks-list">
          <div v-if="tasks.length === 0" class="no-tasks">
            暂无任务
          </div>
          <div 
            v-for="task in tasks" 
            :key="task.id" 
            class="task-card"
            :class="{ notified: task.notified }"
            @click="openPreviewModal(task)"
          >
            <div class="task-header">
              <h3>{{ task.title }}</h3>
              <div class="task-actions">
                <button @click.stop="openEditModal(task)" class="btn-edit" title="编辑任务">
                  ✏️
                </button>
                <span class="task-id">#{{ task.id.slice(0, 8) }}</span>
              </div>
            </div>
            <p class="task-description">{{ task.description }}</p>
            <div class="task-footer">
              <span class="notify-time">
                📅 {{ formatDate(task.notify_time) }}
              </span>
              <span class="status-badge" :class="{ notified: task.notified }">
                {{ task.notified ? '✓ 已通知' : '⏳ 待通知' }}
              </span>
            </div>
            <div class="click-hint">点击查看详情 →</div>
          </div>
        </div>
      </section>
    </main>

    <!-- 预览/编辑任务弹窗 -->
    <div v-if="showPreviewModal && selectedTask" class="modal-overlay" @click="closePreviewModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h2>{{ isEditing ? '编辑任务' : '任务详情' }}</h2>
          <button @click="closePreviewModal" class="btn-close">✕</button>
        </div>
        
        <!-- 预览模式 -->
        <div v-if="!isEditing" class="modal-body">
          <div class="preview-content">
            <div class="preview-item">
              <label>任务ID</label>
              <p class="preview-value">#{{ selectedTask.id.slice(0, 8) }}</p>
            </div>
            <div class="preview-item">
              <label>任务标题</label>
              <p class="preview-value">{{ selectedTask.title }}</p>
            </div>
            <div class="preview-item">
              <label>任务描述</label>
              <p class="preview-value description">{{ selectedTask.description || '暂无描述' }}</p>
            </div>
            <div class="preview-item">
              <label>通知时间</label>
              <p class="preview-value">{{ formatDate(selectedTask.notify_time) }}</p>
            </div>
            <div class="preview-item">
              <label>创建时间</label>
              <p class="preview-value">{{ formatDate(selectedTask.created_at) }}</p>
            </div>
            <div class="preview-item">
              <label>任务状态</label>
              <p class="preview-value">
                <span class="status-badge" :class="{ notified: selectedTask.notified }">
                  {{ selectedTask.notified ? '✓ 已通知' : '⏳ 待通知' }}
                </span>
              </p>
            </div>
          </div>
        </div>

        <!-- 编辑模式 -->
        <div v-else class="modal-body">
          <div class="form">
            <div class="form-group">
              <label>任务标题:</label>
              <input 
                v-model="editForm.title" 
                type="text" 
                placeholder="输入任务标题"
              />
            </div>
            
            <div class="form-group">
              <label>任务描述:</label>
              <textarea 
                v-model="editForm.description" 
                placeholder="输入任务描述"
                rows="3"
              ></textarea>
            </div>
            
            <div class="form-group">
              <label>通知时间:</label>
              <VueDatePicker
                v-model="editForm.notifyDateTime"
                :min-date="new Date()"
                :enable-time-picker="true"
                :is-24="true"
                :dark="true"
                placeholder="选择通知日期和时间"
                format="yyyy-MM-dd HH:mm"
                auto-apply
                :clearable="false"
                :close-on-auto-apply="true"
              />
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <template v-if="!isEditing">
            <button @click="closePreviewModal" class="btn-secondary">关闭</button>
            <button @click="remindTask" :disabled="!connected" class="btn-remind" title="立即提醒用户端">
              🔔 提醒
            </button>
            <button @click="startEditing" class="btn-primary">✏️ 编辑</button>
          </template>
          <template v-else>
            <button @click="cancelEditing" class="btn-secondary">取消</button>
            <button @click="updateTask" :disabled="!connected" class="btn-primary">保存修改</button>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.admin-panel {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #0d1117;
  min-height: 100vh;
  color: #c9d1d9;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid #30363d;
}

h1 {
  margin: 0;
  color: #f0f6fc;
}

.status {
  padding: 8px 16px;
  border-radius: 20px;
  background: #da3633;
  color: #fff;
  font-weight: 500;
}

.status.connected {
  background: #238636;
  color: #fff;
}

main {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

@media (max-width: 768px) {
  main {
    grid-template-columns: 1fr;
  }
}

section {
  background: #161b22;
  padding: 24px;
  border-radius: 12px;
  border: 1px solid #30363d;
}

h2 {
  margin-top: 0;
  color: #f0f6fc;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

label {
  font-weight: 500;
  color: #8b949e;
}

input, textarea {
  padding: 12px;
  border: 1px solid #30363d;
  border-radius: 8px;
  font-size: 14px;
  transition: border-color 0.2s;
  background: #0d1117;
  color: #c9d1d9;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #58a6ff;
}

input::placeholder, textarea::placeholder {
  color: #6e7681;
}

button {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #238636;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #2ea043;
}

.btn-secondary {
  background: #1f6feb;
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  background: #388bfd;
}

.btn-remind {
  background: #f0883e;
  color: #0d1117;
  font-weight: 600;
}

.btn-remind:hover:not(:disabled) {
  background: #d4731a;
}

.status-message {
  margin-top: 16px;
  padding: 12px;
  background: #1c2128;
  border-radius: 8px;
  color: #58a6ff;
  border: 1px solid #30363d;
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-height: 500px;
  overflow-y: auto;
}

.no-tasks {
  text-align: center;
  padding: 40px;
  color: #8b949e;
}

.task-card {
  background: #0d1117;
  padding: 16px;
  border-radius: 8px;
  border-left: 4px solid #238636;
  box-shadow: 0 2px 4px rgba(0,0,0,0.3);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.4);
}

.task-card.notified {
  border-left-color: #6e7681;
  opacity: 0.7;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.task-header h3 {
  margin: 0;
  color: #f0f6fc;
}

.task-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-edit {
  background: transparent;
  padding: 4px 8px;
  font-size: 14px;
  border: none;
  cursor: pointer;
}

.btn-edit:hover {
  background: #21262d;
  border-radius: 4px;
}

.task-id {
  font-size: 12px;
  color: #6e7681;
}

.task-description {
  color: #8b949e;
  margin: 8px 0;
  line-height: 1.5;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 12px;
  font-size: 14px;
}

.notify-time {
  color: #8b949e;
}

.status-badge {
  padding: 4px 12px;
  border-radius: 12px;
  background: #341a00;
  color: #ffab70;
  font-size: 12px;
}

.status-badge.notified {
  background: #0d2815;
  color: #3fb950;
}

.click-hint {
  text-align: right;
  color: #58a6ff;
  font-size: 12px;
  margin-top: 8px;
  opacity: 0.7;
}

.task-card:hover .click-hint {
  opacity: 1;
}

/* 弹窗样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: #161b22;
  border: 1px solid #30363d;
  border-radius: 12px;
  width: 90%;
  max-width: 500px;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #30363d;
}

.modal-header h2 {
  margin: 0;
  color: #f0f6fc;
}

.btn-close {
  background: transparent;
  color: #8b949e;
  padding: 4px 8px;
  font-size: 18px;
}

.btn-close:hover {
  color: #f0f6fc;
}

.modal-body {
  padding: 20px;
}

.preview-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.preview-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.preview-item label {
  font-size: 12px;
  color: #6e7681;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.preview-value {
  color: #c9d1d9;
  font-size: 14px;
  margin: 0;
}

.preview-value.description {
  white-space: pre-wrap;
  word-break: break-word;
  line-height: 1.6;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 20px;
  border-top: 1px solid #30363d;
}
</style>

<style>
.dp__theme_dark {
  --dp-background-color: #0d1117;
  --dp-text-color: #c9d1d9;
  --dp-hover-color: #161b22;
  --dp-hover-text-color: #f0f6fc;
  --dp-primary-color: #58a6ff;
  --dp-primary-text-color: #f0f6fc;
  --dp-border-color: #30363d;
  --dp-border-color-hover: #58a6ff;
  --dp-disabled-color: #21262d;
  --dp-scroll-bar-background: #161b22;
  --dp-scroll-bar-color: #30363d;
  --dp-success-color: #238636;
  --dp-icon-color: #8b949e;
  --dp-danger-color: #da3633;
  --dp-marker-color: #da3633;
  --dp-tooltip-color: #161b22;
}

.dp__main {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.dp__input {
  background: #0d1117 !important;
  border: 1px solid #30363d !important;
  color: #c9d1d9 !important;
  border-radius: 8px !important;
  padding: 12px !important;
  font-size: 14px !important;
}

.dp__input:hover {
  border-color: #58a6ff !important;
}

.dp__input:focus {
  border-color: #58a6ff !important;
  box-shadow: 0 0 0 2px rgba(88, 166, 255, 0.2) !important;
}

.dp__menu {
  background: #161b22 !important;
  border: 1px solid #30363d !important;
  border-radius: 8px !important;
}

.dp__calendar_header {
  color: #8b949e !important;
}

.dp__calendar_item {
  color: #c9d1d9 !important;
}

.dp__cell_inner {
  color: #c9d1d9 !important;
}

.dp__cell_inner:hover {
  background: #21262d !important;
}

.dp__cell_inner.dp__cell_active {
  background: #58a6ff !important;
  color: #0d1117 !important;
}

.dp__time_display {
  color: #c9d1d9 !important;
}
</style>
