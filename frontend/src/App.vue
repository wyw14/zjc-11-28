<template>
  <div class="app">
    <header class="app-header">
      <div class="container header-inner">
        <router-link to="/" class="logo">
          <span class="logo-icon">📖</span>
          <span class="logo-text">微小说接力</span>
        </router-link>
        <nav class="nav">
          <router-link to="/" class="nav-link" exact-active-class="active">故事广场</router-link>
          <router-link to="/admin" class="nav-link" active-class="active">管理中心</router-link>
        </nav>
      </div>
    </header>

    <transition name="announce">
      <div
        v-if="showAnnouncement"
        class="announcement-bar"
      >
        <div class="container announcement-inner">
          <span class="announcement-icon">📢</span>
          <div class="announcement-content">{{ announcement?.content }}</div>
          <button
            class="announcement-close"
            @click.stop="dismissAnnouncement"
            aria-label="关闭公告"
          >
            ×
          </button>
        </div>
      </div>
    </transition>

    <main class="app-main">
      <router-view v-slot="{ Component }">
        <transition name="fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>
    <footer class="app-footer">
      <div class="container">
        <p>社区微小说接力创作工具 · 每篇故事最多10人接龙 · 字数上限5000字</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import api from './api.js'

const DISMISS_KEY = 'dismissed_announcement_id'

const announcement = ref(null)
const loadingAnnouncement = ref(true)

const showAnnouncement = computed(() => {
  if (!announcement.value) return false
  const dismissedId = localStorage.getItem(DISMISS_KEY)
  return dismissedId !== announcement.value.id
})

async function loadAnnouncement() {
  try {
    const data = await api.getAnnouncement()
    announcement.value = data
  } catch (e) {
    console.error('加载公告失败:', e)
  } finally {
    loadingAnnouncement.value = false
  }
}

function dismissAnnouncement() {
  if (announcement.value?.id) {
    localStorage.setItem(DISMISS_KEY, announcement.value.id)
  }
}

onMounted(loadAnnouncement)
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
  box-shadow: var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  color: white;
  font-size: 20px;
  font-weight: 700;
}

.logo:hover {
  color: white;
}

.logo-icon {
  font-size: 28px;
}

.nav {
  display: flex;
  gap: 8px;
}

.nav-link {
  color: rgba(255, 255, 255, 0.85);
  padding: 8px 16px;
  border-radius: var(--radius-sm);
  font-weight: 500;
  transition: all 0.2s;
}

.nav-link:hover {
  color: white;
  background: rgba(255, 255, 255, 0.15);
}

.nav-link.active {
  color: white;
  background: rgba(255, 255, 255, 0.2);
}

.announcement-bar {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  border-bottom: 1px solid #fcd34d;
  color: #92400e;
  font-size: 14px;
  line-height: 1.6;
}

.announcement-inner {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 24px;
}

.announcement-icon {
  font-size: 18px;
  flex-shrink: 0;
}

.announcement-content {
  flex: 1;
  font-weight: 500;
}

.announcement-close {
  background: none;
  border: none;
  color: #92400e;
  font-size: 22px;
  line-height: 1;
  width: 28px;
  height: 28px;
  padding: 0;
  border-radius: 50%;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.2s;
  opacity: 0.7;
}

.announcement-close:hover {
  background: rgba(146, 64, 14, 0.12);
  opacity: 1;
}

.announce-enter-active,
.announce-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}

.announce-enter-from,
.announce-leave-to {
  opacity: 0;
  max-height: 0;
  padding-top: 0;
  padding-bottom: 0;
}

.announce-enter-to,
.announce-leave-from {
  max-height: 200px;
}

.app-main {
  flex: 1;
}

.app-footer {
  background: var(--surface);
  border-top: 1px solid var(--border);
  padding: 20px 0;
  margin-top: 40px;
  color: var(--text-muted);
  font-size: 13px;
  text-align: center;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
