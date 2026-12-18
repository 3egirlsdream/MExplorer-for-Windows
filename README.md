<p align="center">
  <img src="https://raw.githubusercontent.com/3egirlsdream/Mac-Explorer/main/Assets/appicon.svg" width="112" alt="MExplorer for Windows 图标">
</p>

<h1 align="center">MExplorer for Windows</h1>
<p align="center">Mac Explorer 的 Windows 原生桌面版——把多栏分屏、五种视图、全局搜索、原地预览、批量整理、ZIP 直编、Git 工作台与跨设备快传统一到一个轻快克制的窗口里。</p>

<p align="center">
  <a href="https://github.com/3egirlsdream/Mac-Explorer"><img src="https://img.shields.io/badge/Upstream-Mac--Explorer-3b82f6" alt="源项目仓库"></a>
  <a href="https://github.com/3egirlsdream/Mac-Explorer/blob/main/LICENSE"><img src="https://img.shields.io/github/license/3egirlsdream/Mac-Explorer?color=2f9e64" alt="许可证"></a>
  <img src="https://img.shields.io/badge/Windows-10%202004%2B%20%2F%2011-0078d4" alt="Windows 10 2004+ / Windows 11">
  <img src="https://img.shields.io/badge/Arch-x64%20%26%20ARM64-8b94a3" alt="支持 x64 与 ARM64">
</p>

<p align="center">
  <a href="https://github.com/3egirlsdream/Mac-Explorer">源项目仓库</a> ·
  <a href="https://macexplorer.top/">官网</a> ·
  <a href="https://github.com/3egirlsdream/MExplorer-for-Windows/releases">下载（Releases）</a> ·
  <a href="https://macexplorer.top/privacy/">隐私政策</a> ·
  <a href="https://github.com/3egirlsdream/MExplorer-for-Windows/issues">问题反馈</a>
</p>

