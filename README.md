# TAIDU MC203 MouseBattery for macOS（仅支持钛度 MC203）

> **需要配置按键、DPI、灯效或宏？** 请前往 [MC203 驱动中心](https://github.com/FuLi001/mc203-center)，支持 Windows、macOS 和可选的 NAS 同步。只想在 Mac 菜单栏查看电量，可以继续使用本项目。
>
> For button mapping, DPI, lighting, macros and optional NAS sync, see [MC203 Center](https://github.com/FuLi001/mc203-center). This repository remains the lightweight macOS battery monitor.

[English](#english) · [简体中文](#简体中文)

> **Unofficial utility.** This project is independently developed and is not affiliated with, endorsed by, or supported by TAIDU. “TAIDU” and “MC203” are used only to identify compatible hardware and may be trademarks of their respective owners.

## 简体中文

这是一个为我个人在 macOS 上随时查看 **TAIDU MC203 人体工学鼠标**电量、以便及时充电而制作的菜单栏小工具；现以开源形式分享给有相同需求的用户。

它仅支持已经实机验证的 MC203：

- 2.4G 接收器：USB `3554:F5D5`
- USB 有线模式：USB `3554:F511`
- macOS 13 或更高版本，Apple Silicon（arm64）

本项目**不支持蓝牙**、键盘或其他钛度鼠标。请不要把相同或相近 USB ID 当作兼容性证明；不同品牌、不同型号可能使用相同的接收器 ID，但命令和电量数据格式未必相同。

### 功能

- 在菜单栏显示当前电量百分比与鼠标图标。
- 在菜单中显示最近一次有效读数的电池电压（mV）。
- 充电中显示绿色闪电；设备报告满电时显示“已充满”。
- 支持“立即刷新”和“开机自动启动”。
- 菜单中可选 1、3、10、30、60 秒或 10、30 分钟刷新，并记住选择；默认 10 分钟。
- 默认开启“仅在鼠标活动时查询”：最近 5 秒内没有收到 MC203 鼠标活动报告，就暂停自动电量查询；再次活动且读数到期时立即查询。
- 每次连接后，检测到鼠标活动才开始每秒查询；收到第一条有效电量回复后才切换到所选间隔。活动停止后不会继续每秒查询。
- 这是根据鼠标活动推断的省电策略，不能读取固件的确切休眠标志。鼠标静置充电时，状态可能延迟到下次活动或手动“立即刷新”才更新。
- 只匹配 MC203 的指定 HID 状态接口；不使用蓝牙。
- 仅利用目标鼠标的输入报告是否到达判断活动；不解析或记录移动、按键、滚轮内容。诊断信息只保存在内存中，直到退出应用。

### 电量换算

应用读取鼠标报告的实际电池电压，并按 MC203 Windows 原厂驱动所采用的电压/电量换算点计算百分比。这个曲线**不是线性的**：例如约 `3843 mV` 会显示约 `45%`，而约 `4000 mV` 对应约 `75%`，`4110 mV` 为 `100%`。

为便于观察充电电压，本应用在 `4110 mV` 以上启用一个有趣的**电压扩展显示**：每高约 `18 mV` 增加 `1%`，最高显示 `120%`；例如 `4290 mV` 显示约 `110%`。这不是“电池容量超过 100%”，而是高于原厂满电阈值的电压余量。

### 安装与构建

发布页提供已打包的 `.dmg`。从源码构建：

```sh
./build.sh
open build/鼠标电量.app
```

首次启动需要在“系统设置 → 隐私与安全性 → 输入监控”中允许此应用。macOS 将该接收器的厂商状态报告归入此权限；本应用只接受经过校验的电量回复报文。

### 第一次打开 / Gatekeeper

从 GitHub 下载的版本尚未经过 Apple 公证，首次打开时 macOS 可能显示“未打开‘鼠标电量’”。这不表示应用被判定为恶意软件，而是 macOS 无法验证开发者身份。请按以下方式打开：

1. 将“鼠标电量.app”拖入“应用程序”。
2. 在 Finder 中按住 **Control** 点击“鼠标电量”，选择“打开”，并再次确认“打开”。
3. 如果仍只显示“移到废纸篓”，进入“系统设置 → 隐私与安全性”，滚到页面下方，找到此应用被拦截的提示，点击“仍要打开”。

之后可正常从“应用程序”启动。

### 非官方与商标说明

本项目不是官方驱动，不包含、分发或依赖任何厂商安装包、可执行文件、DLL、图片、Logo 或配置文件。它不会修改鼠标设置、固件、灯效、按键或 DPI。使用前请自行判断风险；作者不对设备兼容性或数据准确性作保证。

## English

This is a small macOS menu-bar utility I made so I can check the battery of my **TAIDU MC203 ergonomic mouse** at any time and recharge it promptly. It is shared as open source for people with the same need.

It supports only the physically verified MC203 interfaces:

- 2.4 GHz receiver: USB `3554:F5D5`
- Wired USB mode: USB `3554:F511`
- macOS 13 or later on Apple Silicon (arm64)

It does **not** support Bluetooth, keyboards, or other TAIDU mice. A matching or similar USB ID is not proof of compatibility: different products can share a receiver ID while using different commands or battery-report formats.

### Features

- Shows the current battery percentage and a mouse icon in the menu bar.
- Shows the voltage (mV) from the latest valid battery report in the menu.
- Shows a green lightning bolt while charging and “Fully charged” when reported by the device.
- Includes manual refresh and Launch at Login.
- Offers 1, 3, 10, 30, or 60 second intervals, plus 10 or 30 minutes, and remembers the selection. The default is 10 minutes.
- “Query only while mouse is active” is on by default. Automatic battery requests pause after five seconds without an MC203 mouse activity report. When activity resumes, an overdue reading is requested immediately.
- After each connection, one-second retries begin only when mouse activity is detected. A valid battery reply switches to the chosen interval; retries pause again when activity stops.
- Activity is a proxy, not the firmware's exact sleep flag. If the mouse is charging while stationary, the display may update only after the next movement or manual refresh.
- Matches only the specified MC203 HID status interfaces; no Bluetooth is used.
- Uses only the occurrence of input reports from the target mouse to detect activity; it does not parse or record movement, buttons, or scrolling. Diagnostics stay in memory only until the app quits.

### Battery conversion

The app reads the battery voltage reported by the mouse and converts it to a percentage using the voltage-to-percentage points used by the MC203 Windows driver. The curve is intentionally **non-linear**: about `3843 mV` maps to about `45%`, about `4000 mV` maps to about `75%`, and `4110 mV` is `100%`.

To make charging voltage easier to observe, the app uses a fun **voltage extension display** above `4110 mV`: roughly every extra `18 mV` adds `1%`, capped at `120%`; for example, `4290 mV` displays about `110%`. This does not mean the battery has more than 100% capacity—it is voltage headroom above the vendor’s full-charge threshold.

### Build

Use a macOS 13+ Apple-Silicon development environment:

```sh
./build.sh
open build/鼠标电量.app
```

At first launch, allow Input Monitoring in **System Settings → Privacy & Security → Input Monitoring**. macOS puts this receiver’s vendor status channel behind that permission. The app accepts only checksum-validated battery replies.

### First launch / Gatekeeper

The GitHub build has not been notarized by Apple, so macOS may initially say it cannot open MouseBattery. This does not mean macOS has identified it as malware; it cannot verify the developer’s identity. To open it:

1. Drag `鼠标电量.app` to Applications.
2. In Finder, Control-click the app, choose **Open**, then confirm **Open** again.
3. If only **Move to Trash** is available, go to **System Settings → Privacy & Security**, scroll to the bottom, find the blocked-app notice, and choose **Open Anyway**.

Afterward, the app can be opened normally from Applications.

### Unofficial and trademark notice

This is not an official driver. The repository contains no vendor installer, executable, DLL, artwork, logo, or configuration file, and does not depend on one. It does not alter firmware, settings, lighting, buttons, DPI, or other mouse behavior. Use it at your own discretion; no compatibility or measurement-accuracy warranty is provided.

## License

Released under the [MIT License](LICENSE). See [NOTICE](NOTICE) for third-party and trademark notices.
