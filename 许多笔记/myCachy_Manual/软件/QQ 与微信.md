---
date: 2026-11-17
updated: 2026-11-18 00:55
tags: [cachyos, 软件, qq, 微信, fcitx5, wayland]
status: 部分解决
session: ses_e1800c062ffeMtH592e023m504, ses_e15ce88daffedzd5XfORqfo9Ni
---

# QQ 与微信

> [!success] 结论
> 本机只该用这两个：
>
> | 应用 | 包 | 当前版本 |
> |---|---|---|
> | 微信 | `wechat-universal-bwrap`（AUR） | `4.1.13.26-2` |
> | QQ | `linuxqq`（AUR） | `5:3.2.35_54395-1` |
>
> 两个都已安装。**不要用 wine / deepin-wine，不要下 exe，不要拿 arm64 / LoongArch 包。**
>
> 字体/缩放已解决：QQ 用 `~/.config/qq-flags.conf` 强制原生 Wayland；微信 4.1.13.26 启动脚本自动走原生 Wayland。两者的 fcitx5 中文输入均已实测。
>
> 未解决：QQ 主窗平铺宽 765 时，标题栏右侧按钮会出屏（需要约 850 CSS px）。2026-11-18 已删除所有 QQ 专用窗口规则，恢复普通平铺；关闭 QQ 用 `Super+Q` 或托盘退出，不要点右上角 X。

## 为什么是这两个

| 应用 | 来源 | 说明 |
|---|---|---|
| 微信 | 腾讯官方 universal deb，AUR 重打包 | bwrap 沙箱，依赖走系统库，更新跟 AUR |
| QQ | 腾讯官方 deb，AUR 重打包 | Electron 版 QQ NT，官方 desktop，托盘/文件关联正常 |

- 官方 deb 基于 glibc，CachyOS rolling 能直接跑；AUR 包只解包 + 修 desktop 路径，不编译。
- Flatpak 没装，也不推荐再引一套 runtime。
- AppImage 虽然官方，但托盘、文件关联、更新都更麻烦，不作为默认。
- 微信包显示 `Installed From: 无`，说明是本地 `pacman -U` 装的；以后升级用 `paru -S wechat-universal-bwrap` 覆盖。

## 本机特有的坑

### 1. 缩放（已解决）

`~/.config/hypr/config/misc.lua` 设了 `xwayland.force_zero_scaling = true`：走 XWayland 的程序按 1 倍物理像素渲染，在 3120×2080、scale=2 下会明显偏小。

- **微信**：`wechat-universal-bwrap 4.1.13.26-2` 的 `start.sh` 在存在 Wayland socket 时优先 `QT_QPA_PLATFORM=wayland`，实测 `xwayland=false`，按 2 倍正常显示；**没有**加 `QT_SCALE_FACTOR`，也没有本地 desktop 覆盖。
- 如果以后微信落回 `xwayland=true`，再复制 desktop 到 `~/.local/share/applications`，把 `Exec` 改成 `env QT_QPA_PLATFORM=xcb QT_SCALE_FACTOR=2 /usr/lib/wechat-universal/start.sh`；当前不需要。
- **QQ**：Electron 40 在“Wayland + XWayland”同时存在时默认退回 X11（Electron #48859 的 workaround），会走 XWayland、字小。`/usr/bin/linuxqq` 会读 `~/.config/qq-flags.conf`，当前内容：

```text
--ozone-platform=wayland
--enable-wayland-ime
```

实测 QQ `xwayland=false`，按 2 倍显示，fcitx5 可输入。不要为了缩放删除这个文件。

- `ELECTRON_OZONE_PLATFORM_HINT=auto` 在 Electron 38+ 已废弃，不能替代 `qq-flags.conf`。
- 若原生 Wayland 下窗口一直不出现、截图/拖拽异常，可回退到 XWayland + 2x：

  ```text
  --ozone-platform=x11
  --force-device-scale-factor=2
  ```

  代价是 QQ 标题栏仍按 765 CSS 宽排版，关闭按钮照样可能出屏；这只是治“字小/糊”，不治标题栏。

### 2. QQ 窗口宽度与关闭按钮（未彻底解决）

