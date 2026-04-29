<template>
  <!-- 
    Quiz.vue - 答题测试页面
    用户在这里完成各个测试类型的题目
  -->
  
  <div class="quiz-page">
    <div class="quiz-content">
      
      <!-- ============================
           页面头部区域
           ============================ -->
      
      <!-- 返回按钮 -->
      <button 
        class="back-btn"
        @click="handleBack"
        aria-label="返回上一页"
      >
        <span class="back-icon">←</span>
        <span>返回</span>
      </button>
      
      <!-- 测试类型标题 -->
      <h1 class="quiz-title">
        <span class="title-icon">{{ currentIcon }}</span>
        <span class="title-text">{{ testTypeName }}</span>
      </h1>
      
      <!-- ============================
           进度条区域
           ============================ -->
      
      <!-- 进度信息 -->
      <div class="progress-info">
        <span class="progress-current">{{ currentIndex + 1 }}</span>
        <span class="progress-separator">/</span>
        <span class="progress-total">{{ totalQuestions }}</span>
      </div>
      
      <!-- 进度条 -->
      <div class="progress-bar">
        <div 
          class="progress-fill"
          :style="{ width: progressPercent + '%' }"
        ></div>
      </div>
      
      <!-- ============================
           题目区域（带动画效果）
           ============================ -->
      
      <!-- 题目容器 - 使用 transition 实现动画 -->
      <transition name="fade-slide" mode="out-in">
        <div 
          :key="currentIndex"
          class="question-container"
        >
          <!-- 题目文字 -->
          <div class="question-card">
            <div class="question-number">
              题目 {{ currentIndex + 1 }}
            </div>
            <p class="question-text">
              {{ currentQuestion.question }}
            </p>
          </div>
          
          <!-- ============================
               选项区域
               ============================ -->
          
          <div class="options-container">
            <!-- 
              选项按钮
              v-for 遍历4个选项
              :class 动态绑定选中状态
            -->
            <button
              v-for="(option, index) in currentQuestion.options"
              :key="index"
              :class="[
                'option-btn',
                {
                  'option-btn--selected': answers[currentIndex] === optionLabels[index],
                  'option-btn--A': optionLabels[index] === 'A',
                  'option-btn--B': optionLabels[index] === 'B',
                  'option-btn--C': optionLabels[index] === 'C',
                  'option-btn--D': optionLabels[index] === 'D'
                }
              ]"
              @click="selectOption(optionLabels[index])"
            >
              <!-- 选项标签 -->
              <span class="option-label">{{ optionLabels[index] }}</span>
              <!-- 选项文字 -->
              <span class="option-text">{{ option }}</span>
              <!-- 选中时的对勾图标 -->
              <span class="option-check">✓</span>
            </button>
          </div>
        </div>
      </transition>
      
      <!-- ============================
           导航按钮区域
           ============================ -->
      
      <div class="navigation-area">
        <!-- 上一题按钮 -->
        <button 
          :class="[
            'nav-btn',
            'nav-btn--prev',
            { 'nav-btn--disabled': currentIndex === 0 }
          ]"
          :disabled="currentIndex === 0"
          @click="prevQuestion"
        >
          <span class="nav-icon">←</span>
          <span>上一题</span>
        </button>
        
        <!-- 
          中间区域：根据是否答完所有题显示不同内容
        -->
        
        <!-- 下一题/完成按钮 -->
        <button 
          v-if="currentIndex < totalQuestions - 1"
          :class="[
            'nav-btn',
            'nav-btn--next',
            { 'nav-btn--disabled': !answers[currentIndex] }
          ]"
          :disabled="!answers[currentIndex]"
          @click="nextQuestion"
        >
          <span>下一题</span>
          <span class="nav-icon">→</span>
        </button>
        
        <!-- 
          查看结果按钮
          当答完所有题时显示
        -->
        <button 
          v-else
          :class="[
            'nav-btn',
            'nav-btn--finish',
            { 'nav-btn--disabled': !isAllAnswered }
          ]"
          :disabled="!isAllAnswered"
          @click="showResult"
        >
          <span>查看结果</span>
          <span class="nav-icon">🌟</span>
        </button>
      </div>
      
      <!-- ============================
           完成提示（答完所有题时显示）
           ============================ -->
      
      <transition name="fade">
        <div 
          v-if="isAllAnswered && currentIndex === totalQuestions - 1"
          class="complete-tip"
        >
          <span class="tip-icon">✨</span>
          <span>太棒了！你已完成所有题目</span>
        </div>
      </transition>
      
    </div>
    
    <!-- ============================
         几何装饰元素
         延续纪念碑谷风格
         ============================ -->
    
    <!-- 装饰圆形 -->
    <div class="deco-circle deco-circle--quiz1"></div>
    <div class="deco-circle deco-circle--quiz2"></div>
    
    <!-- 装饰三角形 -->
    <div class="deco-triangle deco-triangle--quiz1"></div>
    
    <!-- 装饰菱形 -->
    <div class="deco-diamond deco-diamond--quiz1"></div>
    
  </div>
  
