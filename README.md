# Exlei Bucket

[![GitHub Actions CI Status](https://img.shields.io/github/actions/workflow/status/Exlei/Scoop-Bucket/ci.yml?style=flat-square&logo=github&label=Tests)](https://github.com/Exlei/Scoop-Bucket/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/Exlei/Scoop-Bucket.svg?style=flat-square)](./LICENSE)
[![Target Windows 10/11](https://img.shields.io/badge/Target-Windows%2010%2F11-0067B8.svg?style=flat-square)](https://www.microsoft.com/en-us/windows)
[![Manifest Count](https://img.shields.io/github/directory-file-count/Exlei/Scoop-Bucket/bucket?type=file&extension=json&style=flat-square&logo=JSON&label=Manifests)](https://github.com/Exlei/Scoop-Bucket/tree/master/bucket)

一个 [Scoop](https://scoop.sh/) 软件仓库（bucket），由 Exlei 维护。

## 使用方法

```powershell
# 添加本仓库
scoop bucket add exlei https://github.com/Exlei/Scoop-Bucket

# 安装软件
scoop install exlei/{软件包ID}
```
## 自动更新

本仓库使用 GitHub Actions 自动检查并更新软件版本，每天执行四次（UTC 00:00、06:00、12:00、18:00）。

更新由 `bin/update-bucket.ps1` 按清单逐个隔离执行：

- 某个清单检查或更新失败时，只还原并跳过该清单，其余清单照常更新、提交、推送（一个清单 = 一个事务）；
- 每次成功更新都单独提交并推送，流程后续被打断也不会丢掉已完成的更新；
- 被跳过的清单会写进 Actions 运行摘要，并滚动记录到仓库 issue「自动更新失败清单」，全部恢复正常后自动关闭。

## 包含的软件

| 软件 | 描述 | 数据目录 |
|------|------|---------|
| disktree | 基于 Rust + GPUI 的磁盘空间可视化工具，以树状图展示目录占用、标记可回收内容并安全删除（支持 x64/arm64）| - |
| QQ | QQ NT 版本，腾讯的一款聊天通讯工具 | `persist\QQ_Data` |
| 微信 | 微信，腾讯的一款聊天通讯工具 | `persist\xwechat_files` |
| Codex++ | Codex++ - OpenAI Codex / ChatGPT 桌面应用的外部启动器与管理工具，支持供应商切换、协议转换、会话管理与界面增强 | `%APPDATA%\Codex++` |
| QuickClipboard | 剪贴板管理工具 (便携版)，支持文本/图片/文件历史、截图/OCR | `persist\data` |
| CitePix | 高性能截图、标注、OCR 与桌面贴图工具 (便携版，Rust 构建，原 PixKeep) | `persist\CitePixData` |
| FluxDown 0.6.14 | 多协议下载管理器（便携版，支持 x64/arm64）。`scoop install exlei/zerx.FluxDown` | `persist\portable_data` |
| FluxDown Preview 0.6.15-rc.1 | FluxDown 预览版（便携版，支持 x64/arm64）。`scoop install exlei/zerx.FluxDown.Preview` | `persist\portable_data` |
| FluxDown CLI 0.6.14 | 通过命令行远程管理 FluxDown 下载任务（支持 x64/arm64）。`scoop install exlei/zerx.FluxDown-CLI` | - |
| Watt Toolkit 3.4.0 | 原名 Steam++，支持网络加速、账号切换和库存管理（x64 JIT 版，支持插件）。`scoop install exlei/WattToolkit` | `persist\AppData` |
| Velotype | 基于 Rust + GPUI 的原生 Markdown 编辑器（便携版），支持所见即所得与源码编辑双模式 | `persist\data` |
| Bili23-Downloader | 开源、免费、跨平台的 B 站视频下载工具，支持多线程加速、音视频分离、弹幕元数据获取、自定义命名与分类 | `persist\data` |
| BootICE | BootICE - USB启动盘制作/引导维护工具 MBR/PBR编辑及BCD配置管理 | - |
| Context Menu Manager Plus 1.9.2 | 管理 Windows 传统菜单和 Win11 右键菜单，需 .NET 10 Desktop Runtime（x64）。`scoop install exlei/ContextMenuManagerPlus` | 程序目录下的 `Data`，更新或卸载前请备份 |
| ExHyperV 1.5.1 | Hyper-V 图形化管理工具，支持 GPU 分区、PCIe 直通和虚拟机高级配置；安装：`scoop install exlei/ExHyperV` | `%LOCALAPPDATA%\ExHyperV\Config.xml` |
| mpv-lazy | 全格式视频播放懒人包，基于 mpv 播放器集成大量配置和脚本 | - |
| Rayburst | 全功能下载管理器（原 Motrix Next），支持 HTTP/FTP/SFTP/BitTorrent/Magnet 及 HLS/DASH 流媒体下载 | `persist\RoamingData`, `persist\LocalData` |
| HEU KMS Activator | KMS/OEM 智能激活工具，支持 Windows/Office 全系列版本一键激活 | - |
| Zed-i18n | Zed 编辑器汉化版（社区本地化构建，内置简繁中文/日语/韩语等 13 种界面语言，支持 x64/arm64） | `persist\appdata`, `persist\local` |
| Starlight GUI | 基于 C++/WinRT WinUI3 的 Windows 内核级工具箱，集成任务管理、文件管理、系统监控等功能 | `persist\StarlightGUI.json` |
| Task Explorer | 高级任务管理器，深度洞察进程行为，支持内核驱动级监控 | `persist\TaskExplorer.ini` |
| FFmpegFreeUI | FFmpeg 在 Windows 上的轻度专业交互外壳，收录大量参数，界面美观，交互友好 | `persist\Preset`, `persist\Plugin` |
| WPS Office | 一站式办公集成平台，免费无广告，支持 AI 办公 | - |
| XDown | 免费无广告的专业文件下载与分享工具，支持 HTTP/BitTorrent/FTP/Magnet 等多种协议 | `persist\LocalData`, `persist\RoamingData`, `persist\LocalDotData` |
| Game Cheats Manager | 游戏修改器管理工具，集成多来源修改器搜索、下载、自动更新等功能 | `persist\data` |
| Game Save Manager | 游戏存档管理工具，支持自动检测、备份、还原游戏存档，集成 PCGamingWiki 数据库 | `persist\data` |
| 123云盘 3.3.6.0 | 云存储客户端，支持大文件传输与分享。`scoop install exlei/123Pan` | `persist\AppData`, `persist\LocalAppData` |
| 阿里云盘 | 阿里云盘，一款速度快、不打扰、够安全、易于分享的网盘 | `persist\AppData` |
| 夸克 | 夸克浏览器，学习、工作、生活的高效拍档 | `persist\LocalAppData`, `persist\AppData` |
| 百度网盘 | 百度网盘，百度的一款云存储客户端 | `persist\BaiduNetdisk_Data` |
| HMCL | HMCL - 多功能、跨平台的 Minecraft 启动器 | `persist\data` |
| PCL2-CE | PCL 社区版 - Minecraft Java 版启动器，基于 PCL 开源代码二次开发的社区版本 | `persist\data` |
| 图吧工具箱 2026.08 | 硬件检测工具合集，跟随[官方备用站](https://tbtool.dawnstd.cn/)的直链版本，可能晚于网盘版。`scoop install exlei/tbtool` | `persist\Config.ini`, `persist\skin\user` |
| 流氓软件克星 | 扫描和清理 Windows 流氓右键菜单、自启动、计划任务、服务、浏览器插件和文件关联残留的小工具 | `persist\流氓软件克星数据` |
| PDF24 Creator | 免费离线的 PDF 工具箱，集成合并、拆分、压缩、转换、OCR、阅读器等工具（PDF 虚拟打印机需管理员权限安装） | `persist\tessdata` |
| optimizerDuck | 开源 Windows 优化工具，集成系统优化、隐私调整与内置管理工具（启动项、计划任务、磁盘清理、预装应用卸载），所有更改支持一键还原（支持 x64/arm64，需管理员权限） | `persist\local` |
| Readest | 开源电子书阅读器，支持 EPUB/MOBI/AZW3/FB2/CBZ/PDF/TXT 等格式，内置双栏对照、TTS、翻译与多端同步（便携版，支持 x64/arm64） | `persist\Readest`, `persist\settings.json` |
| QcClip | 纯 Rust + GPUI 原生渲染的高性能剪贴板管理工具（便携版，当前为 Beta 预发行版，支持 x64/arm64） | `persist\QcClipData` |
| Papilot | AI 驱动的 LaTeX 排版编辑器，直接在排版后的 PDF 上编辑与审阅，无需手写 .tex 源码 | - |

### ExHyperV 依赖

ExHyperV 使用 1.5.1 单文件便携版，需要 .NET 8 Desktop Runtime。本清单通过全局安装 .NET 8 SDK 提供运行环境：已安装全局 `dotnet8-sdk` 时跳过；缺失时需要管理员权限，并仅在尚未添加时添加 `versions` bucket，再执行 `scoop install versions/dotnet8-sdk -g`。用户级 SDK 或其他 .NET 版本不会被误判为已满足全局依赖。

请先启用 Windows Hyper-V，再以管理员身份启动应用。1.5.1 起配置改存于 `%LOCALAPPDATA%\ExHyperV\Config.xml`，不再读取程序目录中的旧配置；更新或卸载会保留该数据目录。

## 手动触发更新

如需手动触发更新检查，请在 GitHub 仓库的 Actions 页面找到 "Excavator" 工作流，点击 "Run workflow" 即可；在 `app` 输入框填写清单名（支持通配符，如 `zerx.*`）可只跑指定清单。

## 许可证

本仓库采用 [MIT 许可证](./LICENSE)，**允许商业使用**。

本仓库 manifest 所引用的第三方软件，其知识产权归各自的权利人所有，请遵守相应的许可协议。
