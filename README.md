# CoupleLink (情侣时光) - 前端项目

这是一个基于 React + Vite + Tailwind CSS 构建的情侣互动应用前端。

## ⚠️ 重要说明：演示模式

当前版本为**纯前端演示版**。
- **数据存储**：所有数据（聊天记录、动态、纪念日）目前仅保存在**当前浏览器的缓存（LocalStorage）**中。
- **局限性**：这意味着如果您在电脑 A 上发消息，电脑 B 是**看**不到的。
- **如何联网**：要实现“不同地点畅聊”，您需要对接一个真实的后端服务（如您原计划的 Java Spring Boot 或 Firebase/Supabase）。

## 快速开始 (Windows)

### 1. 环境准备
确保您的电脑已安装 Node.js (推荐 v18 或更高版本)。
下载地址：https://nodejs.org/

### 2. 安装依赖
在项目根目录下打开终端（PowerShell 或 CMD），运行：
```bash
npm install
```

### 3. 启动开发服务器 (本地测试)
```bash
npm run dev
```
打开浏览器访问显示的地址 (通常是 http://localhost:5173)。

### 4. 局域网访问 (同一 WiFi 下)
如果您和伴侣在同一个 WiFi 下，可以运行：
```bash
npm run dev -- --host
```
然后让伴侣输入您电脑的 IP 地址访问。

## 部署上线 (互联网访问)

要让你们在**不同地方**也能访问网站界面，推荐使用 Vercel 或 Netlify 进行免费托管：

1. 将代码上传到 GitHub。
2. 在 Vercel/Netlify 上导入项目。
3. 获得一个公开的网址（如 https://couple-link.vercel.app）。

**再次提醒**：即使部署上线，由于没有连接真实后端数据库，**数据仍然无法跨设备同步**。您需要开发后端 API 并替换 `src/services/mockApi.ts` 中的逻辑。
