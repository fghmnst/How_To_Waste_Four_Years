---
date: 2026-11-17
updated: 2026-11-19 01:00
tags: [cachyos, hyprland, lua, 配置]
status: 参考
session: ses_e1e26d4d7ffe8Uj0u7ZwIv4orT, ses_e18244a3dffeqboF1BkFrt3aNg, ses_e1096df28ffenL0Z0fWGF0SGd3
---

# Hyprland Lua 配置

> [!success] 结论
> 这台机器是 **Hyprland 0.57.2 + Lua 配置后端**。在这个后端下：
>
> - `hyprctl keyword ...` 不可用，任何 keyword 都会报 `unknown request`。
> - 运行时改配置用 `hyprctl repl 'hl.config({...})'`。
> - 持久化改 `~/.config/hypr/config/*.lua`，然后 `hyprctl reload`。
> - 旧式的 `hyprctl dispatch ...` 语法在 Lua 后端可能静默失败；自动操作前先用 `hyprctl activewindow` 只读校验焦点。

## 文件布局

| 文件 | 作用 |
|---|---|
| `~/.config/hypr/hyprland.lua` | 入口，`require` 各模块 |
| `config/variables.lua` | `mainMod`、`MONITOR1`、`NUM_WPM` 等 |
| `config/monitors.lua` | 显示器模式、位置、缩放 |
| `config/inputs.lua` | 键盘、触控板、手势 |
| `config/binds.lua` | 快捷键 |
| `config/autostart.lua` | `hl.on("hyprland.start", ...)` 启动项 |
| `config/misc.lua` | `xwayland.force_zero_scaling` 等 |
| `config/windowrules.lua` | 窗口/层规则 |
| `config/workspaces.lua` | 工作区规则 |
| `config/animations.lua` / `decorations.lua` / `colors.lua` | 外观 |

## 核心语法：`hyprctl repl`

### 触控板自然滚动（示例）

```bash
hyprctl repl 'hl.config({ input = { touchpad = { natural_scroll = true } } })'
hyprctl getoption input:touchpad:natural_scroll
```

预期：

```text
bool: true
set: true
```

持久化写 `~/.config/hypr/config/inputs.lua`：

```lua
hl.config({
    input = {
        accel_profile = "flat",
        touchpad = {
            natural_scroll = true,
        },
    },
})
```

```bash
hyprctl reload
```

### 显示器模式（示例）

`config/monitors.lua`：

```lua
hl.monitor({
    output    = MONITOR1,
    mode      = "3120x2080@120",   -- 当前基线；60 档可运行时切
    position  = "auto",
    scale     = "auto",
})
```

- 当前 `variables.lua` 里 `MONITOR1 = ""`，等于“匹配所有显示器”；单屏没问题，接外屏要留意。
- 详见 [内屏刷新率与功耗](../显示/内屏刷新率与功耗.md)。

### 运行时切换刷新率

`config/binds.lua`：

```lua
hl.bind(mainMod .. " + SHIFT + R", hl.dsp.exec_cmd("/home/fghmnst/.config/hypr/scripts/toggle-refresh.sh"))
```

脚本内部使用：

```bash
hyprctl eval "hl.monitor({ output = \"eDP-1\", mode = \"3120x2080@60\", position = \"auto\", scale = \"auto\" })"
```

- `eval` 只改运行时，重启回到 `monitors.lua` 的基线。
- `Fn+R` 收不到，因为 Fn 由 EC/固件处理，不会进 Linux；所以用 `Super+Shift+R`。

## 窗口透明度与模糊

> [!info] GUI 应用“自带半透明”的来源
> `config/decorations.lua` 里 `active_opacity = 0.95`、`inactive_opacity = 0.85`、`fullscreen_opacity = 1`，blur 默认开启（`hyprctl getoption decoration:blur:enabled` → `true`）。这是合成器对**所有窗口**的统一 alpha：应用不需要支持透明，最终画面被整体混合，所以颜色保留、文字也一起变淡。
>
> 终端（kitty 等）、Firefox、mpv/VLC 在 `config/windowrules.lua` 里用 `opacity = "1.0 override"` 排除，改由各自实现透明。

按类覆盖：

```lua
hl.window_rule({
  match = { class = "^(com\\.microsoft\\.VSCode|google-chrome|Google-chrome)$" },
  opacity = "0.90 override 0.88 override 1.0 override", -- active / inactive / fullscreen
})
```

- `override` 是绝对值；不写会与全局 0.95/0.85 相乘。
- 规则大小写敏感、正则要完整匹配；class 用 `hyprctl clients` 查。
- 0.95/0.85 很克制；0.85/0.80 更明显但文字发灰。GUI 没有“只透背景”的通用开关。

验证：

```bash
hyprctl getoption decoration:active_opacity
hyprctl getoption decoration:inactive_opacity
hyprctl getoption decoration:blur:enabled
hyprctl clients | grep -E 'class|title'
```

相关：[Nvim 半透明背景](../软件/Nvim%20半透明背景.md)

## 常见坑

### 1. `hyprctl keyword` 报 `unknown request`

```bash
hyprctl keyword input:touchpad:natural_scroll true
# → unknown request
```

改用：

```bash
hyprctl repl 'hl.config({ input = { touchpad = { natural_scroll = true } } })'
```

### 2. `hyprctl dispatch` 不生效

在 Lua 后端，旧语法可能直接报错或被重定向吞掉。配置里用：

```lua
hl.dsp.focus({ window = "class:kitty" })
```

自动输入/截图前先只读检查焦点：

```bash
hyprctl activewindow
```

### 3. 不要把 `.conf` 语法直接套到 Lua

Hyprland Wiki 的 `monitor=...,preferred,auto,auto`、`bind=SUPER,...` 是 `.conf` 语法；这里要写 `hl.monitor({...})`、`hl.bind(...)`。

### 4. 重载不会重启应用

`hyprctl reload` 只重读配置；`autostart.lua` 里的 `hl.on("hyprland.start", ...)` 不会再次执行，需要注销/重登验证启动项。

## 验证命令

```bash
hyprctl version
hyprctl monitors -j | jq '.[0] | {name,width,height,refreshRate,scale}'
hyprctl getoption input:touchpad:natural_scroll
hyprctl binds | head -30
hyprctl reload
```

## 相关

- [00 索引](../00%20索引.md)
- [内屏刷新率与功耗](../显示/内屏刷新率与功耗.md)
- [Noctalia 与快捷键](Noctalia%20与快捷键.md)
- [fcitx5 输入法与主题](../输入法/fcitx5%20输入法与主题.md)
- session：`ses_e1e26d4d7ffe8Uj0u7ZwIv4orT`（触控板）、`ses_e18244a3dffeqboF1BkFrt3aNg`（刷新率）
