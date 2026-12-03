# ClawDesk · VulnClaw 本地网页伴侣

ClawDesk 是 Anime-city 仓库中的独立前端二次创作，提供本机 VulnClaw Web 服务的连接状态检查和本地 Web UI 快捷入口。它不修改、复制或重新分发 VulnClaw 的核心实现。

## 启动

1. 按 [VulnClaw 上游 README](https://github.com/Netw0rkNoob/VulnClaw/blob/main/README.md) 在本机安装并构建其 Web UI。
2. 在本机启动服务：`vulnclaw web`。建议保持默认 `127.0.0.1:7788` 回环绑定。
3. 用本地静态服务器提供这个目录：
   ```bash
   cd vulnclaw-console
   python -m http.server 8010 --bind 127.0.0.1
   ```
4. 在同一台电脑访问 `http://127.0.0.1:8010`，检查连接并打开 VulnClaw 自带界面。

也可直接打开 `index.html`；浏览器可能因跨源策略拒绝健康检查，但快捷入口仍可用。连接检查只对经过校验的 localhost 地址发起 `GET /api/health`，不提交目标、不执行工具调用、不读取 API 密钥。它不会做代理转发，也不应发布在 GitHub Pages 上用作远程控制桥。

## 能力边界

这是连接器/启动台，不是 VulnClaw Web UI 的替代品。扫描、任务审批、范围约束和报告等能力由本机安装的上游程序控制。此项目不添加自动侦察、漏洞利用、命令执行、绕过审批、权限提升或向公网暴露本地工具的功能。请只在明确授权的系统和隔离实验环境中使用上游工具，并保持其审批机制。

上游项目：[Netw0rkNoob/VulnClaw](https://github.com/Netw0rkNoob/VulnClaw)（MIT License）。本目录为独立原创界面；VulnClaw 名称及商标归其原作者所有。