</template>

<script setup>
/**
 * Quiz.vue - 答题测试页面逻辑
 * 
 * 使用 Vue 3 Composition API
 * 主要功能：
 * 1. 显示当前题目和选项
 * 2. 记录用户答案
 * 3. 切换上一题/下一题
 * 4. 显示答题进度
 * 5. 完成答题后跳转结果页
 */

import { ref, computed, watch } from 'vue'

// ============================
// Props 定义
// ============================

/**
 * 从父组件接收的参数
 * type - 测试类型（运势/爱情/学业/事业）
 */
const props = defineProps({
  type: {
    type: String,
    required: true,
    // 默认值设置为运势测试
    default: '运势'
  }
})

// ============================
// Emits 定义
// ============================

/**
 * 定义可以触发的事件
 * go-result - 完成答题后跳转到结果页
 */
const emit = defineEmits(['go-back', 'go-result'])

// ============================
// 导入数据
// ============================

// 导入题库数据和映射
import { 
  questionsMap, 
  testTypeNames, 
  getQuestionCount 
} from '../data/questions.js'

// ============================
// 响应式状态
// ============================

/**
 * currentIndex - 当前题目索引
 * 从0开始，范围 0 到 (题目数量-1)
 */
const currentIndex = ref(0)

/**
 * answers - 用户答案数组
 * 索引对应题目索引，值是选择的选项字母 'A'/'B'/'C'/'D'
 * 例如：answers[0] = 'A' 表示第1题选了A选项
 */
const answers = ref([])

/**
 * 选项标签数组
 * 用于显示 A/B/C/D
 */
const optionLabels = ['A', 'B', 'C', 'D']

// ============================
// 计算属性
// ============================

/**
 * questions - 当前测试类型的题目数组
 */
const questions = computed(() => {
  return questionsMap[props.type] || questionsMap['运势']
})

/**
 * currentQuestion - 当前题目对象
 */
const currentQuestion = computed(() => {
  return questions.value[currentIndex.value]
})

/**
 * totalQuestions - 总题目数量
 */
const totalQuestions = computed(() => {
  return questions.value.length
})

/**
 * progressPercent - 进度百分比
 * 用于进度条的宽度计算
 */
const progressPercent = computed(() => {
  return ((currentIndex.value + 1) / totalQuestions.value) * 100
})

/**
 * testTypeName - 测试类型的中文名称
 */
const testTypeName = computed(() => {
  return testTypeNames[props.type] || '测试'
})

/**
 * currentIcon - 根据测试类型返回对应图标
 */
const currentIcon = computed(() => {
  const icons = {
    '运势': '🌟',
    '爱情': '💕',
    '学业': '📚',
    '事业': '💼'
  }
  return icons[props.type] || '⭐'
})

