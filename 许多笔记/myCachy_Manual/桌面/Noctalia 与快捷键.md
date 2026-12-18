---
date: 2026-11-15
updated: 2026-11-23 21:38
tags: [cachyos, 桌面, noctalia, 快捷键, 启动器, 截图]
status: 参考
session: ses_e2037d37bffedYypC6JISGQv7J, ses_e203277b1ffeXpFnJtLsF7tSdl, ses_e2028f7fbffej6TMzIMSaexkVL, ses_e15b54b46ffeGB6nZZ7V6ZoysS, ses_e06f65631ffeywbnZ3D69XPtpw, ses_df768f9faffef6HRsldqDKgLz3
---

# Noctalia 与快捷键

> [!success] 结论
> 这台机器没有传统“开始菜单”，应用入口是 **Noctalia Launcher**：`Super+Space` 打开，输入 `微信`/`firefox` 即可搜索；`Super+Z` 打开 Noctalia 设置。
>
> 快捷键来自 `~/.config/hypr/config/binds.lua`，不是 KDE 那一套。**`Super+1..5` 是切换工作区**（本机已扩到 5 个）；`Super+Alt+1/2/3` 才是聚焦显示器，而三个显示器变量都是空字符串，所以这三组 Alt 键实际是空操作。
>
> 截图：`Super+Shift+S` 框选、`Super+Ctrl+Shift+S` 全屏、`Super+P` 取色（本机没有 Print 键）。前两个走 Noctalia，框选后按有效配置**进剪贴板并交给 swash 标注**（剪贴板行为待实测），默认不自动落盘，详见第四节。

## 一、Noctalia 是什么

- 面向 Wayland 的桌面 shell，替代 `waybar + rofi/fuzzel + mako/dunst + swaylock + swww` 的组合。
- 提供：多显示器状态栏、Dock、应用启动器、控制中心、通知、壁纸、锁屏、会话菜单、OSD、剪贴板历史、托盘、桌面小组件。
- 当前版本 **5.6.0-1.1**（2026-11-23 实测）；配置分两层：`~/.config/noctalia/config.toml`（手工维护）与 `~/.local/state/noctalia/settings.toml`（GUI / `config-set` 写入）。实际生效值上后者优先（至少截图与亮度键如此）。改完用 `noctalia config validate` + `noctalia msg config-reload`。
- 在 `~/.config/hypr/config/autostart.lua` 里随 Hyprland 启动；快捷键通过 `noctalia msg ...` 调用。
- 它还给 GTK、qt6ct、btop、fcitx5 输出主题模板。

## 二、启动器

| 操作 | 效果 |
|---|---|
| `Super+Space` | 打开/关闭应用启动器 |
| 顶栏最左 launcher 图标 | 同上 |
| `Super+Z` | Noctalia 设置 |

- 默认显示“最近使用”，点 **All** 是全部应用；右上角可切图标网格。
- 支持中文名和关键词，所以 `微信` 和 `wechat` 都能搜到。
- 内置前缀：`/calc` 计算器、`/emo` 表情、`/wall` 壁纸、`/session` 关机/注销、`/win` 切换窗口。
- 常用应用右键 **Pin** 固定到 Pinned 页。
- 微信桌面条目名是 **“微信 Universal”**，包名 `wechat-universal-bwrap`；终端命令 `wechat-universal`。

## 三、快捷键

> [!info] 来源
> `~/.config/hypr/config/binds.lua`；用 `hyprctl binds` 可核对当前生效绑定。

### 启动程序与面板

| 快捷键 | 功能 |
|---|---|
| `Super+Return` | kitty 终端 |
| `Super+E` | Dolphin 文件管理器 |
| `Super+W` | Firefox |
| `Super+T` | 文本编辑器（新窗口） |
| `Super+C` | 计算器 |
| `Super+Space` | 应用启动器 |
| `Super+.` | Emoji 选择器 |
| `Super+X` | 控制中心 |
| `Super+A` | 通知中心 |
| `Super+V` | 剪贴板历史 |
| `Super+Z` | 设置面板 |
| `Super+Shift+W` | 壁纸选择 |
| `Super+Alt+C` | 电源、会话菜单 |
| `Super+L` | 锁屏 |
| `Ctrl+Shift+Esc` | btop 系统监视器 |

