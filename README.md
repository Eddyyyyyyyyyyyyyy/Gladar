<p align="center"><img src="assets/logo.png" alt="Gladar" width="160"></p>

# Gladar流量监控

**Lightweight Liquid Glass Network Monitor for Windows 10 & Windows 11 (~640 KB Single Executable)**  
**轻量级液态玻璃桌面网速悬浮窗 & 系统监控工具（约 640 KB 单文件绿色版）**

---

## ✨ Key Features / 核心特性

- **Liquid Glass Optical Refraction / 液态玻璃边缘折射**  
  Real-time DXGI desktop capture with HLSL optical edge refraction, adaptive black/white text contrast based on background brightness, and customizable glass tints, opacity, refraction power, and rim width.  
  实时 DXGI 桌面穿透渲染，支持边缘折射光影、根据桌面明暗自动切换黑白字体，提供多种玻璃色调与实时滑动条调节。

- **Flexible Widget Layouts / 多种悬浮窗版式**  
  Supports Vertical Rounded, Vertical Square, Horizontal Rounded, and Horizontal Square layouts with smooth 60%–130% scaling and jitter-free unit alignment.  
  支持圆角、直角、横版圆角、横版直角四种样式，60%–130% 无级缩放，单位位置固定不抖动。

- **Accurate Per-Process External Traffic (ETW) / 精准按进程外网测速**  
  Powered by Windows kernel ETW (`NT Kernel Logger`) to monitor real external TCP/UDP (IPv4 & IPv6) traffic per process, synchronized 1:1 between the floating widget and detail monitor.  
  基于 Windows 内核 ETW 事件追踪，仅统计真实外网连接（TCP/UDP、IPv4/IPv6），悬浮窗与详情监控数据完全同步。

- **Native Glass Detail Monitor / 纯原生透明毛玻璃详情面板**  
  Zero WebView2 or external runtime dependencies. Instant launch with 4 tabs: **Processes**, **Network**, **Ports**, and **System Hardware Info**, supporting column sorting, right-click actions, and custom transparency.  
  纯原生 Direct2D 绘制，零运行环境依赖，点击秒开「进程监控 / 网络监控 / 端口监控 / 本机信息」，支持排序、右键定位文件与调节透明度。

- **Bilingual UI / 中英双语自适应**  
  Automatically matches Windows system language (Chinese / English) with instant manual switching in the context menu.  
  自动跟随系统语言，并可在右键菜单中随时切换中文或 English。

---

## 📥 Download & Usage / 下载与使用

- **Microsoft Store（推荐 / Recommended）**：前往 [**Microsoft Store 安装 Gladar（MSIX 版）**](https://apps.microsoft.com/detail/9n67kvwwsp85?hl=zh-CN&gl=US)，自动更新更省心。  
  Install from [**Microsoft Store (Recommended)**](https://apps.microsoft.com/detail/9n67kvwwsp85?hl=zh-CN&gl=US) for automatic updates.

1. Or go to [**Releases**](https://github.com/Eddyyyyyyyyyyyyyy/Gladar/releases) to download GladarSetup-1.1.0.exe or portable Gladar.exe.  
   或前往 [**Releases 页面**](https://github.com/Eddyyyyyyyyyyyyyy/Gladar/releases) 下载安装器 GladarSetup-1.1.0.exe 或单文件 Gladar.exe。
2. **Run as administrator** if you want full Windows ETW per-process external network monitoring (you can also enable auto-start with admin privileges in settings).  
   如需按进程外网 ETW 测速，请**以管理员身份运行**（也可在设置中开启免 UAC 管理员开机自启）。
3. **Double-click** the floating widget to open the detail monitor; **Right-click** to customize tint, style, size, transparency, refraction, and language.  
   **双击**悬浮窗打开监控详情，**右键**呼出自定义菜单。
---

## 📷 Screenshots / 界面预览

### 悬浮窗 · Floating Widget

| 横版圆角 | 横版 · 实时数值 |
| --- | --- |
| ![](assets/screenshots/widget-horizontal.png) | ![](assets/screenshots/widget-horizontal-stats.png) |

| 竖版圆角 | 竖版 · 直角（带图例） |
| --- | --- |
| ![](assets/screenshots/widget-vertical.png) | ![](assets/screenshots/widget-vertical-legacy.png) |

### 自定义 · Context Menu

![](assets/screenshots/context-menu.png)

### 详情监控 · Detail Monitor

![](assets/screenshots/detail-monitor.png)

---

## 💻 System Requirements / 系统要求

- Windows 10 (1803+) / Windows 11 (x64)
- No extra runtime or installation required (single portable `.exe`).