/**
 * isAllAnswered - 是否已回答所有题目
 */
const isAllAnswered = computed(() => {
  // 检查是否每题都有答案
  return answers.value.length === totalQuestions.value &&
         answers.value.every(a => a !== undefined && a !== null)
})

// ============================
// 方法
// ============================

/**
 * selectOption - 选择某个选项
 * @param {string} optionLabel - 选项标签 'A'/'B'/'C'/'D'
 */
const selectOption = (optionLabel) => {
  // 将答案存入数组对应位置
  // 数组会自动扩展到 currentIndex + 1 的长度
  answers.value[currentIndex.value] = optionLabel
}

/**
 * prevQuestion - 上一题
 */
const prevQuestion = () => {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
}

/**
 * nextQuestion - 下一题
 */
const nextQuestion = () => {
  if (currentIndex.value < totalQuestions.value - 1) {
    currentIndex.value++
  }
}

/**
 * showResult - 显示结果
 * 触发 go-result 事件，传递用户答案
 */
const showResult = () => {
  if (isAllAnswered.value) {
    // 计算总分数
    const totalScore = calculateTotalScore()
    
    // 触发事件，传递必要数据
    emit('go-result', {
      type: props.type,
      answers: answers.value,
      score: totalScore,
      questions: questions.value
    })
  }
}

/**
 * calculateTotalScore - 计算总分数
 * @returns {number} 总分数
 */
const calculateTotalScore = () => {
  let total = 0
  
  // 遍历每道题，计算分数
  answers.value.forEach((answer, index) => {
    if (answer && questions.value[index]) {
      // 获取当前题的分数映射
      const scores = questions.value[index].scores
      // 累加选择的选项对应的分数
      total += scores[answer] || 0
    }
  })
  
  return total
}

/**
 * handleBack - 返回上一页
 */
const handleBack = () => {
  emit('go-back')
}

// ============================
// 监听器
// ============================

/**
 * 当测试类型改变时，重置答题状态
 */
watch(() => props.type, () => {
  currentIndex.value = 0
  answers.value = []
})

// ============================
// 生命周期钩子
// ============================

/**
 * onMounted - 组件挂载后初始化
 * 确保答案数组长度与题目数量一致
 */
import { onMounted } from 'vue'

onMounted(() => {
  // 初始化答案数组，每个元素为 undefined
  answers.value = new Array(totalQuestions.value).fill(undefined)
})

</script>

<style scoped>
/* ============================
   Quiz.vue 样式
   延续纪念碑谷深色风格
   ============================ */

/* 页面容器 */
.quiz-page {
  /* 全屏布局 */
  width: 100%;
  min-height: 100vh;
  /* 相对定位，作为装饰元素的参考 */
  position: relative;
  /* 允许内容滚动 */
  overflow-y: auto;
  /* 顶部内边距，避免内容被遮挡 */
  padding-top: 20px;
}

/* 内容容器 */
.quiz-content {
  /* 最大宽度约束 */
  max-width: 500px;
  /* 水平居中 */
  margin: 0 auto;
  /* 内边距 */
  padding: 20px;
  /* 相对定位 */
  position: relative;
  z-index: 1;
}

/* ============================
   返回按钮
   ============================ */

.back-btn {
  /* 透明背景 */
  background: transparent;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.3);
  /* 圆角 */
  border-radius: 20px;
  /* 文字颜色 */
  color: var(--text-light);
  /* 内边距 */
  padding: 8px 16px;
  /* 字体大小 */
  font-size: 14px;
  /* 鼠标样式 */
  cursor: pointer;
  /* 弹性布局 */
  display: flex;
  align-items: center;
  gap: 6px;
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 左边距 */
  margin-left: -10px;
}

