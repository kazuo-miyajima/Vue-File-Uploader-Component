<script setup lang="ts">
import { ref } from 'vue'

// 親へ File オブジェクトを送るための設定
const emit = defineEmits<{
  (e: 'dropped', file: File): void
}>()

const active = ref(false)

// ドラッグ状態の切り替え
const toggleActive = () => {
  active.value = !active.value
}

// ドロップされた時の処理
const handleDrop = (e: DragEvent) => {
  toggleActive() // 背景色を元に戻す
  const file = e.dataTransfer?.files[0]
  if (file) {
    emit('dropped', file) // 親に送る
  }
}

// ボタンでファイルが選ばれた時の処理
const handleSelect = (e: Event) => {
  const target = e.target as HTMLInputElement
  const file = target.files?.[0]
  if (file) {
    emit('dropped', file) // 親に送る
  }
}
</script>

<template>
  <div
    class="dropzone"
    :class="{ 'active-dropzone': active }"
    @dragenter.prevent="toggleActive"
    @dragleave.prevent="toggleActive"
    @dragover.prevent
    @drop.prevent="handleDrop"
  >
    <span>ファイルのドラッグ＆ドロップ</span>
    <span>または</span>
    <label for="dropzoneFile">ファイルを選択</label>
    <input type="file" id="dropzoneFile" @change="handleSelect" />
  </div>
</template>

<style scoped>
/* SCSSを使わない、標準CSSの書き方です */
.dropzone {
  width: 400px;
  height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  row-gap: 16px;
  border: 2px dashed #41b883;
  background-color: #fff;
  transition: 0.3s ease all;
}

.dropzone label {
  padding: 8px 12px;
  color: #fff;
  background-color: #41b883;
  cursor: pointer;
}

.dropzone input {
  display: none;
}

/* ドラッグ中の見た目 */
.active-dropzone {
  color: #fff;
  border-color: #fff;
  background-color: #41b883;
}

.active-dropzone label {
  background-color: #fff;
  color: #41b883;
}
</style>