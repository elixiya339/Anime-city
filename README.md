# Anime-city

## 守望 · AI 安全态势感知

安全态势看板位于 [`security.html`](security.html)，全球流量地图位于 [`traffic-map.html`](traffic-map.html)。两者均为无需安装依赖的静态页面，可直接本地打开，也可由 GitHub Pages 发布。

### 使用方式

- **本地使用：**下载仓库后打开页面；如浏览器限制本地文件功能，可在仓库目录启动静态文件服务（例如 `python -m http.server 8000`），再访问 `http://localhost:8000/security.html` 或 `http://localhost:8000/traffic-map.html`。
- **网页使用：**部署仓库到 GitHub Pages 后访问 `https://elixiya339.github.io/Anime-city/security.html` 和 `https://elixiya339.github.io/Anime-city/traffic-map.html`。
- **导入安全日志：**安全看板支持 JSON 事件数组（或 `{ "events": [...] }`）和 CSV。字段可使用 `title`/`event`、`type`/`category`、`source`/`src_ip`、`severity`/`level`、`time`/`timestamp`、`status`、`description`/`message`。
- **导入地图流量：**地图页接受 JSON 数组（或 `{ "flows": [...] }`），每条来源须含 `city`、`country`、`lon`、`lat`；可选 `count`、`severity` 和 `time`。示例：`[{"city":"东京","country":"日本","lon":139.69,"lat":35.68,"count":128,"severity":"medium","time":"刚刚"}]`。地图以北京为中心，将导入坐标连至中国中心点。
- **处置与备份：**安全事件状态在本地浏览器更新并可导出 JSON。地图流量数据仅在页面内存中使用，刷新后恢复演示数据。
- **大屏模式：**安全看板提供系统大屏显示；地图页支持动画暂停/播放。

### 隐私与能力边界

这是一个纯前端原型：安全事件保存在当前浏览器 `localStorage`；地图导入数据仅在页面内存中使用，页面不会上传数据。地图内置路径、流量计数与位置都是合成演示数据，不代表真实攻击或实时网络流量；真实数据需要由有授权的日志/流量平台提供并包含可信地理坐标。所谓“AI 辅助研判”目前是可解释的本地规则提示，不是云端大模型或经训练的检测模型。页面只分析用户导入的数据，不会扫描网络、连接来源 IP、自动阻断或执行响应操作。请仅处理你有权查看的日志；生产环境请接入经授权的数据管道、身份鉴权、审计和经过验证的检测能力。