.back-btn:hover {
  /* 悬停时边框颜色变亮 */
  border-color: var(--color-primary);
  /* 悬停时文字颜色变亮 */
  color: var(--text-white);
  /* 轻微放大 */
  transform: translateX(-2px);
}

/* ============================
   测试类型标题
   ============================ */

.quiz-title {
  /* 文字居中 */
  text-align: center;
  /* 字体大小 */
  font-size: 24px;
  /* 上边距 */
  margin-top: 30px;
  /* 下边距 */
  margin-bottom: 20px;
  /* 弹性布局，水平居中 */
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
}

.title-icon {
  /* 图标大小 */
  font-size: 28px;
}

.title-text {
  /* 渐变色文字 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-pink));
  /* 文字渐变效果 */
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* ============================
   进度条
   ============================ */

.progress-info {
  /* 居中显示 */
  text-align: center;
  /* 字体大小 */
  font-size: 14px;
  /* 颜色 */
  color: var(--text-light);
  /* 下边距 */
  margin-bottom: 10px;
}

.progress-current {
  /* 当前题号高亮 */
  color: var(--color-primary);
  /* 字体加粗 */
  font-weight: bold;
  /* 字号稍大 */
  font-size: 18px;
}

.progress-separator {
  /* 分隔符颜色 */
  color: var(--text-muted);
  /* 水平margin */
  margin: 0 5px;
}

.progress-total {
  /* 总题数 */
  color: var(--text-muted);
}

/* 进度条容器 */
.progress-bar {
  /* 高度 */
  height: 6px;
  /* 背景色 */
  background: rgba(255, 255, 255, 0.1);
  /* 圆角 */
  border-radius: 3px;
  /* 溢出隐藏 */
  overflow: hidden;
  /* 下边距 */
  margin-bottom: 30px;
}

/* 进度条填充 */
.progress-fill {
  /* 高度100% */
  height: 100%;
  /* 渐变背景 */
  background: linear-gradient(90deg, var(--color-primary), var(--color-pink));
  /* 过渡动画 */
  transition: width 0.5s ease;
  /* 圆角 */
  border-radius: 3px;
}

/* ============================
   题目卡片
   ============================ */

.question-container {
  /* 动画过渡效果 */
  transition: all 0.3s ease;
}

.question-card {
  /* 背景色 */
  background: rgba(255, 255, 255, 0.05);
  /* 圆角 */
  border-radius: 20px;
  /* 内边距 */
  padding: 25px;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.1);
  /* 阴影 */
  box-shadow: var(--shadow-soft);
  /* 下边距 */
  margin-bottom: 25px;
}

.question-number {
  /* 标签样式 */
  display: inline-block;
  /* 背景色 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
  /* 圆角 */
  border-radius: 10px;
  /* 内边距 */
  padding: 4px 12px;
  /* 字号 */
  font-size: 12px;
  /* 颜色 */
  color: white;
  /* 下方外边距 */
  margin-bottom: 15px;
}

.question-text {
  /* 字体大小 */
  font-size: 18px;
  /* 行高 */
  line-height: 1.6;
  /* 颜色 */
  color: var(--text-white);
  /* 文字居中 */
  text-align: center;
}

/* ============================
   选项按钮
   ============================ */

.options-container {
  /* 弹性布局，垂直排列 */
  display: flex;
  flex-direction: column;
  /* 元素之间的间距 */
  gap: 12px;
}

.option-btn {
  /* 弹性布局 */
  display: flex;
  align-items: center;
  /* 背景色 */
  background: rgba(255, 255, 255, 0.05);
  /* 边框 */
  border: 2px solid rgba(255, 255, 255, 0.15);
  /* 圆角 */
  border-radius: 16px;
  /* 内边距 */
  padding: 15px 20px;
  /* 文字颜色 */
  color: var(--text-light);
  /* 字体大小 */
  font-size: 15px;
  /* 文本对齐 */
  text-align: left;
  /* 鼠标样式 */
  cursor: pointer;
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 相对定位 */
  position: relative;
  /* 溢出隐藏 */
  overflow: hidden;
}