QQ 的自绘标题栏需要约 **850–880 CSS px** 才能放下右侧的最小化、最大化、关闭按钮；Hyprland 在 1560 逻辑宽的屏幕上把微信和 QQ 各分 765，QQ 的关闭 X 会落到屏幕右边缘外，点不到。

- 2026-11-18 曾尝试用窗口规则把 QQ 浮窗固定 900×700，但受全局 `persistent_size = true` 和表达式写法影响，窗口恢复成 1560×1040，已回滚。
- 当前决定：**不锁 QQ 窗口大小**，删除所有 QQ 专用窗口规则，恢复普通平铺；关闭 QQ 用 `Super+Q`（或托盘退出），不要点右上角 X。
- `~/.config/hypr/config/windowrules.lua` 有全局规则 `suppress-maximize-events`（`suppress_event = "maximize"`），所以 QQ 自带的最大化按钮点了没反应；要最大化用 `Super+F`。
- 若以后要修：优先考虑 QQ 单独工作区（全宽），或把聊天工作区分屏调到 QQ ≥850、微信 ≥670；不要用固定 `size` 的浮窗规则。

### 3. 输入法

- fcitx5 在跑，`XMODIFIERS=@im=fcitx` 已设置；微信脚本会自动补 `QT_IM_MODULE=fcitx`。
- QQ 原生 Wayland 下依赖 `--enable-wayland-ime`（已在 `qq-flags.conf`）；实测可输入。升级后若失效，先确认该参数仍在。

### 4. Wayland 功能缺失

- QQ 的截图、拖拽、部分托盘行为在 Wayland 会话下可能有毛病。
- 微信的截图依赖 portal；`xdg-desktop-portal` 已装，一般可用。
- 中文字体已具备（`noto-fonts-cjk`），不用动。

## 安装与验证

> 安装已执行；以下命令留作复核。`paru` 会调 sudo，密码由我输入。

```bash
paru -S linuxqq
paru -S wechat-universal-bwrap

pacman -Q linuxqq wechat-universal-bwrap

hyprctl clients -j | jq -r '.[] | select(.class|test("qq|wechat";"i")) | "\(.class) xwayland=\(.xwayland)"'
```

- 打开应用后先看 `xwayland`：两者都应为 `false`（原生 Wayland）。
- QQ 主窗 765 宽时右上角 X 会出屏，用 `Super+Q` 关闭；要同屏并排且点得到 X，需把 QQ 那列加宽到 ≥850。
- 中文打不出再按输入法方案改。
- 当前 desktop 入口：

```text
/usr/share/applications/linuxqq.desktop        Exec=linuxqq %U
/usr/share/applications/wechat-universal.desktop Exec=/usr/lib/wechat-universal/start.sh %u
```

## AppImage 会不会更少 bug？

> [!warning] 结论：不会系统性地更少，有些情况下反而更多
> AppImage 只改变“运行时和依赖从哪来”，**不改变 Electron 的 Wayland/IME 逻辑**。

- **QQ**：AppImage 也是同一个 QQ 二进制 + 自带 Electron；换 AppImage 不会换掉输入法/显示代码，只换启动器、沙盒和默认 flags。
- **微信**：`wechat-universal-bwrap` 4.1.13.26 的启动脚本在存在 Wayland socket 时优先 `QT_QPA_PLATFORM=wayland`，并根据 `XMODIFIERS` 补 fcitx 环境；官方 AppImage 没有这层 bwrap/IME/字体包装，中文输入和缩放反而可能更差。
- **Obsidian 是例外**：仓库版用系统 `electron43`，AppImage 自带上游 Electron，运行时真的不同；Obsidian 遇到 Electron 构建 bug 时，AppImage 是合理备选。见 [Obsidian](Obsidian.md)。

AppImage 可能更好的场景：发行版 Electron 构建有 bug、依赖冲突把应用搞坏、bwrap 挡住 IME/portal。可能更差的场景：不带发行版 flags、自带旧 Electron、没有 fcitx/缩放 workaround、托盘/MIME 集成差。

**建议**：保持 AUR 版；不要为了“一条命令更新”换 AppImage。若坚持，QQ 用 `linuxqq-appimage`、微信用 `wechat-appimage`，仍走 paru/AUR 更新；不要用 Shelly StaticUrl 跟踪 QQ 官方版本号链接。

