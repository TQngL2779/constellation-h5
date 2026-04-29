<template>
  <!-- 
    Select.vue - 测试选择页面
    用户在这里选择想要进行的测试类型
  -->
  
  <div class="select-page">
    <div class="select-content">
      
      <!-- 
        页面标题
      -->
      <h1 class="page-title">
        <span class="icon">🎯</span>
        选择你的测试类型
      </h1>
      
      <!-- 
        测试类型卡片网格
        使用 CSS Grid 布局，2x2 网格
      -->
      <div class="card-grid">
        
        <!-- 
          运势测试卡片
          点击后跳转到答题页面
        -->
        <div 
          class="test-card"
          @click="handleCardClick('运势')"
        >
          <!-- 卡片顶部的彩色条 -->
          <div class="card-accent card-accent--fortune"></div>
          
          <!-- 卡片图标 -->
          <div class="card-icon">🌟</div>
          
          <!-- 卡片标题 -->
          <h3 class="card-title">运势测试</h3>
          
          <!-- 卡片描述 -->
          <p class="card-desc">
            探索今日/本周/本月<br>整体运势走向
          </p>
          
          <!-- 卡片底部标签 -->
          <div class="card-tag">
            <span>综合</span>
            <span>5分钟</span>
          </div>
        </div>
        
        <!-- 爱情测试卡片 -->
        <div 
          class="test-card"
          @click="handleCardClick('爱情')"
        >
          <div class="card-accent card-accent--love"></div>
          <div class="card-icon">💕</div>
          <h3 class="card-title">爱情测试</h3>
          <p class="card-desc">
            分析你的爱情模式<br>寻找灵魂伴侣
          </p>
          <div class="card-tag">
            <span>情感</span>
            <span>8分钟</span>
          </div>
        </div>
        
        <!-- 学业测试卡片 -->
        <div 
          class="test-card"
          @click="handleCardClick('学业')"
        >
          <div class="card-accent card-accent--study"></div>
          <div class="card-icon">📚</div>
          <h3 class="card-title">学业测试</h3>
          <p class="card-desc">
            发掘学习潜能<br>考试运势分析
          </p>
          <div class="card-tag">
            <span>事业</span>
            <span>6分钟</span>
          </div>
        </div>
        
        <!-- 事业测试卡片 -->
        <div 
          class="test-card"
          @click="handleCardClick('事业')"
        >
          <div class="card-accent card-accent--career"></div>
          <div class="card-icon">💼</div>
          <h3 class="card-title">事业测试</h3>
          <p class="card-desc">
            职业方向建议<br>事业巅峰预测
          </p>
          <div class="card-tag">
            <span>发展</span>
            <span>7分钟</span>
          </div>
        </div>
        
      </div>
      
      <!-- 
        返回按钮
        点击返回首页
      -->
      <button 
        class="back-btn"
        @click="handleBack"
      >
        <span class="back-icon">←</span>
        <span>返回首页</span>
      </button>
      
    </div>
  </div>
  
</template>

<script setup>
/*
  Vue 3 Composition API
  测试选择页面逻辑
*/

// defineEmits - 声明可以触发的事件
const emit = defineEmits(['go-back', 'go-quiz'])

/*
  handleBack - 返回首页
*/
const handleBack = () => {
  emit('go-back')
}

/*
  handleCardClick - 处理点击测试卡片
  @param type - 测试类型（运势/爱情/学业/事业）
  
  点击后触发 go-quiz 事件，通知父组件跳转到答题页面
*/
const handleCardClick = (type) => {
  // 触发 go-quiz 事件，传递测试类型
  // 父组件（App.vue）会处理跳转逻辑
  emit('go-quiz', type)
}

</script>

<style scoped>
/*
  Select.vue 组件样式
  注意：这里只包含组件特定的样式
  全局样式在 style.css 中定义
*/

/* 页面容器 */
.select-page {
  /* 全屏布局 */
  width: 100%;
  min-height: 100vh;
  /* 居中内容 */
  display: flex;
  align-items: center;
  justify-content: center;
  /* 上下内边距 */
  padding: 40px 20px;
}

/* 内容容器 */
.select-content {
  /* 最大宽度 */
  max-width: 500px;
  /* 宽度100% */
  width: 100%;
}