.option-btn:hover {
  /* 悬停时边框颜色变亮 */
  border-color: rgba(255, 255, 255, 0.4);
  /* 背景变亮 */
  background: rgba(255, 255, 255, 0.1);
  /* 轻微放大 */
  transform: scale(1.02);
}

/* 选项标签（A/B/C/D） */
.option-label {
  /* 固定宽度 */
  width: 28px;
  /* 固定高度 */
  height: 28px;
  /* 圆形 */
  border-radius: 50%;
  /* 背景色 */
  background: rgba(255, 255, 255, 0.1);
  /* 居中显示 */
  display: flex;
  align-items: center;
  justify-content: center;
  /* 字号 */
  font-size: 14px;
  /* 加粗 */
  font-weight: bold;
  /* 右外边距 */
  margin-right: 12px;
  /* 过渡效果 */
  transition: all 0.3s ease;
}

/* 选项文字 */
.option-text {
  /* 弹性填充 */
  flex: 1;
  /* 行高 */
  line-height: 1.5;
}

/* 选中对勾图标（默认隐藏） */
.option-check {
  /* 绝对定位到右边 */
  position: absolute;
  right: 15px;
  /* 默认透明度为0 */
  opacity: 0;
  /* 过渡效果 */
  transition: opacity 0.3s ease;
  /* 绿色 */
  color: #4ade80;
  /* 字号 */
  font-size: 18px;
}

/* 不同选项的颜色 */
.option-btn--A .option-label {
  background: rgba(255, 138, 128, 0.3);
  color: #ff8a80;
}

.option-btn--B .option-label {
  background: rgba(165, 214, 167, 0.3);
  color: #a5d6a7;
}

.option-btn--C .option-label {
  background: rgba(255, 213, 79, 0.3);
  color: #ffd54f;
}

.option-btn--D .option-label {
  background: rgba(129, 212, 250, 0.3);
  color: #81d4fa;
}

/* 选中状态的样式 */
.option-btn--selected {
  /* 边框变亮 */
  border-color: var(--color-primary);
  /* 背景变亮 */
  background: rgba(124, 92, 191, 0.2);
  /* 文字变白 */
  color: var(--text-white);
}

/* 选中时显示对勾 */
.option-btn--selected .option-check {
  opacity: 1;
}

/* 选中时标签样式 */
.option-btn--selected .option-label {
  /* 白色背景 */
  background: white;
  /* 深色文字 */
  color: var(--color-primary);
}

/* ============================
   导航按钮
   ============================ */

.navigation-area {
  /* 弹性布局，两端对齐 */
  display: flex;
  justify-content: space-between;
  /* 上边距 */
  margin-top: 30px;
  /* 元素之间的间距 */
  gap: 15px;
}

.nav-btn {
  /* 渐变背景 */
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
  /* 透明边框 */
  border: none;
  /* 圆角 */
  border-radius: 25px;
  /* 内边距 */
  padding: 14px 25px;
  /* 文字颜色 */
  color: white;
  /* 字号 */
  font-size: 15px;
  /* 粗体 */
  font-weight: bold;
  /* 鼠标样式 */
  cursor: pointer;
  /* 弹性布局 */
  display: flex;
  align-items: center;
  gap: 8px;
  /* 过渡效果 */
  transition: all 0.3s ease;
  /* 阴影 */
  box-shadow: 0 4px 15px rgba(124, 92, 191, 0.4);
}

.nav-btn:hover:not(.nav-btn--disabled) {
  /* 悬停时放大 */
  transform: scale(1.05);
  /* 阴影加深 */
  box-shadow: 0 6px 20px rgba(124, 92, 191, 0.6);
}