## 微信安装与 bwrap 沙箱

### 安装

```bash
paru -S wechat-universal-bwrap
```

- 当前 `wechat-universal-bwrap 4.1.13.26-2`。
- 不要选 AUR 里泛名的 `wechat` 元包：它由 `wechat-bin + portable` 组成，会改 `/usr/bin/wechat` 符号链接，数据目录也不同；换过去要重新扫码。
- 启动：

```bash
uwsm app -- wechat-universal
```

- 直接 `wechat-universal &` 后关终端会把微信一起杀掉（bwrap `--die-with-parent`）。
- 数据目录：`~/文档/WeChat_Data`。

### 让微信看到别的目录

沙箱默认只挂 `~/文档/WeChat_Data`。要发 `~/视频` 里的文件：

```bash
mkdir -p ~/.config/wechat-universal
echo "$HOME/视频" >> ~/.config/wechat-universal/binds.list
pkill -f /opt/wechat-universal/wechat; sleep 1
uwsm app -- wechat-universal
```

启动输出应出现：

```text
Custom bind: '/home/fghmnst/视频'
```

- 当前 `~/.config/wechat-universal/binds.list` **不存在**，所以 `~/视频` 还不可见。
- 临时方案：`cp ~/视频/test.mp4 ~/文档/WeChat_Data/home/`，微信里从主目录选。
- 发送时用 `+ → 文件` 保留原画质；`图片/视频` 会二次压缩。

## 录屏、截图与播放

已安装：`wf-recorder 0.6.0`、`satty 0.22.0`、`mpv 0.42.0`。

### 录屏

```bash
# 全屏，30fps，HEVC 硬件编码
wf-recorder -o eDP-1 -r 30 -c hevc_vaapi -d /dev/dri/renderD128 -x yuv420p \
  -f ~/视频/rec_$(date +%F_%H-%M-%S).mkv

# 框选区域
wf-recorder -g "$(slurp)" -f ~/视频/region.mp4

# 带系统声音（设备名用 pactl 现场取）
pactl list short sources | grep monitor
wf-recorder --audio="<monitor 源>" -f ~/视频/with-audio.mkv
```

- `Ctrl+C` 正常停止并封装，别用 `kill -9`。
- 3120×2080@120Hz 不限制会很大；日常用 `-r 30` + 硬件编码。
- 花屏/格式不支持时加 `-x yuv420p`。

### 截图标注

```bash
grim -g "$(slurp -o)" - | satty -f - --early-exit copy
```

- `satty` 里 `Enter` 复制、`Ctrl+S` 保存、`Ctrl+Shift+S` 另存；工具键 `c/t/p/b/h/i/z/r/e/m/u/x`。
- scale=2 下标注偏小，可在 `~/.config/satty/config.toml` 设 `annotation-size-factor = 2.0`。

### 播放

```bash
mpv ~/视频/test.mp4
ffplay -autoexit -vf scale=1560:-2 ~/视频/test.mp4   # 没有 mpv 时
```

- `mpv` Wayland 原生、硬件解码；`q` 退出、空格暂停、`f` 全屏。

## 坑

- 完全退出 QQ 后重开可能停在登录页（“自动登录”未勾选），需要手动点登录；这不是窗口规则或缩放导致的。
- `-bin` 包升级时若上游 hash/URL 变了，构建可能失败，要等维护者修。
- `wechat-universal-bwrap` 的 bwrap 封装可能随版本调整；旧封装可能失效。
- AUR 更新可能滞后；聊天软件旧版可能被服务器强制升级。
- 不要混装 native + AppImage；配置冲突、桌面项重复、更新路径混乱。
- `paru -Syu` 一次重建多个 AUR 包，一个失败会拖慢/打断；分开更新更容易定位。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-17](../日志/2026-11-17.md)
- [2026-11-18](../日志/2026-11-18.md)
- [Obsidian](Obsidian.md)
- [更新策略与缓存](../包管理/更新策略与缓存.md)
- session：`ses_e1800c062ffeMtH592e023m504`（2026-11-17 13:33–13:41）、`ses_e15ce88daffedzd5XfORqfo9Ni`（2026-11-17 23:47–2026-11-18 00:38）
