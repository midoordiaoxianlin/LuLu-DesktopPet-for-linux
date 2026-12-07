# 🐧 YIERBUBU v0.1.1 · Linux 全局键盘同步 + Wayland 置顶修复

> Release Title: `YIERBUBU v0.1.1 — Linux 全局键盘同步修复版`

---

> [!IMPORTANT]
> **致原作者**：本项目是对 [@RedIce007](https://github.com/RedIce007) 的开源项目 [**YIERBUBU**](https://github.com/RedIce007/YIERBUBU)（Windows 桌宠「一二和布布」）的**扩展**。原项目的全部创意、美术与核心实现均归原作者所有，本项目仅在其基础上新增 Linux 平台移植。双方均遵循 MIT License，强烈建议先到[原项目仓库](https://github.com/RedIce007/YIERBUBU)点个 ⭐！
>
> **Attribution**: This project is an extension of [YIERBUBU](https://github.com/RedIce007/YIERBUBU) by [@RedIce007](https://github.com/RedIce007). All original artwork, ideas and core implementation belong to the original author (MIT License). This fork adds Linux platform support.

---

## 中文

### ✨ 本版本亮点

v0.1.1 是针对 Linux 版的一次关键修复版本，补齐了 **全局键盘同步** 并修复了 **Wayland 下窗口无法置顶** 的问题。

- **⌨️ 全局键盘同步已实现**：通过 evdev 直接读取 `/dev/input`，即使焦点在其他窗口，一二布布也能实时跟敲按键。修复了 v0.1.0 中监听线程被 evdev 阻塞调用卡死、导致键盘事件读不到的问题（设备 fd 改为 `O_NONBLOCK` + 忽略 `WouldBlock`）。
- **🪟 Wayland 置顶修复**：强制 `GDK_BACKEND=x11`，让透明置顶窗口在 Wayland 会话（经 Xwayland）下也能正确置顶。
- **🐛 清理诊断残留**：移除开发期间遗留的端到端诊断探针代码，避免运行时频繁写日志、影响性能。

### 📥 安装

**Debian / Ubuntu**：

```bash
sudo apt install ./YIERBUBU_0.1.1_amd64.deb
```

安装后在应用菜单搜索 **YIERBUBU** 启动。卸载：`sudo apt remove yierbubu`。

> ⚠️ **全局键盘同步需要 `input` 组权限**。安装后执行一次：
> ```bash
> sudo usermod -aG input $USER
> ```
> 然后**完全注销图形会话并重新登录**（或重启），使组权限生效。

### ⚠️ Linux 版已知差异

| 功能 | Windows | Linux |
|---|:---:|:---:|
| 桌宠显示 / 拖拽 / 揉头 / 缩放 / 位置记忆 | ✅ | ✅ |
| 角色切换、待机彩蛋、设置窗口、开机自启 | ✅ | ✅ |
| 全局键盘同步 | ✅ | ✅（evdev 读取 /dev/input） |
| 3D 按键投影 | ✅ | ✅ |
| 快捷菜单 | ✅ | ⚠️ 降级为打开设置窗口 |
| 全局鼠标同步 | ✅ | ⚠️ 仅窗口内 |
| 系统托盘图标 / 鼠标穿透 | ✅ | ❌ |

> **全局鼠标同步说明**：Wayland 会话下合成器（libinput）通过 EVIOCGRAB 独占指针设备，普通进程无法读取全局鼠标位移，故 Linux 版鼠标映射保持"窗口内"。如需完整全局鼠标映射，请在登录屏选择 **X11/Xorg 会话**（键盘在两种会话下均支持全局同步）。

### 🔧 主要代码改动

- 新增 `src-tauri/src/pet_input/linux.rs`：evdev 读取 `/dev/input`，实现全局键盘捕获（键码映射、设备枚举、每 5s 重扫、诊断日志）
- `src-tauri/Cargo.toml`：Linux 依赖新增 `evdev`、`libc`
- `src-tauri/src/main.rs`：强制 `GDK_BACKEND=x11`，Wayland 下置顶生效
- `src/main.ts`：移除 `document.hidden` 拦截（避免 Xwayland 透明窗口失焦误判丢弃全局事件），统一全局事件 source 去重

### 📥 校验

`YIERBUBU_0.1.1_amd64.deb` MD5：`a1dbd0ae6bb3e3ab85385cd4b3ad68d3`

---

## English

### Highlights

v0.1.1 is a critical fix release for the Linux port, adding **global keyboard sync** and fixing **always-on-top under Wayland**.

- **⌨️ Global keyboard sync**: reads `/dev/input` via evdev so the pet follows your keystrokes even when another window has focus. Fixed the v0.1.0 bug where the listener thread hung on evdev's blocking `fetch_events()` (device fds are now `O_NONBLOCK` + `WouldBlock` ignored).
- **🪟 Wayland always-on-top**: forces `GDK_BACKEND=x11` so the transparent always-on-top window works under Wayland (via Xwayland).
- **🐛 Removed leftover diagnostics**: dropped dev-only end-to-end probe code that wrote logs on every keystroke.

### Install

```bash
sudo apt install ./YIERBUBU_0.1.1_amd64.deb
```

> Global keyboard sync requires the `input` group:
> ```bash
> sudo usermod -aG input $USER
> ```
> then log out and back in (or reboot).

### Known limitations on Linux

System tray icon and click-through remain Windows/macOS-only. Global **mouse** sync is window-only under Wayland (libinput's EVIOCGRAB exclusively grabs pointer devices); log into an X11/Xorg session for full global mouse mapping. Global **keyboard** sync works on both Wayland and X11.
