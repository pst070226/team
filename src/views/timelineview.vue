<script setup>
/**
 * TimelineView.vue - 项目时间线页
 * 
 * 展示项目里程碑和进度可视化
 */

import teamData from '@/data/members.json'

const timeline = teamData.timeline

// 状态样式计算
function getStatusClass(status) {
  return {
    'status-completed': status === 'completed',
    'status-in-progress': status === 'in-progress',
    'status-pending': status === 'pending'
  }
}

// 日期格式化：YYYY年M月D日
function formatDate(dateStr) {
  const date = new Date(dateStr)
  return `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日`
}

// 状态标签文本
function getStatusText(status) {
  const texts = {
    'completed': '已完成',
    'in-progress': '进行中',
    'pending': '待开始'
  }
  return texts[status] || status
}

// 状态图标
function getStatusIcon(status) {
  const icons = {
    'completed': '✓',
    'in-progress': '◐',
    'pending': '○'
  }
  return icons[status] || '○'
}
</script>

<template>
  <section class="timeline-page">
    <div class="container">
      <!-- 页面标题 -->
      <header class="page-header">
        <h1 class="page-title">项目时间线</h1>
        <p class="page-desc">我们的项目历程，见证每一步成长</p>
      </header>

      <!-- 时间线主体 -->
      <div class="timeline-container">
        <div class="timeline-track">
          <!-- 时间线节点 -->
          <article 
            v-for="(milestone, index) in timeline" 
            :key="milestone.id"
            class="timeline-node"
            :class="getStatusClass(milestone.status)"
          >
            <!-- 连接线（除最后一个节点外） -->
            <div 
              class="node-line" 
              :class="{ 'is-last': index === timeline.length - 1 }"
            ></div>

            <!-- 状态圆点 -->
            <div class="node-dot">
              <span class="node-icon">{{ getStatusIcon(milestone.status) }}</span>
            </div>

            <!-- 里程碑内容卡片 -->
            <div class="node-card">
              <time class="node-date">{{ formatDate(milestone.date) }}</time>
              <h3 class="node-title">{{ milestone.title }}</h3>
              <p class="node-desc">{{ milestone.description }}</p>
              <span class="node-status">
                {{ getStatusText(milestone.status) }}
              </span>
            </div>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* ===== 页面整体 ===== */
.timeline-page {
  min-height: calc(100vh - 60px);
  padding: var(--space-3xl) 0;
  background: var(--color-bg);
}

/* ===== 页面标题 ===== */
.page-header {
  text-align: center;
  margin-bottom: var(--space-3xl);
}

.page-title {
  font-size: var(--font-4xl);
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.02em;
  margin-bottom: var(--space-sm);
}

.page-desc {
  font-size: var(--font-lg);
  color: var(--color-text-muted);
  line-height: var(--line-height-relaxed);
}

/* ===== 时间线容器 ===== */
.timeline-container {
  max-width: var(--container-md);
  margin: 0 auto;
  padding-left: var(--space-xl);
  padding-right: var(--space-md);
}

.timeline-track {
  position: relative;
}

/* ===== 时间线节点 ===== */
.timeline-node {
  position: relative;
  display: flex;
  align-items: flex-start;
  gap: var(--space-lg);
  padding-bottom: var(--space-2xl);
}

.timeline-node:last-child {
  padding-bottom: 0;
}

/* ===== 连接线 ===== */
.node-line {
  position: absolute;
  left: 11px; /* 圆点半径 */
  top: 24px;
  width: 2px;
  height: calc(100% - 24px);
  background: var(--color-border);
}

/* 已完成：实线 */
.timeline-node.status-completed .node-line {
  background: var(--color-success);
}

/* 进行中/待开始：虚线 */
.timeline-node.status-in-progress .node-line,
.timeline-node.status-pending .node-line {
  background: repeating-linear-gradient(
    to bottom,
    var(--color-border) 0px,
    var(--color-border) 8px,
    transparent 8px,
    transparent 16px
  );
}

