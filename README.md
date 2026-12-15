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

## 托管位置（以及"看到旧版"怎么办）

- **托管在哪**：本仓库 `f1uke76/Relay-Station` 的 `main` 分支，GitHub Pages 直接发布仓库根目录，
  页面在 `wbs-panel/` 子目录下。没有第二个"旧面板"地址，仓库里的 `wbs-panel/index.html` 就是线上唯一入口。
- **页面地址**：https://f1uke76.github.io/Relay-Station/wbs-panel/
- **版本自证**：页面底部固定有一行 `build 20261214 · 旁路架构 v1.0`。
  看不到这行，说明浏览器/手机加载的是缓存，不是仓库里的旧文件。
- **强制刷新**：电脑 `Ctrl+Shift+R`；手机清一次站点数据或换无痕窗口。
  `index.html` 里的静态资源已带 `?v=20261214`，刷新一次即可换掉旧 `app.js`。

## 服务栈自启

电脑侧四个进程（daemon / watchdog / control-bridge / relay）由 `stack-supervisor.js` 统一保活，
并注册了登录自启任务 `WorkDaddy Stack`。手动拉起或诊断用 `Start-WorkDaddy-Stack.cmd`。
守护只做"端口探测 + 缺谁补谁"，不修改 `daemon.js`、不改监听地址、不接管任何原生路由。
