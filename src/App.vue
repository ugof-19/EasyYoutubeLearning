<template>
  <div id="app">
    <!-- 页面头部 -->
    <header class="header">
      <div class="header-content">
        <div class="logo-section">
          <img src="./assets/logo.svg" alt="Logo" class="logo" />
          <h1 class="project-title">EasyYoutubeLearning</h1>
        </div>
      </div>
    </header>

    <!-- 主要内容区域 -->
    <main class="main-content">
      <div class="content-container">
        <div class="welcome-section">
          <h2 class="welcome-title">YouTube 视频助手</h2>
          <p class="welcome-subtitle">输入 YouTube 视频链接，快速解析视频内容</p>
        </div>

        <div class="input-section">
          <div class="input-container">
            <input
              type="text"
              v-model="videoUrl"
              placeholder="请输入 YouTube 视频链接..."
              class="video-input"
            />
            <button @click="handleParse" class="parse-button" :disabled="!videoUrl.trim()">
              <span class="button-icon">🔍</span>
              解析视频
            </button>
          </div>
        </div>

        <!-- 解析结果显示区域 -->
        <div v-if="isProcessing" class="result-section">
          <div class="loading-spinner">
            <div class="spinner"></div>
            <p>正在解析视频内容...</p>
          </div>
        </div>

        <div v-else-if="parseResult" class="result-section">
          <div class="result-card">
            <h3>解析结果</h3>
            <p>{{ parseResult }}</p>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

// 响应式数据
const videoUrl = ref('')
const isProcessing = ref(false)
const parseResult = ref('')

// 处理解析按钮点击事件
const handleParse = async () => {
  if (!videoUrl.value.trim()) {
    alert('请输入 YouTube 视频链接！')
    return
  }

  // 简单的 YouTube URL 验证
  const youtubeRegex = /^(https?:\/\/)?(www\.)?(youtube\.com|youtu\.be)\/.+/
  if (!youtubeRegex.test(videoUrl.value)) {
    alert('请输入有效的 YouTube 视频链接！')
    return
  }

  isProcessing.value = true
  parseResult.value = ''

  try {
    // 新增：用 Axios 发送 POST 请求到后端
    // const response = await axios.post('http://localhost:8080/api/parse-video', {
    const response = await axios.post('https://9d80abc502d5.ngrok-free.app/api/parse-video', {
      //const response = await axios.post('https://easyyoutube.loca.lt/api/parse-video', {
      url: videoUrl.value,
    })

    // 检查响应
    if (response.data.success) {
      parseResult.value = `结果：${response.data.message}`
    } else {
      parseResult.value = `后端响应错误：${response.data.error}`
    }
  } catch (error) {
    // 网络/服务器错误
    parseResult.value = `连接失败：${error.message}（检查后端是否运行在 8080 端口？）`
    console.error('API 调用错误：', error) // 浏览器控制台打印调试
  } finally {
    isProcessing.value = false
  }
}
</script>

<style scoped>
/* 全局重置和基础样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  width: 100vw;
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
  width: 100vw;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  display: flex;
  flex-direction: column;
}

/* 头部样式 */
.header {
  padding: 15px 20px 15px 10px; /* 左小边距，贴左上角 */
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  width: 100%;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 1000;
  box-sizing: border-box;
}

.header-content {
  width: 100%; /* 满宽左对齐 */
}

.logo-section {
  display: flex;
  align-items: center;
  justify-content: flex-start; /* 从左开始 */
  gap: 12px;
}

.logo {
  width: clamp(24px, 3vw, 40px);
  height: clamp(24px, 3vw, 40px);
  filter: brightness(0) invert(1);
}

.project-title {
  color: white;
  font-size: clamp(1.2rem, 2.5vw, 1.8rem); /* 你的标题大小修改 */
  font-weight: 600;
  margin: 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
  letter-spacing: -0.5px;
}

/* 主要内容区域 */
.main-content {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: calc(100vh - 60px);
  padding: 60px 20px 20px;
  width: 100%;
  margin-top: 0;
}

.content-container {
  width: 95%;
  text-align: center;
  max-width: 1200px;
}

/* 欢迎区域 */
.welcome-section {
  margin-bottom: clamp(30px, 6vw, 70px);
}

.welcome-title {
  color: white;
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 600;
  margin-bottom: clamp(10px, 2vw, 20px);
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.welcome-subtitle {
  color: rgba(255, 255, 255, 0.9);
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  font-weight: 300;
  line-height: 1.6;
  max-width: 800px;
  margin: 0 auto;
}

/* 输入区域 */
.input-section {
  margin-bottom: clamp(30px, 5vw, 60px);
}

.input-container {
  display: flex;
  gap: clamp(10px, 2vw, 20px);
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.95);
  padding: clamp(6px, 1vw, 12px);
  border-radius: 50px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
}

.video-input {
  flex: 1;
  padding: clamp(12px, 2vw, 20px) clamp(15px, 3vw, 30px);
  border: none;
  border-radius: 40px;
  font-size: clamp(14px, 2vw, 18px);
  background: transparent;
  outline: none;
  color: #333;
}

.video-input::placeholder {
  color: #999;
}

.parse-button {
  padding: clamp(12px, 2vw, 20px) clamp(20px, 3vw, 35px);
  background: linear-gradient(135deg, #ff6b6b, #ee5a24);
  color: white;
  border: none;
  border-radius: 40px;
  font-size: clamp(14px, 2vw, 18px);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
  box-shadow: 0 4px 15px rgba(238, 90, 36, 0.4);
}

.parse-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(238, 90, 36, 0.6);
}

.parse-button:disabled {
  background: #ccc;
  cursor: not-allowed;
  box-shadow: none;
}

.button-icon {
  font-size: 18px;
}

/* 结果区域 */
.result-section {
  margin-top: 40px;
}

.loading-spinner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  color: white;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-top: 4px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.result-card {
  background: rgba(255, 255, 255, 0.95);
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
  text-align: left;
  max-width: 800px;
  margin: 0 auto;
}

.result-card h3 {
  color: #333;
  font-size: 1.5rem;
  margin-bottom: 15px;
  font-weight: 600;
}

.result-card p {
  color: #666;
  font-size: 1rem;
  line-height: 1.6;
  white-space: pre-line;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .header {
    padding: 12px 15px 12px 10px;
  }

  .logo-section {
    justify-content: center; /* 小屏居中 */
  }

  .main-content {
    padding: 50px 15px 15px;
  }

  .input-container {
    flex-direction: column;
    border-radius: clamp(15px, 3vw, 25px);
    max-width: none;
  }

  .video-input {
    border-radius: clamp(10px, 2vw, 20px);
  }

  .parse-button {
    border-radius: clamp(10px, 2vw, 20px);
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .input-container {
    border-radius: 15px;
  }

  .video-input {
    border-radius: 10px;
  }

  .parse-button {
    border-radius: 10px;
  }
}
</style>
