<template>
  <!-- 
    Home.vue - 首页/欢迎页
    这是用户看到的第一个页面
  -->
  
  <div class="home">
    <!-- 
      主内容区域
      使用 fade-in 类实现淡入动画
    -->
    <div class="home-content">
      
      <!-- 
        标题区域
        包含：大标题 + 副标题
      -->
      <div class="title-section">
        <!-- 大标题 - 使用 emoji 作为装饰 -->
        <h1 class="main-title">
          <span class="emoji">✨</span>
          探索你的星座命运
          <span class="emoji">✨</span>
        </h1>
        
        <!-- 副标题 -->
        <p class="subtitle">
          基于星盘数据的专属测试
        </p>
      </div>
      
      <!-- 
        装饰性星座图标
        用简单的几何图形组合成抽象的星座符号
      -->
      <div class="constellation-icon">
        <div class="constellation-star s1">✦</div>
        <div class="constellation-star s2">✦</div>
        <div class="constellation-star s3">✦</div>
        <div class="constellation-star s4">✦</div>
        <div class="constellation-star s5">✦</div>
        <!-- 连接线 -->
        <svg class="constellation-lines" viewBox="0 0 200 200">
          <line x1="40" y1="60" x2="100" y2="30" />
          <line x1="100" y1="30" x2="160" y2="70" />
          <line x1="160" y1="70" x2="130" y2="140" />
          <line x1="130" y1="140" x2="60" y2="160" />
          <line x1="60" y1="160" x2="40" y2="60" />
        </svg>
      </div>
      
      <!-- 
        功能性提示
        告诉用户接下来做什么
      -->
      <p class="hint-text">
        点击下方按钮，开始你的星座探索之旅
      </p>
      
      <!-- 
        开始测试按钮
        点击后触发 goSelect 事件，通知父组件切换页面
      -->
      <button 
        class="start-btn"
        @click="handleStart"
      >
        <span class="btn-text">开始测试</span>
        <span class="btn-icon">→</span>
      </button>
      
      <!-- 
        底部装饰文字
        增加仪式感
      -->
      <p class="footer-text">
        🌟 十二星座 · 专属解读 🌟
      </p>
      
    </div>
  </div>
  
</template>

<script setup>
/*
  Vue 3 Composition API
  首页逻辑
*/

/*
  defineEmits - 声明这个组件可以触发的事件
  这是一个宏命令，不需要导入，直接使用
*/
const emit = defineEmits(['go-select'])

/*
  handleStart - 处理点击"开始测试"按钮
*/
const handleStart = () => {
  // 触发 go-select 事件，父组件会收到通知并切换到 Select 页面
  emit('go-select')
}
</script>

<style scoped>
/*
  scoped CSS - 这些样式只对 Home.vue 生效
*/

/* ============================
   页面容器
   ============================ */
.home {
  width: 100%;
  min-height: 100vh;
  display: flex;
  /* 垂直居中 */
  align-items: center;
  /* 水平居中 */
  justify-content: center;
  /* 内边距 */
  padding: 20px;
}

/* ============================
   主内容区域
   ============================ */
.home-content {
  text-align: center;
  max-width: 400px;
  width: 100%;
  
  /* 淡入动画：页面加载时从下方浮上来 */
  animation: fadeIn 1s ease-out;
}

/* ============================
   标题区域
   ============================ */
.title-section {
  margin-bottom: 40px;
}

.main-title {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-white);
  margin-bottom: 16px;
  /* 字间距 */
  letter-spacing: 2px;
  /* 文字阴影，增加发光效果 */
  text-shadow: 0 0 20px rgba(124, 92, 191, 0.5);
}

.subtitle {
  font-size: 1rem;
  color: var(--text-light);
  /* 字体稍微细一点 */
  font-weight: 300;
}

/* emoji 样式 */
.emoji {
  display: inline-block;
  /* emoji 大小 */
  font-size: 1.5rem;
  /* 轻微的上下浮动动画 */
  animation: float 2s ease-in-out infinite;
}

/* 第二个 emoji 延迟动画，产生交错效果 */
.emoji:last-child {
  animation-delay: 0.5s;
}

/* ============================
   星座图标装饰
   ============================ */
.constellation-icon {
  position: relative;
  width: 200px;
  height: 200px;
  margin: 0 auto 30px;
}

/* 星座中的星星 */
.constellation-star {
  position: absolute;
  color: var(--geo-gold);
  font-size: 14px;
  /* 发光效果 */
  text-shadow: 0 0 10px var(--geo-gold);
  animation: twinkle 2s ease-in-out infinite;
}

/* 5颗星星的位置，围绕成星座形状 */
.s1 { top: 30%; left: 20%; }
.s2 { top: 15%; left: 50%; }
.s3 { top: 35%; right: 10%; }
.s4 { bottom: 25%; right: 15%; }
.s5 { bottom: 20%; left: 30%; }

/* 星星闪烁动画，每颗延迟不同 */
.s1 { animation-delay: 0s; }
.s2 { animation-delay: 0.3s; }
.s3 { animation-delay: 0.6s; }
.s4 { animation-delay: 0.9s; }
.s5 { animation-delay: 1.2s; }

/* 连接星星的线 */
.constellation-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.constellation-lines line {
  stroke: rgba(255, 213, 79, 0.3);
  stroke-width: 1;
}

/* ============================
   提示文字
   ============================ */
.hint-text {
  color: var(--text-muted);
  font-size: 0.875rem;
  margin-bottom: 30px;
}

/* ============================
   开始按钮
   ============================ */
.start-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 16px 40px;
  font-size: 1.125rem;
  font-weight: 600;
  color: white;
  /* 渐变背景 */
  background: linear-gradient(135deg, 
    var(--color-primary), 
    var(--color-pink)
  );
  /* 圆角 */
  border-radius: 50px;
  /* 阴影 */
  box-shadow: var(--shadow-soft), var(--shadow-glow);
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 保持按钮在动画过程中稳定 */
  transform: translateY(0);
}

.start-btn:hover {
  /* 悬浮时上浮 */
  transform: translateY(-3px);
  /* 阴影增强 */
  box-shadow: 
    0 8px 30px rgba(0, 0, 0, 0.4),
    0 0 50px rgba(124, 92, 191, 0.6);
}

.start-btn:active {
  /* 点击时下沉 */
  transform: translateY(1px);
}

.btn-text {
  /* 按钮文字 */
}

.btn-icon {
  font-size: 1.25rem;
  /* 箭头稍微右移 */
  transform: translateX(0);
  transition: transform 0.3s ease;
}

.start-btn:hover .btn-icon {
  transform: translateX(5px);
}

/* ============================
   底部文字
   ============================ */
.footer-text {
  margin-top: 50px;
  color: var(--text-muted);
  font-size: 0.875rem;
  letter-spacing: 1px;
}

/* ============================
   动画定义
   ============================ */

/* 淡入动画：页面加载时从下方淡入 */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* emoji 上下浮动 */
@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-5px);
  }
}

/* 星星闪烁 */
@keyframes twinkle {
  0%, 100% {
    opacity: 0.5;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.3);
  }
}
</style>