### 窗口管理

| 快捷键 | 功能 |
|---|---|
| `Super+Q` | 关闭当前窗口 |
| `Super+Esc` | 鼠标点选并强制结束窗口 |
| `Super+F` | 全屏 |
| `Super+D` | 最大化（伪全屏，保留状态栏） |
| `Super+Alt+Space` | 浮动/平铺切换 |
| `Super+J` | 切换分割方向（dwindle） |
| `Super+方向键` | 聚焦方向窗口 |
| `Super+Shift+方向键` | 把窗口向该方向移动 |
| `Super+左键拖动` | 拖动窗口 |
| `Super+右键拖动` | 调整窗口大小 |
| `Alt+Tab` | 切到下一个窗口 |
| `Super+Tab` | 窗口切换器 |

### 工作区与显示器（⚠️ 和常见 Hyprland 不同）

| 快捷键 | 功能 |
|---|---|
| `Super+1..5` | **切换工作区 1–5** |
| `Super+Alt+1/2/3` | 聚焦显示器 1/2/3（变量为空，实际无效果） |
| `Super+Ctrl+数字` | 跳到当前显示器对应的相对工作区（1–5） |
| `Super+Ctrl+←/→` | 上一个、下一个工作区 |
| `Super+Ctrl+↓` | 跳到新的空工作区 |
| `Super+滚轮上/下` | 上一个、下一个工作区 |
| `Super+Shift+数字` | 把窗口移到显示器 1/2/3（单屏无效果） |
| `Super+Shift+Ctrl+数字` | 把窗口移到工作区 1–5（跟随过去） |
| `Super+Shift+Alt+数字` | 把窗口移到工作区 1–5（不跟随） |
| `Super+Ctrl+Shift+←/→` | 把窗口移到上、下一个工作区 |

- `NUM_WPM = 5`，工作区 1–5；`workspaces.lua` 给 4/5 加了 `persistent = true`，空工作区也常驻。
- `MONITOR1`/`MONITOR2`/`MONITOR3` 在 `variables.lua` 里全是空字符串；`Super+Alt+1/2/3` 是聚焦显示器，单屏下是空操作，别误以为键位没生效。
- 同理，`Super+Shift+数字`（移窗到显示器）和 `Super+Shift+滚轮`（移窗到上/下显示器）在本机也没有效果。
- 数字键按物理键位（evdev `code:10`–`code:19`）绑定，换键盘布局不受影响。

### Scratchpad（收窗 / 放回）

| 操作 | 键位 |
|---|---|
| 开关 Scratchpad | `Super+S` |
| 收当前窗口进去（隐藏，不跟随） | `Super+Ctrl+S` |
| 放回当前工作区 | `Super+S` 呼出 → 聚焦窗口 → `Super+Alt+S` |
| 放回指定工作区并跟随 | `Super+Shift+Ctrl+1..5` |
| 放回指定工作区但不跟随 | `Super+Shift+Alt+1..5` |

- `Super+Ctrl+S` 用 `follow = false`，窗口会从当前屏幕消失，你仍留在原工作区；不是切到 special 去。
- Scratchpad 是全局的，不记录窗口原来来自哪个工作区；所以“放回”要么用 `Super+Alt+S` 回当前工作区，要么明确指定 1–5。
- `Super+Alt+S` 依赖 `hl.get_active_workspace()`，如果实际表现不对，退回 `Super+Shift+Ctrl+数字`。

### 截图与取色

| 快捷键 | 功能 |
|---|---|
| `Super+Shift+S` | 区域截图（框选后交 swash；按配置应进剪贴板，待实测） |
| `Super+Ctrl+Shift+S` | 全屏截图（当前聚焦显示器，同样交 swash） |
| `Super+P` | 屏幕取色，HEX 自动复制到剪贴板并弹通知 |

本机没有 Print 键，`Print` / `Super+Print` 已从配置移除。

完整链路、swash 用法和配置坑见「四、截图与取色」。

### 缩放与硬件键