/* 上一题按钮特殊样式 */
.nav-btn--prev {
  /* 透明背景 */
  background: transparent;
  /* 边框 */
  border: 1px solid rgba(255, 255, 255, 0.3);
  /* 阴影清除 */
  box-shadow: none;
}

.nav-btn--prev:hover:not(.nav-btn--disabled) {
  /* 边框变亮 */
  border-color: var(--color-primary);
  /* 背景变亮 */
  background: rgba(124, 92, 191, 0.2);
}

/* 完成按钮特殊样式 */
.nav-btn--finish {
  /* 金色渐变 */
  background: linear-gradient(135deg, var(--color-accent), #f59e0b);
  /* 阴影 */
  box-shadow: 0 4px 15px rgba(244, 162, 97, 0.4);
}

.nav-btn--finish:hover:not(.nav-btn--disabled) {
  /* 阴影加深 */
  box-shadow: 0 6px 20px rgba(244, 162, 97, 0.6);
}

/* 禁用状态的按钮 */
.nav-btn--disabled {
  /* 降低透明度 */
  opacity: 0.4;
  /* 禁用鼠标事件 */
  cursor: not-allowed;
  /* 移除悬停效果 */
  transform: none !important;
}

/* 导航图标 */
.nav-icon {
  /* 字号 */
  font-size: 16px;
}

/* ============================
   完成提示
   ============================ */

.complete-tip {
  /* 居中显示 */
  text-align: center;
  /* 上边距 */
  margin-top: 20px;
  /* 内边距 */
  padding: 12px;
  /* 背景 */
  background: rgba(74, 222, 128, 0.1);
  /* 边框 */
  border: 1px solid rgba(74, 222, 128, 0.3);
  /* 圆角 */
  border-radius: 12px;
  /* 文字颜色 */
  color: #4ade80;
  /* 字号 */
  font-size: 14px;
  /* 弹性布局 */
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.tip-icon {
  /* 晃动动画 */
  animation: bounce 1s infinite;
}

/* ============================
   装饰元素
   ============================ */

/* 装饰圆形1 */
.deco-circle--quiz1 {
  top: 10%;
  right: -50px;
  width: 120px;
  height: 120px;
  opacity: 0.1;
}

/* 装饰圆形2 */
.deco-circle--quiz2 {
  bottom: 15%;
  left: -30px;
  width: 80px;
  height: 80px;
  opacity: 0.08;
}

/* 装饰三角形 */
.deco-triangle--quiz1 {
  bottom: 20%;
  right: 5%;
  opacity: 0.15;
}

/* 装饰菱形 */
.deco-diamond--quiz1 {
  top: 30%;
  left: -20px;
  width: 50px;
  height: 50px;
  opacity: 0.12;
}

/* ============================
   动画效果
   ============================ */

/* 淡入淡出动画 - 进入 */
.fade-slide-enter-active {
  transition: all 0.4s ease-out;
}

.fade-slide-enter-from {
  /* 从右边进入 */
  opacity: 0;
  transform: translateX(30px);
}

/* 淡入淡出动画 - 离开 */
.fade-slide-leave-active {
  transition: all 0.3s ease-in;
}

.fade-slide-leave-to {
  /* 向左边离开 */
  opacity: 0;
  transform: translateX(-30px);
}

/* 简单淡入淡出动画 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* 晃动动画 */
@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-5px);
  }
}

/* ============================
   响应式适配
   ============================ */

@media (max-width: 480px) {
  /* 小屏幕时调整字体大小 */
  .quiz-title {
    font-size: 20px;
  }
  
  .question-text {
    font-size: 16px;
  }
  
  .option-btn {
    padding: 12px 15px;
    font-size: 14px;
  }
  
  .nav-btn {
    padding: 12px 18px;
    font-size: 14px;
  }
  
  /* 导航按钮改为垂直堆叠 */
  .navigation-area {
    flex-direction: column;
  }
  
  .nav-btn {
    justify-content: center;
  }
}
</style>
