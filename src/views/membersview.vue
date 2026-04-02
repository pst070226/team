<script setup>
/**
 * MembersView.vue - 成员展示页
 * 
 * 任务：设计并实现成员展示页
 * 
 * 要求：
 * 1. 展示四位成员的详细信息
 * 2. 卡片式布局，每个成员一张卡片
 * 3. 卡片包含：头像、姓名、角色、简介、技能标签、社交链接
 * 4. 响应式设计（移动端适配）
 * 5. 使用 CSS 变量（src/styles/variables.css）
 * 6. 数据从 members.json 读取
 * 
 * 参考：
 * - teamData.members（成员数组）
 *   - member.name（姓名）
 *   - member.role（角色）
 *   - member.avatar（头像路径）
 *   - member.bio（简介）
 *   - member.skills（技能数组）
 *   - member.social.github / email
 */

import teamData from '@/data/members.json'

const members = teamData.members

// TODO: 在此处添加你的逻辑
</script>

<template>
  <section class="members">
    <div class="container">
      <!-- TODO: 实现成员展示内容 -->
      
      <!-- 建议结构：
        1. 页面标题："团队成员"
        2. 成员卡片网格：使用 grid 或 flex
        3. 每张卡片：头像 + 姓名 + 角色 + 简介 + 技能 + 社交链接
      -->
      
      <div class="placeholder">
        <h1>成员展示页待实现</h1>
        <p>四位成员的信息需要在卡片中展示</p>
        <pre>members 数据：{{ members }}</pre>
      </div>
    </div>
  </section>
</template>

<style scoped>
.members {
  min-height: calc(100vh - 60px);
  padding: var(--space-3xl) 0;
}

/* TODO: 实现你的样式 */

.placeholder {
  text-align: center;
  padding: var(--space-2xl);
  color: var(--color-text-muted);
}

.placeholder h1 {
  font-size: var(--font-3xl);
  margin-bottom: var(--space-md);
}

.placeholder p {
  font-size: var(--font-lg);
  margin-bottom: var(--space-lg);
}

.placeholder pre {
  font-size: var(--font-sm);
  text-align: left;
  background: var(--color-bg-secondary);
  padding: var(--space-md);
  border-radius: var(--radius-md);
  overflow-x: auto;
}

/* 响应式断点参考：
  - sm: 640px
  - md: 768px
  - lg: 1024px
  - xl: 1200px
*/
</style>