# 🌍 HelloAgents 智能旅行助手 - 演示版

基于 HelloAgents 框架构建的智能旅行规划助手的前端演示版本。

## 🎯 在线访问

**演示页面：** https://nbtianyige.github.io/trip-planner-demo/

**完整源代码：** https://github.com/nbtianyige/hello-agents-source

---

## ✨ 功能特点（演示版）

- ✅ 交互式旅行计划输入界面
- ✅ 目的地、天数、预算、偏好选择
- ✅ 模拟 AI 生成行程效果
- ✅ 响应式设计，支持移动端
- ⏳ 完整功能需配置后端（HelloAgents + 高德地图 API + LLM）

---

## 🔧 完整版本要求

要运行完整的旅行助手，你需要：

### 1. API Keys
| 服务 | 用途 | 获取方式 |
|------|------|---------|
| **高德地图 API** | 景点搜索、路线规划、天气 | https://console.amap.com/ |
| **LLM API** (OpenAI/DeepSeek) | AI 驱动的智能规划 | https://platform.openai.com/ |

### 2. 环境配置

```bash
# 后端
cd backend
pip install -r requirements.txt
cp .env.example .env
# 编辑.env 填入你的 API Key
uvicorn app.api.main:app --reload --port 8000

# 前端
cd frontend
npm install
npm run dev
```

### 3. 技术栈

- **Backend:** FastAPI + HelloAgents Framework
- **Frontend:** Vue 3 + TypeScript + Vite + Ant Design Vue
- **MCP:** amap-mcp-server (高德地图服务)
- **LLM:** OpenAI / DeepSeek / 其他兼容接口

---

## 📦 部署到 GitHub Pages

这个演示页面已经自动部署：

```bash
# 推送到 gh-pages 分支启用 GitHub Pages
git checkout -b gh-pages
git add .
git commit -m "Deploy demo"
git push origin gh-pages
```

然后在仓库 Settings → Pages 中启用。

---

## 🤝 来源

本项目源自 [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)  
Chapter 13: HelloAgents Trip Planner

---

**Created by QwenPaw AI Assistant** ✨
