<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { ElMessage } from 'element-plus'

const tableRef = ref()
const dragIndex = ref(-1)
const dropIndex = ref(-1)
const dragging = ref(false)

const tableData = ref([
  { id: 1, name: '张三', age: 28, address: '北京市朝阳区' },
  { id: 2, name: '李四', age: 32, address: '上海市浦东新区' },
  { id: 3, name: '王五', age: 24, address: '广州市天河区' },
  { id: 4, name: '赵六', age: 35, address: '深圳市南山区' },
  { id: 5, name: '孙七', age: 29, address: '杭州市西湖区' },
  { id: 6, name: '周八', age: 26, address: '成都市锦江区' },
  { id: 7, name: '吴九', age: 31, address: '武汉市武昌区' },
  { id: 8, name: '郑十', age: 27, address: '南京市鼓楼区' },
])

// 记录原始顺序，用于判断是否发生变化
const originalOrder = ref(tableData.value.map(item => item.id))

function handleDragStart(index) {
  dragIndex.value = index
  dragging.value = true
}

function handleDragOver(index, e) {
  e.preventDefault()
  if (index === dragIndex.value) return
  dropIndex.value = index
}

function handleDrop() {
  if (dragIndex.value === -1 || dropIndex.value === -1 || dragIndex.value === dropIndex.value) {
    return
  }
  
  const item = tableData.value.splice(dragIndex.value, 1)[0]
  tableData.value.splice(dropIndex.value, 0, item)
  
  ElMessage.success(`已将 "${item.name}" 从第 ${dragIndex.value + 1} 行移动到第 ${dropIndex.value + 1} 行`)
  
  dragIndex.value = -1
  dropIndex.value = -1
  dragging.value = false
}

function handleDragEnd() {
  dragIndex.value = -1
  dropIndex.value = -1
  dragging.value = false
}

function resetOrder() {
  tableData.value.sort((a, b) => {
    return originalOrder.value.indexOf(a.id) - originalOrder.value.indexOf(b.id)
  })
  ElMessage.info('已重置为原始顺序')
}

function getRowClass({ rowIndex }) {
  if (dragging.value) {
    if (rowIndex === dragIndex.value) return 'dragging-row'
    if (rowIndex === dropIndex.value) return 'drop-target-row'
  }
  return ''
}
</script>

<template>
  <div class="container">
    <h1>🎯 Element Plus el-table 原生拖拽示例</h1>
    <p class="subtitle">按住左侧 ⋮⋮ 图标拖拽行即可调整顺序，无需任何第三方拖拽库</p>
    
    <div class="toolbar">
      <el-button type="primary" @click="resetOrder">重置顺序</el-button>
      <span class="hint">当前共 {{ tableData.length }} 条数据</span>
    </div>

    <el-table
      ref="tableRef"
      :data="tableData"
      border
      stripe
      style="width: 100%"
      :row-class-name="getRowClass"
    >
      <!-- 拖拽手柄列 -->
      <el-table-column width="60" align="center">
        <template #default="{ $index }">
          <div
            class="drag-handle"
            draggable="true"
            title="拖拽以调整顺序"
            @dragstart="handleDragStart($index)"
            @dragover="handleDragOver($index, $event)"
            @drop="handleDrop()"
            @dragend="handleDragEnd"
          >
            ⋮⋮
          </div>
        </template>
      </el-table-column>

      <el-table-column type="index" label="序号" width="80" align="center" />
      
      <el-table-column prop="name" label="姓名" width="120">
        <template #default="{ row }">
          <el-tag size="small" type="info">{{ row.name }}</el-tag>
        </template>
      </el-table-column>
      
      <el-table-column prop="age" label="年龄" width="100" align="center" />
      
      <el-table-column prop="address" label="地址" />
      
      <el-table-column label="操作" width="120" align="center">
        <template #default="{ $index }">
          <el-button
            link
            type="primary"
            size="small"
            :disabled="$index === 0"
            @click="handleDragStart($index); dropIndex = $index - 1; handleDrop()"
          >
            ↑
          </el-button>
          <el-button
            link
            type="primary"
            size="small"
            :disabled="$index === tableData.length - 1"
            @click="handleDragStart($index); dropIndex = $index + 1; handleDrop()"
          >
            ↓
          </el-button>
        </template>
      </el-table-column>
    </el-table>

    <div class="code-block">
      <h3>📦 当前数据顺序（实时）：</h3>
      <pre>{{ JSON.stringify(tableData.map(i => i.name), null, 2) }}</pre>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 40px 20px;
}

h1 {
  text-align: center;
  color: #409eff;
  margin-bottom: 8px;
}

.subtitle {
  text-align: center;
  color: #606266;
  margin-bottom: 24px;
  font-size: 14px;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.hint {
  color: #909399;
  font-size: 13px;
}

.drag-handle {
  cursor: grab;
  color: #c0c4cc;
  font-size: 18px;
  user-select: none;
  padding: 6px;
  transition: color 0.2s;
}

.drag-handle:hover {
  color: #409eff;
}

.drag-handle:active {
  cursor: grabbing;
}

.code-block {
  margin-top: 24px;
  padding: 16px;
  background: #f5f7fa;
  border-radius: 8px;
}

.code-block h3 {
  margin-top: 0;
  color: #303133;
  font-size: 14px;
}

.code-block pre {
  margin: 0;
  font-size: 13px;
  color: #606266;
  background: #fff;
  padding: 12px;
  border-radius: 4px;
  border: 1px solid #ebeef5;
}

:deep(.dragging-row) {
  background-color: #ecf5ff !important;
  opacity: 0.7;
}

:deep(.drop-target-row) {
  background-color: #f0f9eb !important;
  border-top: 2px dashed #67c23a;
  border-bottom: 2px dashed #67c23a;
}
</style>
