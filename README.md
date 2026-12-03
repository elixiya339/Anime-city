# Anime-city

## 守望 · AI 安全态势感知

打开 [`security.html`](security.html) 即可在浏览器中使用安全态势看板。它是一个无需安装依赖的静态页面，可直接本地打开，也可由 GitHub Pages 发布为网页。

### 使用方式

- **本地使用：**下载仓库后直接打开 `security.html`；如浏览器限制本地文件功能，可在仓库目录启动静态文件服务（例如 `python -m http.server 8000`），再访问 `http://localhost:8000/security.html`。
- **网页使用：**部署仓库到 GitHub Pages 后访问 `https://elixiya339.github.io/Anime-city/security.html`。
- **导入日志：**点击“导入日志”，支持 JSON 事件数组（或 `{ "events": [...] }`）和 CSV。字段可使用 `title`/`event`、`type`/`category`、`source`/`src_ip`、`severity`/`level`、`time`/`timestamp`、`status`、`description`/`message`。严重等级可用 `high`/`medium`/`low` 或“高”/“中”/“低”。
- **处置与备份：**事件状态可在详情中切换；点击“导出数据”下载 JSON。浏览器存储中的事件只保存在当前设备，可通过重新导入切换数据集。
- **大屏模式：**“系统大屏”尝试进入浏览器全屏，并适配桌面展示。

### 隐私与能力边界

这是一个纯前端态势展示原型：数据保存在当前浏览器 `localStorage`，不会上传到服务器；内置样例明确是模拟数据。所谓“AI 辅助研判”目前是可解释的本地规则提示，不是云端大模型或经过训练的检测模型。页面只分析用户导入的数据，不会扫描网络、连接来源 IP、自动阻断或执行响应操作。请仅处理你有权查看的日志；生产环境请接入经过授权的 SIEM/EDR 数据管道、身份鉴权、审计和真正验证过的检测能力。
