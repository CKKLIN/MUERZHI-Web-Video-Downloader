# 🎬 MUERZHI 网页视频管理下载器 (MUERZHI Web Video Downloader)

<p align="center">
  <img src="icon/128.png" width="100" height="100" alt="MUERZHI Logo" />
</p>

<p align="center">
  <b>一款纯本地运行、深度解密、全能嗅探的 Chromium 网页视频管理与下载扩展</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Manifest-V3-brightgreen.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Version-4.0.4-blue.svg" alt="Version 4.0.4" />
  <img src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge%20%7C%20Chromium-orange.svg" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License" />
</p>

---

## 📖 项目简介

**MUERZHI 网页视频管理下载器** 是一款基于 Chrome Extension Manifest V3 架构开发的现代化网页视频嗅探与离线下载工具。

针对原版扩展存在的“频繁跳转外部网站、非公开服务器依赖、离线不可用、嗅探文件名单一为 `index`”等痛点，本项目进行了**彻底的架构重构与体验优化**：
- **全面移除对外网域名的跳转依赖**，下载、录制、解密与合并逻辑全部在**扩展内置本地任务中心**中高速运行；
- **智能同步网页 `<title>`**，告别冷冰冰的 URL 碎片名称，实现所见即所得的文件命名。

---

## ✨ 核心特性

### 1. ⚡ 纯本地化离线运行（告别外网中转）
- 原版在点击下载或录制时会强制在新标签页打开外部网站。
- 本项目重构了核心交互流，下载与录制全流程均在插件内置页面（`task.html`）中本地执行。
- **保护隐私安全**，无外部网络依赖，即使在无外网或局域网环境下依然能畅快下载。

### 2. 🏷️ 智能标题识别（所见即所得）
- 嗅探到媒体资源时，直接获取并同步当前标签页的真实网页标题（`<title>`）。
- 告别传统嗅探插件普遍存在的 `index.m3u8`、`720p.mp4`、`playlist` 等无意义命名，下载保存时自动以视频真实标题命名。

### 3. 🎯 全协议与全格式深度嗅探
- **HLS 流媒体**：支持 `.m3u8` 索引解析与 TS 分片抓取；
- **DASH 流媒体**：支持 `.mpd` 描述文件解析与音视频分离流合成；
- **常见媒体文件**：支持 MP4、WebM、FLV、M4A、MP3、OGG 等常见音视频文件的网络请求拦截与 DOM 动态捕获；
- **跨域与防盗链破除**：通过 DNR（Declarative Net Request）机制动态伪装请求头（Referer / Origin），完美绕过防盗链限制。

### 4. 🔐 硬件级客户端解密与并发下载
- 内置 Web Worker 独立工作线程，在后台流畅执行切片并发下载与进度计算；
- 搭载 Web Crypto API，原生支持标准 **AES-128-CBC** 流媒体硬件级并行解密；
- 具备断点续传重试与切片完整性校验能力，保障大文件下载不中断。

### 5. 🎥 动态 MSE 与直播流实时录制
- 面对无法直接抓取分片或深度混淆的视频流，支持录制模式（MSE/Canvas/MediaStream）；
- 录制过程中实时捕获音视频数据，完成后在本地一键合成高质量 MP4 文件保存。

### 6. 🎨 现代感十足的双色界面
- 基于 TailwindCSS 与 DaisyUI 精心打磨侧边栏与独立工作台；
- 自适应深色（Dark Mode）与浅色（Light Mode）模式；
- 提供动态下载速率、剩余时间预测、分片下载状态矩阵图、文件名即时双击修改等细节交互。

---

## 🛠️ 技术架构