| 快捷键 / 按键 | 功能 |
|---|---|
| `Super+-` / `Super++` | 放大镜缩小、放大（1.0–3.0，按住连续） |
| `Super+小键盘 -/+` | 同上（按 evdev code 绑定） |
| `Super+Shift+R` | 内屏 60Hz ↔ 120Hz（`toggle-refresh.sh`，成功弹通知） |
| 音量加 / 减 / 静音、麦克风静音 | Noctalia `volume-*` / `mic-mute` |
| 播放/暂停、上一曲、下一曲 | Noctalia `media *` |
| 亮度加 / 减 | Noctalia `brightness-*` |

### 触摸板手势

- 三指下滑：关闭窗口；三指上滑：全屏；三指左滑：浮动/平铺切换。
- 四指左右滑：切换工作区。

## 四、截图与取色

> [!success] 结论
> `Super+Shift+S` 框选、`Super+Ctrl+Shift+S` 全屏、`Super+P` 取色。前两个走 Noctalia：框选/抓屏后按**有效配置**把 PNG 复制进剪贴板（待实测），并用管道交给 **swash** 标注；`save_to_file = false`，所以**不会自动落盘**，要文件得在 swash 里另存。
>
> **5.6.0 仍没有滚动截图**（模式只有 region / window / fullscreen / annotate）。长截图方案见 [滚动截图](../软件/滚动截图.md)。

### 1. 从按键到真实链路

| 操作 | 实际命令 | 结果 |
|---|---|---|
| `Super+Shift+S` | `noctalia msg screenshot-region` | 冻结屏幕、拖框选区 |
| `Super+Ctrl+Shift+S` | `noctalia msg screenshot-fullscreen` | 抓当前聚焦显示器 |
| `Super+P` | `hyprpicker -a -n` | 取色，HEX 进剪贴板 + 通知 |

框选之后的处理（按 `config-get` 读到的有效值）：

```text
框选
 ├─ copy_to_clipboard = true  → PNG 进剪贴板
 ├─ pipe_to_command  = true   → PNG 管道给 swash（建议名 swash-<日期_时间>.png）
 └─ save_to_file     = false  → 不写文件
```

在 swash 里可以画箭头、打码、裁剪、OCR，再用它自己的 Copy / Save 导出。按 `Esc` 取消框选则什么都不发生。

### 2. 配置在两层，这个键生效的是 settings.toml（新坑）

| 文件 | `copy_to_clipboard` | 性质 |
|---|---|---|
| `~/.config/noctalia/config.toml` | `false` | 手工维护 |
| `~/.local/state/noctalia/settings.toml` | `true` | 运行时状态（GUI / `config-set` 写入） |

`noctalia msg config-get shell.screenshot.copy_to_clipboard` 返回 **true**，说明这个键上 `settings.toml` 覆盖了 `config.toml`。因此：

- 改截图行为用 `noctalia msg config-set ...` 或设置 GUI；只改 `config.toml` 可能不生效。
- `settings.toml` 里同时放着 `[brightness] minimum_brightness = 0.05`，这就是 [亮度与续航](../硬件/亮度与续航.md) 里“`config.toml` 找不到”的原因。

> [!warning] 待实测
> “进剪贴板”来自 `config-get`，还没真按一次 `Super+Shift+S` 验证。下次截图后跑 `wl-paste -t image/png >/dev/null && echo ok` 确认。

### 3. 未绑定但可用的截图命令

```bash
noctalia msg screenshot-region        # 框选
noctalia msg screenshot-fullscreen    # 当前显示器；加 pick 交互选、all 全部
noctalia msg screenshot-window        # 当前窗口
noctalia msg screenshot-annotate      # 冻结屏幕直接标注，再复制/保存
```

临时改参数，不动配置文件：

```bash
noctalia msg screenshot-region --copy-to-clipboard --no-pipe-to-command   # 只进剪贴板
noctalia msg screenshot-region --save-to-file --directory ~/图片/截图      # 直接存盘
noctalia msg screenshot-fullscreen all                                    # 所有输出
```

可用开关：`--save-to-file`、`--copy-to-clipboard`、`--pipe-to-command`、`--annotate`、`--freeze-screen`、`--confirm-region`、`--remember-last-region`、`--show-cursor`、`--directory`、`--filename-pattern`、`--close-on-copy`、`--close-on-save`、`--copy-on-close`。

### 4. 纯命令行等价（`grim` / `slurp` / `wl-copy` 已装）

