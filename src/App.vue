<script setup lang="ts">
import { ref } from 'vue'
import DropZone from './components/DropZone.vue'

const selectedFile = ref<File | null>(null)

// 子から File が届いた時の処理
const onFileDropped = (file: File) => {
  selectedFile.value = file
  // ここにファイルを処理するコードを追加
}
</script>

<template>
  <div class="app">
    <DropZone @dropped="onFileDropped" />
    <p v-if="selectedFile">選択されたファイル: {{ selectedFile.name }}</p>
  </div>
</template>