/* 页面标题 */
.page-title {
  /* 居中 */
  text-align: center;
  /* 字体大小 */
  font-size: 26px;
  /* 下边距 */
  margin-bottom: 35px;
  /* 渐变色文字 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-pink));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  /* 弹性布局 */
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.icon {
  /* 图标大小 */
  font-size: 30px;
}

/* 卡片网格 - 2x2布局 */
.card-grid {
  /* CSS Grid 布局 */
  display: grid;
  /* 2列 */
  grid-template-columns: repeat(2, 1fr);
  /* 列间距 */
  gap: 20px;
  /* 下边距 */
  margin-bottom: 35px;
}

/* 测试卡片 */
.test-card {
  /* 相对定位 */
  position: relative;
  /* 背景 */
  background: rgba(255, 255, 255, 0.05);
  /* 圆角 */
  border-radius: 20px;
  /* 内边距 */
  padding: 25px 20px;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.1);
  /* 阴影 */
  box-shadow: var(--shadow-soft);
  /* 鼠标样式 */
  cursor: pointer;
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 溢出隐藏 */
  overflow: hidden;
}

.test-card:hover {
  /* 悬停时上移 */
  transform: translateY(-5px);
  /* 边框变亮 */
  border-color: var(--color-primary);
  /* 阴影加深 */
  box-shadow: var(--shadow-glow);
  /* 背景变亮 */
  background: rgba(255, 255, 255, 0.08);
}

/* 卡片顶部彩色条 */
.card-accent {
  /* 绝对定位 */
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  /* 高度 */
  height: 4px;
}

/* 不同类型的彩色条颜色 */
.card-accent--fortune {
  background: linear-gradient(90deg, #ffd54f, #ff8a80);
}

.card-accent--love {
  background: linear-gradient(90deg, #f8bbd9, #e91e63);
}

.card-accent--study {
  background: linear-gradient(90deg, #81d4fa, #2196f3);
}

.card-accent--career {
  background: linear-gradient(90deg, #a5d6a7, #4caf50);
}

/* 卡片图标 */
.card-icon {
  /* 居中 */
  text-align: center;
  /* 字号 */
  font-size: 40px;
  /* 下边距 */
  margin-bottom: 12px;
}

/* 卡片标题 */
.card-title {
  /* 居中 */
  text-align: center;
  /* 字号 */
  font-size: 18px;
  /* 下边距 */
  margin-bottom: 10px;
  /* 颜色 */
  color: var(--text-white);
}

/* 卡片描述 */
.card-desc {
  /* 居中 */
  text-align: center;
  /* 颜色 */
  color: var(--text-muted);
  /* 字号 */
  font-size: 13px;
  /* 行高 */
  line-height: 1.5;
  /* 下边距 */
  margin-bottom: 15px;
}

/* 卡片标签 */
.card-tag {
  /* 居中 */
  text-align: center;
  /* 弹性布局 */
  display: flex;
  justify-content: center;
  /* 间距 */
  gap: 8px;
}

.card-tag span {
  /* 背景 */
  background: rgba(255, 255, 255, 0.1);
  /* 圆角 */
  border-radius: 10px;
  /* 内边距 */
  padding: 4px 10px;
  /* 字号 */
  font-size: 12px;
  /* 颜色 */
  color: var(--text-light);
}

/* 返回按钮 */
.back-btn {
  /* 块级元素 */
  display: block;
  /* 居中 */
  margin: 0 auto;
  /* 透明背景 */
  background: transparent;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.3);
  /* 圆角 */
  border-radius: 25px;
  /* 内边距 */
  padding: 12px 30px;
  /* 文字颜色 */
  color: var(--text-light);
  /* 字号 */
  font-size: 15px;
  /* 鼠标样式 */
  cursor: pointer;
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 弹性布局 */
  display: flex;
  align-items: center;
  gap: 8px;
}

.back-btn:hover {
  /* 悬停时边框变亮 */
  border-color: var(--color-primary);
  /* 文字变亮 */
  color: var(--text-white);
}

.back-icon {
  /* 图标大小 */
  font-size: 16px;
}

/* ============================
   响应式适配
   ============================ */

/* 手机屏幕 */
@media (max-width: 480px) {
  .page-title {
    font-size: 22px;
  }
  
  .card-grid {
    /* 单列布局 */
    grid-template-columns: 1fr;
    /* 间距减小 */
    gap: 15px;
  }
  
  .card-icon {
    font-size: 35px;
  }
  
  .card-title {
    font-size: 16px;
  }
}
</style>
