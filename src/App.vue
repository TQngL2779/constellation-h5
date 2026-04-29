<template>
  <!-- 
    App.vue - 根组件
    整个应用的顶层容器
  -->
  
  <!-- 
    geometric-bg 是几何背景容器
    用于放置纪念碑谷风格的几何装饰图形
  -->
  <div class="geometric-bg">
    <!-- 
      几何装饰图形 - 用纯CSS绘制
      这些图形会作为背景装饰，营造纪念碑谷的梦幻感
    -->
    
    <!-- 大圆形装饰 - 左上角 -->
    <div class="deco-circle deco-circle--1"></div>
    
    <!-- 小圆形装饰 - 右上角 -->
    <div class="deco-circle deco-circle--2"></div>
    
    <!-- 三角形装饰 - 左侧 -->
    <div class="deco-triangle deco-triangle--1"></div>
    
    <!-- 三角形装饰 - 右侧 -->
    <div class="deco-triangle deco-triangle--2"></div>
    
    <!-- 矩形装饰 - 底部 -->
    <div class="deco-rect deco-rect--1"></div>
    
    <!-- 菱形装饰 -->
    <div class="deco-diamond deco-diamond--1"></div>
    
    <!-- 星星装饰 - 模拟星空效果 -->
    <div class="star star-1">✦</div>
    <div class="star star-2">✦</div>
    <div class="star star-3">✦</div>
    <div class="star star-4">✦</div>
    <div class="star star-5">✦</div>
  </div>
  
  <!-- 
    页面内容区域
    使用 v-if/v-else 来模拟路由切换
    currentPage 变量控制显示哪个页面
  -->
  <div class="app-content">
    <!-- 首页 -->
    <Home 
      v-if="currentPage === 'home'" 
      @go-select="goToSelect"
    />
    
    <!-- 测试选择页 -->
    <Select 
      v-if="currentPage === 'select'" 
      @go-back="goBack"
      @go-quiz="goToQuiz"
    />
    
    <!-- 答题测试页 -->
    <Quiz 
      v-if="currentPage === 'quiz'"
      :type="currentQuizType"
      @go-back="goBackToSelect"
      @go-result="handleResult"
    />
    
    <!-- 
      结果页（占位，后续开发）
      当完成答题后显示
    -->
    <div 
      v-if="currentPage === 'result'"
      class="result-placeholder"
    >
      <div class="result-content">
        <h1>🌟 测试结果</h1>
        <p>测试类型：{{ resultData.type }}</p>
        <p>你的得分：{{ resultData.score }}分</p>
        <button 
          class="result-btn"
          @click="goBackToHome"
        >
          返回首页
        </button>
      </div>
    </div>
  </div>
  
</template>

<script setup>
/*
  Vue 3 Composition API 写法
  <script setup> 是Vue 3.2+的语法糖，更简洁
*/

// 从vue导入需要用到的响应式API
import { ref } from 'vue'

// 导入子组件
import Home from './pages/Home.vue'
import Select from './pages/Select.vue'
import Quiz from './pages/Quiz.vue'

/*
  currentPage - 当前页面状态
  ref() 创建响应式变量，当值改变时界面会自动更新
  可选值：'home' | 'select' | 'quiz' | 'result'
*/
const currentPage = ref('home')

/*
  currentQuizType - 当前选择的测试类型
  用于传递给 Quiz 组件
  可选值：'运势' | '爱情' | '学业' | '事业'
*/
const currentQuizType = ref('运势')

/*
  resultData - 测试结果数据
  用于在结果页显示
*/
const resultData = ref({
  type: '',
  answers: [],
  score: 0,
  questions: []
})

/*
  goToSelect - 跳转到选择页面
  由Home组件触发
*/
const goToSelect = () => {
  currentPage.value = 'select'
}

/*
  goBack - 返回首页
  由Select组件触发
*/
const goBack = () => {
  currentPage.value = 'home'
}

/*
  goToQuiz - 跳转到答题页面
  由Select组件触发
  @param type - 测试类型（运势/爱情/学业/事业）
*/
const goToQuiz = (type) => {
  // 设置当前测试类型
  currentQuizType.value = type
  // 切换到答题页面
  currentPage.value = 'quiz'
}

/*
  goBackToSelect - 从答题页返回选择页
  由Quiz组件触发
*/
const goBackToSelect = () => {
  currentPage.value = 'select'
}

/*
  handleResult - 处理答题结果
  由Quiz组件触发（点击"查看结果"按钮时）
  @param data - 结果数据对象，包含：
    - type: 测试类型
    - answers: 用户答案数组
    - score: 总分数
    - questions: 题目数组
*/
const handleResult = (data) => {
  // 保存结果数据
  resultData.value = data
  // 切换到结果页面
  currentPage.value = 'result'
}

/*
  goBackToHome - 从结果页返回首页
*/
const goBackToHome = () => {
  currentPage.value = 'home'
}
</script>

<style scoped>
/*
  App.vue 组件样式
  注意：这里只包含组件特定的样式
  全局样式在 style.css 中定义
*/

/* 结果页占位符样式 */
.result-placeholder {
  /* 全屏布局 */
  width: 100%;
  min-height: 100vh;
  /* 居中内容 */
  display: flex;
  align-items: center;
  justify-content: center;
  /* 内边距 */
  padding: 20px;
}

.result-content {
  /* 背景 */
  background: rgba(255, 255, 255, 0.05);
  /* 圆角 */
  border-radius: 30px;
  /* 内边距 */
  padding: 50px 40px;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.1);
  /* 居中文字 */
  text-align: center;
  /* 最大宽度 */
  max-width: 400px;
  /* 宽度100% */
  width: 100%;
}

.result-content h1 {
  /* 标题样式 */
  font-size: 28px;
  margin-bottom: 30px;
  /* 渐变色 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-pink));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.result-content p {
  /* 段落样式 */
  color: var(--text-light);
  font-size: 16px;
  margin-bottom: 15px;
}

.result-btn {
  /* 按钮样式 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
  border: none;
  border-radius: 25px;
  padding: 14px 35px;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 20px;
  /* 过渡效果 */
  transition: all 0.3s ease;
}

.result-btn:hover {
  /* 悬停效果 */
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(124, 92, 191, 0.6);
}
</style>
