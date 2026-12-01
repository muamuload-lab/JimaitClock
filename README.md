# JimaitClock

集码IT导航全屏时钟的 Rainmeter 桌面挂件（商务极简透明双模版）。

## 特性

- **双模态切换**：支持完整双时区大视窗（`370 × 362`）与极简悬浮迷你胶囊时钟（`196 × 48`）一键折叠/还原。
- **半透明磨砂质感**：提供 `ThemeDark`（深邃黑曜半透）与 `ThemeLight`（雅致铂金半透）双主题，点击右上角 `◐` 或右键菜单一键切换。
- **双核心时区矩阵**：内置 **北京 / 台北（BJS · UTC+8）** 与 **洛杉矶（LAX · UTC-8）**，支持公历日期、星期与昼夜（`☀ 昼` / `☾ 夜`）状态显示。
- **交互操作**：
  - 点击城市卡片：大时钟切换显示该城市时间，左侧亮起高亮指示条。
  - 点击大时钟区域：恢复显示本机本地时间。
  - 点击右上角 `−` / `⤢`：在完整模式与迷你模式间切换。
  - 点击 `↗` 或右键菜单：在浏览器打开 [集码IT导航全屏时钟](https://nav.jimait.com/time/)。

## 安装与使用

1. 确保已安装 [Rainmeter](https://www.rainmeter.net/)（建议 4.5+）。
2. 将本项目文件夹放入 Rainmeter 皮肤目录（例如 `Documents\Rainmeter\Skins\illustro\JimaitClock`）。
3. 在 Rainmeter 管理界面中刷新并加载 `JimaitClock.ini`。

## 时区夏令时说明

Rainmeter 的 `TimeZone` 仅支持固定偏移，不支持按城市名自动切换夏令时。洛杉矶（`TZ_LA`）默认为标准时间 `-8`；夏令时期间（约 3 月至 11 月）可在 `JimaitClock.ini` 的 `[Variables]` 中将 `TZ_LA` 调整为 `-7` 后刷新皮肤。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