/* 进行中虚线颜色 */
.timeline-node.status-in-progress .node-line {
  background: repeating-linear-gradient(
    to bottom,
    var(--color-primary) 0px,
    var(--color-primary) 8px,
    transparent 8px,
    transparent 16px
  );
}

/* 最后一个节点隐藏连接线 */
.node-line.is-last {
  display: none;
}

/* ===== 状态圆点 ===== */
.node-dot {
  position: relative;
  z-index: 1;
  width: 24px;
  height: 24px;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: var(--shadow-sm);
}

.node-icon {
  font-size: 12px;
  line-height: 1;
}

/* 已完成：绿色 */
.timeline-node.status-completed .node-dot {
  background: var(--color-success);
  color: var(--color-text-inverse);
}

/* 进行中：蓝色 */
.timeline-node.status-in-progress .node-dot {
  background: var(--color-primary);
  color: var(--color-text-inverse);
  animation: pulse 2s ease-in-out infinite;
}

/* 待开始：灰色 */
.timeline-node.status-pending .node-dot {
  background: var(--color-bg-secondary);
  color: var(--color-text-light);
  border: 2px solid var(--color-border);
}

/* ===== 里程碑卡片 ===== */
.node-card {
  flex: 1;
  background: var(--color-bg-card);
  border-radius: var(--radius-lg);
  padding: var(--space-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--color-border-light);
  transition: transform var(--transition-base), box-shadow var(--transition-base);
}

.node-card:hover {
  transform: translateX(4px);
  box-shadow: var(--shadow-lg);
}

.node-date {
  display: block;
  font-size: var(--font-sm);
  color: var(--color-text-muted);
  margin-bottom: var(--space-xs);
  font-family: var(--font-family-mono);
}

.node-title {
  font-size: var(--font-xl);
  font-weight: 600;
  color: var(--color-text);
  margin-bottom: var(--space-sm);
  line-height: var(--line-height-tight);
}

.node-desc {
  font-size: var(--font-base);
  color: var(--color-text-muted);
  line-height: var(--line-height-relaxed);
  margin-bottom: var(--space-md);
}

/* ===== 状态标签 ===== */
.node-status {
  display: inline-block;
  font-size: var(--font-sm);
  padding: var(--space-xs) var(--space-sm);
  border-radius: var(--radius-sm);
  font-weight: 500;
}

/* 已完成 */
.timeline-node.status-completed .node-status {
  background: rgba(34, 197, 94, 0.1);
  color: var(--color-success);
}

/* 进行中 */
.timeline-node.status-in-progress .node-status {
  background: rgba(59, 130, 246, 0.1);
  color: var(--color-primary);
}

/* 待开始 */
.timeline-node.status-pending .node-status {
  background: var(--color-bg-secondary);
  color: var(--color-text-light);
}

/* ===== 动效 ===== */
@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.1);
  }
}

/* ===== 响应式 ===== */
@media (max-width: 768px) {
  .timeline-page {
    padding: var(--space-2xl) 0;
  }

  .page-title {
    font-size: var(--font-2xl);
  }

  .page-desc {
    font-size: var(--font-base);
  }

  .timeline-container {
    padding-left: var(--space-lg);
    padding-right: var(--space-sm);
  }

  .timeline-node {
    gap: var(--space-md);
    padding-bottom: var(--space-xl);
  }

  .node-card {
    padding: var(--space-md);
  }

  .node-title {
    font-size: var(--font-lg);
  }

  .node-desc {
    font-size: var(--font-sm);
  }
}

@media (max-width: 480px) {
  .timeline-container {
    padding-left: var(--space-md);
  }

  .node-dot {
    width: 20px;
    height: 20px;
  }

  .node-icon {
    font-size: 10px;
  }

  .node-line {
    left: 9px;
  }
}
</style>