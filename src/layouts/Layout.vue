<template>
  <n-layout style="min-height: 100vh">
    <!-- 主體 -->
    <n-layout>
      <!-- Header -->
      <n-layout-header bordered style="height: 60px; display: flex; align-items: center; padding: 0 20px;">
        <h1>Winbond</h1>
      </n-layout-header>

      <!-- Content -->
      <n-layout-content style="padding: 20px;">
        <router-view />
      </n-layout-content>
    </n-layout>
  </n-layout>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { NButton, NLayout, NLayoutHeader, NLayoutContent, useModal } from 'naive-ui'

const router = useRouter()
const modal = useModal()

const activeKey = ref('/')
const menuOptions = [
  { label: 'Home', key: '/' },
  { label: 'About', key: '/about' }
]

function handleMenuSelect(key) {
  activeKey.value = key
  router.push(key)
}

function openModal() {
  modal.info({
    title: '提示',
    content: '這是一個全局可用的 Modal！'
  })
}
</script>
