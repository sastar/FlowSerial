<p align="center">
  <img src="assets/icon.png" width="84" height="84" alt="FlowSerial Logo" />
</p>

<h1 align="center">FlowSerial</h1>

<p align="center">
  基于 Rust + GPUI 构建的高性能、低内存现代化桌面串口调试助手
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-2024%20Edition-dea584?logo=rust" alt="Rust 2024" />
  <img src="https://img.shields.io/badge/UI-GPUI%200.3-0e9bb5" alt="GPUI 0.3" />
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078d4" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Version-v0.1.1-6366f1" alt="v0.1.1" />
</p>

---

## 核心特性

- **MD3E 现代化界面与流畅动画**
  - Material 3 Expressive 浮岛式布局，内置 4 套低疲劳配色方案与明暗双主题。
  - 主题切换圆形水波揭幕动画、统一 VSync 帧动画引擎与自适应主题右键菜单。
- **高性能日志引擎**
  - 定长环形缓冲（`4–64 MB` 可调），高吞吐收发下内存恒定。
  - 支持 ASCII / HEX 与 UTF-8 / GBK 显示、毫秒时间戳、ANSI 彩色转义序列解析、自由滑选与复制。
  - 实时搜索高亮（`Ctrl+F`）与自定义关键词着色 / 告警规则（在设置页可折叠配置）。
  - 可选自动换行；关闭自动换行时支持底部横向滚动条与 `Shift + 滚轮` 横向滚动；支持导出 TXT / BIN。
- **实时波形示波器（Serial Plotter）**
  - 支持文本键值/CSV 自动解析与 VOFA+ `JustFloat` 二进制浮点协议。
  - 8 通道环形缓冲与 Min-Max 像素抽稀、保形平滑曲线（防过冲）、悬停十字准星读数、滚轮缩放时间窗与左键拖拽回看历史。
  - 支持 Auto Y / 手动 Y 轴上下限、右键弹窗重命名与改色、导出 CSV，以及**分离为独立窗口运行 / 一键归位**。
- **发送增强与 HEX 校验和**
  - ASCII / HEX 滑动切换（切到 HEX 自动转换文本并强制双字符自动空格）、可调高度输入框、历史记录与定时连续发送（支持重复次数上限）。
  - HEX 模式支持发送前自动计算并追加 `CRC-16/Modbus`、`CRC-16/CCITT`、`CRC-8`、`XOR`、`Sum8`（支持起止字节范围、大小端与实时预览）。
- **文件与固件传输**
  - 支持 **Raw 原始分块**（默认，可配分包大小与延时）、**XMODEM-128**（CRC-16 / Checksum 降级）、**XMODEM-1K** 与 **YMODEM**（Block 0 携带文件名与精确大小、双段 EOT、全零结束帧）。
  - 协议状态机运行在独立串口工作线程中，支持 256B 底层分片写入（防 `usbser.sys` 大包超时）、毫秒级中止与后台内联进度条，且自动记忆上次选择的协议。
- **稳定串口引擎与内置模拟端口**
  - Windows 下读取完整设备描述与厂商信息，热插拔监听与断线自动重连。
  - 先探测 `bytes_to_read()` 再读取，避免部分虚拟串口驱动无视 `ReadFile` 超时导致挂死。
  - 内置 `SIM://Loopback` 模拟回环端口（支持随机文本流、随机 `JustFloat` 流与协议编帧自检），无硬件即可体验全部功能。

---

## 常用快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `Ctrl + Enter` | 发送当前内容 / 启动或停止定时连续发送 |
| `Ctrl + F` | 打开或聚焦日志实时搜索栏 |
| `F3` / `Shift + F3` | 跳转下一个 / 上一个搜索匹配项 |
| `Ctrl + C` / `Ctrl + A` | 复制选中文本 / 全选日志内容 |
| `Shift + 滚轮` | 关闭自动换行时横向滚动日志区 |
| `Esc` | 关闭当前弹窗、浮层、右键菜单、搜索栏或清除选区 |

---

## 安装与构建

### 1. 直接使用（推荐）
前往 Releases 下载对应产物：
- **安装版**：`FlowSerial-Setup-v*.exe`（简体中文安装向导，支持免管理员当前用户安装）
- **绿色便携版**：`FlowSerial-*-win64-portable.zip`（解压即用）

### 2. 从源码运行与构建
环境要求：Rust 2024 Edition 工具链（Windows 10/11 x64）。

```powershell
# 开发模式运行
cargo run

# 运行单元测试
cargo test

# 构建 Release 单文件（输出位于 target\release\FlowSerial.exe）
cargo build --release
```

### 3. 一键制作安装包与便携包
本机安装 [Inno Setup 6](https://jrsoftware.org/isinfo.php) 后运行：

```powershell
# 完整流程：构建 Release + 生成 Inno Setup 安装包 + 生成便携 ZIP + SHA256SUMS.txt
pwsh -NoProfile -File scripts/build_installer.ps1

# 跳过 Rust 编译，直接复用现有 target\release\FlowSerial.exe 打包
pwsh -NoProfile -File scripts/build_installer.ps1 -SkipBuild
```

输出产物位于 `dist/` 目录。

---

## 配置与联调脚本

- **配置文件**：默认保存于 `%APPDATA%\FlowSerial\settings.toml`，可在软件 **「设置 → 关于」** 中点击 **「打开」** 快速定位。
- **辅助脚本（位于 `scripts/`，需 `pip install pyserial`）**：
  - `com11_sysinfo_sender.py`：采集 CPU / GPU / 上下行网速并通过串口发送 `txt` 或 `justfloat` 数据，用于联调波形示波器。
  - `com11_xymodem_receiver.py`：标准串口文件接收端测试脚本，支持 YMODEM / XMODEM-1K / XMODEM-128（含 `--checksum` 降级）与 Raw 接收。

```powershell
# 示例：在 COM11 启动 YMODEM 真实接收端
python scripts/com11_xymodem_receiver.py --port COM11 --mode ymodem
```

---

## 技术栈与致谢

- **核心依赖**：[GPUI](https://gpui.rs) `0.3` · [gpui-component](https://github.com/longbridge/gpui-component) `1.1` · [serialport](https://crates.io/crates/serialport) `4.10` · `crossbeam-channel` · `encoding_rs`
- **安装包汉化**：[kira-96/Inno-Setup-Chinese-Simplified-Translation](https://github.com/kira-96/Inno-Setup-Chinese-Simplified-Translation)

---

Copyright © 2026 FlowSerial. All rights reserved.