> [!NOTE]
> **关于本仓库**：本仓库是 **MExplorer for Windows** 的独立展示与发布入口，**本身不重复维护源码副本**。全部跨平台核心代码与 Windows 平台实现统一托管在源项目仓库 [`3egirlsdream/Mac-Explorer`](https://github.com/3egirlsdream/Mac-Explorer)，并通过本仓库根目录的 [`Mac-Explorer`](./Mac-Explorer) Git Submodule 直接指向源仓库。

## 为什么选择 MExplorer for Windows？

如果你觉得系统自带的 Windows 文件资源管理器在多目录切换、预览、搜索和批量整理上不够顺手，**MExplorer for Windows** 基于 .NET 10 与 Avalonia 打造，与 macOS 版的 [Mac Explorer](https://github.com/3egirlsdream/Mac-Explorer) 共享核心架构，并针对 Windows 10 / Windows 11 做了深度原生适配。

它是完全独立的桌面应用，默认**不会修改系统文件资源管理器**；即使你主动开启“设为默认文件管理器 / 接管 `Win + E`”，也会自动备份原有设置，随时可一键或卸载无损还原。

## 核心功能

### 1. 一窗多目录：五种视图、自由分屏与树形侧栏

- **五种视图无缝切换**：支持**列表、图标网格（标准／紧凑网格／瀑布流）、树形展开、分栏（Miller Columns）与画廊**五种视图，可按文件夹独立记住视图、排序、分组和显示列，也能一键启用全局默认。
- **可调比例的多栏分屏与工作组**：支持双栏到四栏及主次分屏，直接拖动缝隙调整窗格比例并自动记忆；配合顶部彩色页签工作组或可悬停展开的**垂直页签栏**，一键保存和恢复整套工作布局。
- **树形侧栏与极简图标栏**：固定目录可在侧栏直接展开多层目录树，支持随时收起为 48px 极简图标栏；内置工作台首页、嵌套收藏夹、标签系统与驱动器／外接磁盘管理。

### 2. 找得快、看得清：全局搜索与原地预览

- **`Ctrl + K` 全局搜索**：不仅按文件名查找，还支持索引内容与图片文字搜索，右侧实时预览结果，一键定位所在文件夹。
- **`Space` 原地预览**：原地查看图片、PDF、办公文档、视频、文件夹与压缩包，并支持交互式浏览 **XMind、FreeMind／Freeplane、OPML、MindManager 与 ProcessOn 思维导图**；同时内置 Markdown 编辑器与代码双栏 Diff。

### 3. 整理不折腾：批量重命名、ZIP 直编与格式转换

- **批量重命名工作台**：自由叠加替换、正则、编号、日期、大小写、清理和模板规则，改前高亮对比、检测重名冲突、支持保存预设与整批撤销。
- **压缩包像文件夹一样浏览，ZIP 还能直接改**：直接打开浏览 ZIP、TAR、7Z 等归档并按需提取；本地未加密 ZIP 支持包内直接新建、复制、粘贴、拖放、删除与编辑文本／Markdown，保存后流式写回原包。
- **内置格式转换与可控后台任务**：支持常见图片、文档格式转换；复制、移动、删除和解压运行在可控任务面板中，支持暂停、继续、撤销与同名冲突对比。

### 4. 开发协作、跨设备快传与扩展生态

- **独立 Git 工作台**：按 `Ctrl + Shift + G` 集中管理多个本地仓库的变更与提交历史，支持暂存、提交、拉取、推送及双栏／统一差异视图。
- **远程文件与 LocalSend 快传**：内置 SFTP 客户端（远程编辑保存自动回传）；支持通过 **LocalSend** 局域网直连收发文件与文件夹，按需开启收件窗口、关窗即停，空闲时零后台扫描。
- **Copilot 文件助手与 Wasm 插件**：可在设置中配置兼容 OpenAI 的模型服务，用自然语言查找、整理、生成重命名规则或总结文档（任何修改或发送正文前均需确认）；支持基于 WebAssembly 沙盒的插件扩展与多款磨砂背景主题。

## Windows 端原生适配亮点

- **Windows 11 / 10 原生窗口观感**：通过 Win32 DWM 接入 Windows 11 原生圆角、深浅色标题栏和阴影，自动感知显示器刷新率与系统“减少动画”偏好，搭配 GPU 原生 `BackdropEffect` 磨砂玻璃主题。
- **无损的默认文件管理器与 `Win + E` 接管（可选）**：仅操作当前用户（`HKCU`）注册表、无需管理员权限即可接管文件夹打开与 `Win + E`；启用前自动备份原注册表项，非文件系统虚拟路径自动转交 `explorer.exe`，关闭开关或卸载软件（`--restore-default-fm`）时自动无损恢复。
- **系统托盘文件速递与边缘悬浮拖放舱**：常驻系统托盘，并提供不抢占焦点的屏幕边缘悬浮拖放舱，把散落各处的文件随手拖入暂存，再直接拖给聊天软件、邮件或网页上传。
- **系统级缩略图、EXIF 与本地 OCR**：标准图片使用高速 Skia/SVG 解码，HEIC、RAW、视频、PDF、Office 与 `.exe` / `.lnk` 图标直接调用 Win32 Shell `IShellItemImageFactory`；借助 `IPropertyStore` 读取照片 EXIF，并使用 Windows 内置 WinRT OCR（`Windows.Media.Ocr`）在本地完成文字识别。
- **轻量化主包 + 按需可选组件**：主安装包保持精简，可在设置中按需下载或自动复用本机已安装的扩展组件：
  - **QuickLook**：通过官方 Named Pipe IPC 协议无缝衔接 [QL-Win/QuickLook](https://github.com/QL-Win/QuickLook) 增强空格预览。
  - **FFmpeg 媒体组件包**：扩展音视频处理与转换能力。
  - **ONNX DirectML 本地 AI 模型包**：为本机照片人物与场景分析提供硬件加速。
- **独立数据目录与本地标签**：应用数据与本地标签数据库保存在用户目录的 `MExplorer` 路径下，不会在原文件旁生成额外附属文件。

## 与 macOS 版的主要差异

| 维度 | MExplorer for Windows | Mac Explorer（macOS 版） |
| --- | --- | --- |
| 应用名称 / 数据目录 | `MExplorer` | `Mac Explorer` / `MacExplorer` |
| 主快捷键修饰键 | `Ctrl` | `⌘`（Command） |
| 设为默认文件管理器 | 支持（用户级注册表 + `Win + E` 钩子，可无损还原） | 支持（macOS 默认文件夹处理程序） |
| 文件速递与暂存区 | 系统托盘图标 + 屏幕边缘悬浮拖放舱 | 顶部菜单栏图标 + 下拉暂存面板 |
| 空格预览增强 | 内置预览 + 可选对接 QuickLook for Windows | 内置预览 + macOS 原生 Quick Look |
| 局域网快传 | LocalSend 直连快传 | LocalSend + AirDrop |
| 分发形态 | 安装包（`.exe`）与免安装便携版（`.zip`） | 官网 DMG / ZIP 与 Mac App Store |

## 系统要求与安装

- **操作系统**：Windows 10（版本 2004 / Build 19041 及以上）或 Windows 11
- **支持架构**：`win-x64`（Intel / AMD 64 位）与 `win-arm64`（Windows on ARM）
- **运行环境**：已内置自包含 .NET 运行时，下载即用，**无需单独安装 .NET**

### 下载方式

前往 [Releases 页面](https://github.com/3egirlsdream/MExplorer-for-Windows/releases)（或源项目 [Mac-Explorer Releases](https://github.com/3egirlsdream/Mac-Explorer/releases)）按你的系统架构下载对应文件：

1. **安装版（推荐）**：`MExplorer-<版本号>-win-<x64|arm64>-setup.exe`
   - 基于 Inno Setup 6 打包，默认按当前用户安装，无需管理员权限；卸载时自动恢复系统默认文件管理器设置。
2. **便携版**：`MExplorer-<版本号>-win-<x64|arm64>-portable.zip`
   - 解压后直接运行 `MacExplorer.exe`，适合免安装或 U 盘随身使用。

> 每个安装包与便携包均附带对应的 `.sha256` 校验文件，方便核对完整性。

## 从源码获取与构建

本仓库通过 Git Submodule 指向源仓库 [`3egirlsdream/Mac-Explorer`](https://github.com/3egirlsdream/Mac-Explorer)，克隆时带上 `--recurse-submodules` 即可获取完整源码：

```powershell
# 克隆本仓库并拉取源项目代码
git clone --recurse-submodules https://github.com/3egirlsdream/MExplorer-for-Windows.git
cd MExplorer-for-Windows/Mac-Explorer

# 使用 .NET 10 SDK 编译（支持 win-x64 或 win-arm64）
dotnet build MacExplorer.csproj -c Release -r win-x64

# 打包便携版 ZIP（如本机安装了 Inno Setup 6，也会同时生成 setup.exe 安装包）
.\Tools\Distribution\package-windows-release.ps1 -RuntimeIdentifier win-x64 -PublishMode ReadyToRun
```

如果本地已克隆过本仓库，可随时同步源项目最新提交：

```powershell
git submodule update --remote --merge
```

## 常用快捷键

| 快捷键 | 说明 |
| --- | --- |
| `Ctrl + T` / `Ctrl + W` | 新建／关闭标签页 |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | 切换下一个／上一个标签页 |
| `Ctrl + L` | 聚焦路径栏 |
| `Ctrl + F` | 在当前目录搜索 |
| `Ctrl + K` / `Ctrl + Shift + F` | 打开／关闭全局搜索 |
| `Ctrl + Shift + G` | 打开 Git 工作台 |
| `Ctrl + Shift + R` | 打开批量重命名工作台 |
| `Space` | 原地预览选中的文件、文件夹、压缩包或思维导图 |
| `Esc` | 关闭预览或弹出面板 |
| `Ctrl + Z` | 撤销最近的文件操作 |
| `Win + E` | 开启默认文件管理器接管后直接打开 MExplorer |

所有常用快捷键均可在 **设置 → 快捷键** 中自由调整。

## 反馈交流与许可证

- **问题反馈与建议**：欢迎在 [本仓库 Issues](https://github.com/3egirlsdream/MExplorer-for-Windows/issues) 或源项目 [Mac-Explorer Issues](https://github.com/3egirlsdream/Mac-Explorer/issues) 提交反馈。
- **QQ 交流群**：`1106162306`

<img src="https://raw.githubusercontent.com/3egirlsdream/Mac-Explorer/main/.github/assets/readme-qq-group.png" width="240" alt="MExplorer / Mac Explorer QQ 交流群二维码">

- **开源协议**：与源项目一致，采用 [GNU GPL v3.0 或更新版本](https://github.com/3egirlsdream/Mac-Explorer/blob/main/LICENSE) 开源。第三方许可声明见源仓库 [ThirdParty/Notices](https://github.com/3egirlsdream/Mac-Explorer/blob/main/ThirdParty/Notices/README.md)。
