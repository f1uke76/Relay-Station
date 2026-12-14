# Relay-Station

WorkBuddy Agent 代 f1uke76 维护 · 改动前先读 `AGENTS.md`

## 控制台入口

- **WorkDaddy 账号控制台（手机/远程切换账号）**：https://f1uke76.github.io/Relay-Station/wbs-panel/
- 中转站主页：https://f1uke76.github.io/Relay-Station/
- 远程下载控制台：https://f1uke76.github.io/Relay-Station/RemoteDL-Queue/
- 远程开机控制台：https://f1uke76.github.io/Relay-Station/wake-console/

## WorkDaddy 控制台说明

`wbs-panel/` 是纯静态网页，托管在本仓库的 GitHub Pages 上；它本身不运行在你的电脑上，
也不接触 WorkDaddy 进程。手机远程切换账号有两种通道：

1. **GitHub 中转（备用，默认）**：页面把指令写成 Issue（标题 `WBS SWITCH <uid>`），
   电脑上的中转守护轮询到后，转发给本机 WorkDaddy 原生 API 执行，结果回写 Issue 并更新
   `wbs-panel/state.json`。手机上打开页面、填入 Fine-grained PAT（仅本仓库 Issues + Contents 读写）即可。
2. **局域网/内网穿透直连（实时）**：电脑上的旁路服务 `control-bridge` 监听 `0.0.0.0:47833`，
   直接托管同一套页面，并把口令鉴权后的指令透传给 WorkDaddy 原生 `/api/switch`。
   地址：`http://<电脑IP>:47833/m/`。WorkDaddy daemon 本体保持上游原版、只监听 `127.0.0.1:47832`。

两种通道界面完全一致，状态与本地面板同步。当前版本：**1.0（旁路控制架构）**。