```bash
grim -g "$(slurp)" ~/图片/截图/$(date +%F-%H%M%S).png   # 框选存文件
grim -g "$(slurp)" - | wl-copy                          # 框选进剪贴板
grim ~/图片/截图/full.png                               # 全屏
```

`hyprshot` **未安装**，网上 `hyprshot -m region` 的写法在本机不能直接用。

### 5. 验证

```bash
hyprctl binds -j | grep -c '"key"'          # 生效绑定数，本机 94
noctalia msg config-get shell.screenshot.copy_to_clipboard
grep -n -A5 '\[shell.screenshot\]' ~/.config/noctalia/config.toml
grep -n -A3 '\[shell.screenshot\]' ~/.local/state/noctalia/settings.toml
```

按 `Super+Shift+S` 没反应时：先看 `pgrep -a noctalia` 是否有进程，再用 `hyprctl binds -j | jq '.[] | select(.key=="S")'` 确认绑定是否注册（本机应能看到 mod=65 的 exec_cmd）。

## 五、配置与电池 widget

### 常用命令

```bash
noctalia config validate
noctalia msg config-reload
noctalia msg config-get shell.font_family
noctalia msg templates-apply
```

### 电池 widget

当前 `~/.config/noctalia/config.toml` 的 `[bar.default]` 的 `end` 列表包含 `battery`，因此状态栏显示电池：

```toml
end = [ "media", "battery", "spacer_1", "tray", "notifications", "network", "volume", "session" ]
```

```toml
[widget.battery]
type = "battery"
display_mode = "glyph"   # graphic = 电池形状；glyph = 图标+百分比
show_label = true
label_content = "percent"  # percent | time | rate
```

### 最低亮度

运行时 `noctalia msg config-get brightness.minimum_brightness` 返回 **0.05**；`config.toml` 里没有，值实际在 `~/.local/state/noctalia/settings.toml` 的 `[brightness] minimum_brightness = 0.05`。是否重启后保留待验证，详见 [亮度与续航](../硬件/亮度与续航.md)。

### TOML 坑

每个键值对必须独占一行。曾出现：

```toml
margin_ends = 0 radius_bottom_left = 12 radius_bottom_right = 12
```

报错：

```text
config.toml:9:17: syntax: Error while parsing key-value pair
```

正确写法：

```toml
margin_ends = 0
radius_bottom_left = 12
radius_bottom_right = 12
```

改完：

```bash
noctalia config validate
noctalia msg config-reload
```

## 六、起不来时怎么查

> [!success] 一键判据
> 顶栏/壁纸/通知突然全没了、而 Hyprland 快捷键和窗口还正常时，**先查 Noctalia 进程和动态库**，不要先怀疑 `~/.config` 被重置。

```bash
pgrep -a noctalia                                   # 空 = 没在跑
ldd /usr/bin/noctalia | grep "not found"            # 有输出 = 缺库，通常是 soname 升级
noctalia -d                                         # 修复后后台启动
```

- 2026-11-20 实际踩过：升级把 `libjxl` 升到 0.13，而 CachyOS 的 `noctalia` 还是按 0.12 编译，启动报 `libjxl.so.0.12: cannot open shared object file`。完整根因、镜像滞后与修复见 [升级后 Noctalia 桌面消失](../包管理/升级后%20Noctalia%20桌面消失.md)。
- 配置都在：`~/.config/noctalia/config.toml` 与 `~/.local/state/noctalia/settings.toml`，进程起不来时它们不会被改写。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-15](../日志/2026-11-15.md)
- [2026-11-17](../日志/2026-11-17.md)
- [2026-11-18](../日志/2026-11-18.md)
- [Hyprland Lua 配置](Hyprland%20Lua%20配置.md)
- [升级后 Noctalia 桌面消失](../包管理/升级后%20Noctalia%20桌面消失.md)
- [亮度与续航](../硬件/亮度与续航.md)
- [DSDT 覆盖与触控板电池](../硬件/DSDT%20覆盖与触控板电池.md)
- session：`ses_e2037d37bffedYypC6JISGQv7J`、`ses_e203277b1ffeXpFnJtLsF7tSdl`、`ses_e2028f7fbffej6TMzIMSaexkVL`、`ses_e15b54b46ffeGB6nZZ7V6ZoysS`