```mermaid
flowchart TD
    A[用户浏览网页] -->|网络请求 / DOM 变化| B[background.js 服务工作线程]
    B -->|DNR 规则改写 Referer / Origin| C[突破防盗链与 CORS]
    B -->|传递媒体数据与真实 Tab 标题| D[offscreen.html 后台媒体解析]
    D -->|生成结构化媒体列表| E[panel.html 侧边栏工作台]
    E -->|点击下载 / 录制| F[task.html 本地任务页]
    F -->|多线程下载与 AES-128 解密| G[processor.js Web Worker 引擎]
    G -->|分片合并与封装| H[Chrome Downloads API 本地保存文件]
```

- **Manifest V3 架构**：`Service Worker (background.js)` + `Offscreen Document` + `Side Panel (panel.html)` + `Task Workbench (task.html)`。
- **核心多媒体库**：基于 Mediabunny v1.65.0 内核封装的流媒体解析与转码管线。
- **解密模块**：浏览器原生 Web Cryptography API（SubtleCrypto）。

---

## 🚀 安装与使用指南

### 方式一：开发者模式直接加载（推荐，即改即用）

1. 下载或克隆本仓库到本地目录：
   ```bash
   git clone git@gitee.com:ckklin/MUERZHI-Web-Video-Downloader.git
   # 或者
   git clone git@github.com:ckklin/MUERZHI-Web-Video-Downloader.git
   ```
2. 打开 Chromium 内核浏览器（如 **Google Chrome**、**Microsoft Edge**、**Brave**、**360极速浏览器** 等）；
3. 在地址栏输入并访问扩展管理页：
   - Chrome：`chrome://extensions/`
   - Edge：`edge://extensions/`
4. 开启页面右上角的 **「开发者模式」** 开关；
5. 点击左上角的 **「加载已解压的扩展程序」**；
6. 选择本仓库的根目录文件夹，点击「选择文件夹」即可完成安装！

> 💡 **提示**：如果修改了代码或更新了文件，只需回到扩展管理页点击卡片右下角的 **「刷新 🔄」** 按钮即可立即生效。

---

## 📂 项目结构

```text
├── manifest.json              # 扩展配置文件（Manifest V3 核心声明）
├── background.js              # 后台 Service Worker（请求监听、DNR规则、生命周期管理）
├── offscreen.html             # Offscreen 离屏文档（DOM/媒体解析上下文）
├── panel.html                 # 侧边栏主界面入口
├── task.html                  # 【新增】本地化独立任务中心（下载与录制工作台）
├── processor.js               # Web Worker 核心处理引擎（切片并发抓取、AES解密、转码）
├── assets/                    # 侧边栏面板打包资源与样式
│   └── panel-AOj1DKni.css
├── chunks/                    # 模块化逻辑 Chunks
│   ├── offscreen-DTNnqdw_.js  # 离屏媒体实例维护与标题输出逻辑
│   ├── panel-CAo18eyK.js      # 侧边栏 UI 响应式渲染与历史记录管理
│   └── utils-CdMB4gUZ.js      # 工具函数库（DNR规则构造、本地页面调度路由）
├── content-scripts/           # 页面内容注入脚本
│   ├── bridge.js              # 主页面与扩展消息桥接
│   ├── hook.js                # 页面级网络请求底层 Hook
│   ├── task.js                # 任务页 UI 渲染与 Worker 线程驱动
│   └── task.css               # 任务页 DaisyUI 样式表
├── icon/                      # 扩展多尺寸专属图标集合
│   ├── 16.png
│   ├── 32.png
│   ├── 48.png
│   ├── 96.png
│   ├── 128.png
│   └── logo.ico
└── _locales/                  # 国际化语言包（中文简体、繁体、英语等）
```

---

## ⚠️ 免责声明

1. 本项目仅供学习、技术研究与个人备份合法授权音视频之用途；
2. 请遵守当地法律法规及所访问网站的服务条款与版权政策，严禁用于任何非法侵权、商业牟利等行为；
3. 因使用本软件而导致的任何版权纠纷或法律责任，均由使用者自行承担，与开发者及开源项目无关。

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源协议，欢迎交流学习与改进！
