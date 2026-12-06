<script setup>
import { computed, onMounted, ref } from 'vue'

const state = ref('checking')
const labels = {
  checking: { text: '检测中', type: 'info' },
  up: { text: '已连接', type: 'success' },
  down: { text: '连接失败', type: 'danger' },
}
const status = computed(() => labels[state.value])

async function checkConnection() {
  state.value = 'checking'
  try {
    const response = await fetch('/actuator/health', {
      cache: 'no-store',
      signal: AbortSignal.timeout(5000),
    })
    if (!response.ok) {
      state.value = 'down'
      return
    }

    const health = await response.json()
    state.value = health.status === 'UP' ? 'up' : 'down'
  } catch {
    state.value = 'down'
  }
}

onMounted(checkConnection)
</script>

<template>
  <main class="workspace">
    <h1>智慧冷链监控与追溯平台</h1>
    <section class="connection" aria-labelledby="connection-heading">
      <div class="connection-header">
        <h2 id="connection-heading">后端连接</h2>
        <div role="status">
          <el-tag :type="status.type" effect="light" round>{{ status.text }}</el-tag>
        </div>
      </div>
      <p v-if="state === 'down'">请先启动后端服务，再重试。</p>
      <el-button type="primary" :loading="state === 'checking'" @click="checkConnection">
        重新检测
      </el-button>
    </section>
  </main>
</template>
