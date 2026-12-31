# awesome-tiny-apps

小而美轻量应用精选：收集大而重的项目被 Rust 等语言重构后的轻量替代，以及 Windows / Android 上内存占用小、体验好的小而美开源软件。

## 收录标准

- 开源优先，官方仓库可查
- 内存占用小、体积小，数字注明口径（实测 / 官方 / 评测）
- 有实际用户量和生态，不收冷门无人维护项目
- 每条注明：替代谁、平台、语言、星标（收录时）

## Rust 重构 / 轻量替代

| 原项目 | 替代项目 | 说明 |
|---|---|---|
| grep | [ripgrep](https://github.com/BurntSushi/ripgrep) | Rust 写的递归正则搜索，尊重 .gitignore，快且省内存（⭐71k+） |
| find | [fd](https://github.com/sharkdp/fd) | Rust 写的 find 替代，简单快速、并行遍历、尊重 .gitignore（⭐45,642，2026-12-28） |
| cd / autojump | [zoxide](https://github.com/ajeetdsouza/zoxide) | Rust 写的智能 cd，记住常用目录一键跳转，支持 PowerShell 等主流 shell（⭐41,316，2026-12-28） |
| du | [dust](https://github.com/bootandy/dust) | Rust 写的 du 替代，树状直观看磁盘占用大头（⭐12,897，2026-12-28） |

| Windows 桌面组件 | [WinRust](https://github.com/HuhDept/WinRust) | Rust 重写任务栏/文件管理器/搜索/任务管理器等桌面组件，Shell 内存约 46MB（项目测试口径）（⭐18,442，2026-12-28） |
| 资源管理器 | [RustyFiles](https://github.com/gelenmedya/rustyfiles) | Rust 资源管理器替代，全链路异步，10 万文件文件夹约 0.1 秒打开（作者数据口径）（⭐24,838，2026-12-28） |
| VS Code | [Winc](https://github.com/DEEIX-AI/Winc) | Rust 轻量代码编辑器，自研 CPUI，支持 LSP/Vim 模式，大文件优化（⭐7,605，2026-12-28） |
| Stardock Fences | [PecoFence](https://github.com/DayuanJiang/PecoFence) | Rust 桌面整理工具，带命令行可让 AI 助手管理桌面布局（⭐2,287，2026-12-28） |
| Blender（AI 场景） | [Sculta](https://github.com/wrong-nebula/sculta) | 给 AI/开发者调用的轻量 3D 建模引擎，命令行/MCP，原生版约 1.7MB（官方口径）（⭐40,818，2026-12-28） |

## Windows 小而美

### 网络

- [OpenNetMeter](https://github.com/Ashfaaq18/OpenNetMeter) — 按进程看网络流量占用的轻量监控（C#，⭐463）

### 终端 / SSH

- [Motty](https://github.com/t8y2/motty) — SSH/SFTP/端口转发/VNC/RDP 一体的原生客户端，Go 编写、无 WebView，便携版可用（⭐5,788，2026-12-28）

- [Netcatty](https://github.com/binaricat/Netcatty) — Electron SSH 工作区，双栏 SFTP/会话恢复/插件，功能全但运行时较重（⭐8,325，2026-12-31）
- [Pebrel](https://github.com/Kuddev/pebrel) — Rust + GPUI GPU 加速终端，SSH/SFTP + AI CLI 工作区，Win 安装包约 35MB（⭐4,227，2026-12-31）

### 文件 / 系统

- [Arke](https://github.com/Koimsurai/Arke) — Rust + GPUI 的 Windows 文件管理器，GPU 渲染、单个小 exe；实测约 153MB（对比资源管理器约 379MB，本机实测口径）（⭐29,299，2026-12-28）
- [Argus](https://github.com/Ray-lea/Argus) — Rust + GPUI 的 Windows 任务管理器，含历史曲线/温度功耗/SMART；实测约 146MB（本机实测口径）（⭐40,755，2026-12-28）

### 邮箱

- [MailX](https://github.com/GuqierMcl/MailX) — Rust + Tauri 本地优先邮件客户端，聚合多邮箱、本地存储无遥测，安装包 15–18MB、后台约 10MB（作者实测口径）（⭐969，2026-12-28）

### 效率

- [QuickLook](https://github.com/QL-Win/QuickLook) — macOS 式空格预览文件（C#，⭐26,525，2026-12-28）

### 音频

- [EarTrumpet](https://github.com/File-New-Project/EarTrumpet) — 按应用调音量，替代原生音量合成器（C#，⭐11,796，2026-12-28）

- [Smooth](https://github.com/fursonek/smooth) — Rust Win11 任务栏/开始菜单/Alt+Tab 替代，悬浮玻璃岛；2026-12-24 新项目，Alt+Tab 尚有已知问题（⭐13,688，2026-12-31）
- [Win顺](https://github.com/LingCore/WinShun) — C++ 全局搜索 + 截图（⭐2,810，2026-12-31）
- [Snow Shot](https://github.com/mg-chao/snow-shot) — C++/Rust 免费开源截图，滚动长截图/离线 OCR/贴图/录屏（⭐9,773，2026-12-31）
- [STranslate](https://github.com/STranslate/STranslate) — C# 划词翻译 + OCR，即用即走（⭐9,061，2026-12-31）
- [Catime](https://github.com/vladelaina/Catime) — C 时间管理/番茄钟（⭐5,086，2026-12-31）
- [Magpie](https://github.com/yetone/magpie) — Go AI 供应商管理（⭐53,897，2026-12-31）

## Android 小而美

- [Obtainium](https://github.com/ImranR98/Obtainium) — 直接从源头获取应用更新（Dart/Flutter，⭐23,190，2026-12-28）
- [Aegis](https://github.com/beemdevelopment/Aegis) — 开源 2FA 验证器，替代 Google Authenticator（Java，⭐13,957，2026-12-28）
- [NewPipe](https://github.com/TeamNewPipe/NewPipe) — YouTube 轻量前端，官方自述轻量口径（Java，⭐41,678，2026-12-28）

## 贡献

欢迎提 Issue / PR 推荐项目，请附官方链接、内存占用口径和实际使用感受。

> 最后更新：2026-12-31，已收录 27 个项目。
