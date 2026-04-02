<script setup>
import teamData from '@/data/members.json'
</script>

<template>
  <section class="home">
    <div class="container">
      <div class="hero">
        <h1 class="hero-title">TeamVerse 团队宇宙</h1>
        <p class="hero-slogan">汇聚每一位成员的光芒</p>
      </div>
      <div class="features">
        <div class="feature-card">
          <h3>专业技能</h3>
          <p>我们拥有丰富的技术经验</p>
        </div>
        <div class="feature-card">
          <h3>创新能力</h3>
          <p>持续探索新技术</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.home {
  min-height: calc(100vh - 60px);
  padding: 80px 0;
}

.hero {
  text-align: center;
  padding: 60px 20px;
  background-color: #f5f5f5;
}

.hero-title {
  color: #333333;
  font-size: 36px;
  margin-bottom: 20px;
}

.hero-slogan {
  color: #666666;
  font-size: 20px;
}

.features {
  display: flex;
  justify-content: center;
  gap: 30px;
  padding: 40px 20px;
}

.feature-card {
  padding: 25px;
  border-radius: 12px;
  background: #e8e8e8;
  width: 200px;
  text-align: center;
}

.feature-card h3 {
  color: #2c2c2c;
  font-size: 18px;
  margin-bottom: 10px;
}

.feature-card p {
  color: #7a7a7a;
  font-size: 14px;
}
</style>