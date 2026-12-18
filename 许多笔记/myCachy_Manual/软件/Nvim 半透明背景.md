---
date: 2026-11-19
updated: 2026-11-19 01:00
tags: [cachyos, 软件, neovim, kitty, 主题]
status: 部分解决
session: ses_e1096df28ffenL0Z0fWGF0SGd3
---

# Nvim 半透明背景

> [!success] 结论
> nvim/终端协议没有 alpha，配色插件所谓“透明”只是把背景设成 `NONE`。要**保留 tokyonight 的 `#222436` 同时隐约看到背景**，正确层是 kitty：
> `transparent_background_colors #222436@0.92`（一行，GPU shader，无插件、无 autocmd）。
>
> 若只想**和 opencode 完全一致**（底色 = 终端默认 `#070722`、按 `background_opacity 0.6` 透），用 tokyonight `transparent = true`。
>
> 两套不要同时开；2026-11-19 只给出方案，实际观感待对比后二选一。

> [!info] 先排除一个误解
> Chrome、VS Code、Obsidian、微信、Clash 安装后“自带半透明”**不是应用做的**，是 Hyprland 的全局窗口 opacity（0.95/0.85 + blur）。详见 [Hyprland Lua 配置 · 窗口透明度与模糊](../桌面/Hyprland%20Lua%20配置.md#窗口透明度与模糊)。

## 现象

- nvim 编辑区实心；同一 kitty 窗口里的 zsh/opencode 能看到壁纸模糊。
- 切换 `tokyonight-moon/storm/night` 不改变“nvim 实心”这个结论。
- GUI 应用一启动就半透明，且保留自己的颜色。

## 根因与证据

### 1. kitty 只让“默认背景色”透明

官方注释（`/usr/share/doc/kitty/kitty.conf`，`background_opacity`）：

```text
... it only sets the background color's opacity in cells that have the same
background color as the default terminal background ... if you use a color
theme with a background color in your editor, it will not be rendered as
transparent.
```

维护者的公式（GitHub discussion #6687）：

```text
background_opacity = setting_value * (1 if bgcolor == default_bg else 0)
```

本机实测（2026-11-19 00:58）：

| 项 | 值 |
|---|---|
| kitty | 0.50.0 |
| kitty 主题背景 | `#070722`（`themes/noctalia.conf`） |
| `background_opacity` | 0.6 |
| nvim `termguicolors` | true |
| `colors_name` | `tokyonight-moon` |
| `Normal` guibg | `#222436`（`0x222436` = 2237494） |

`#222436` ≠ `#070722` → kitty 按实心画 → nvim 不透明。

### 2. 终端被 Hyprland 排除

`~/.config/hypr/config/windowrules.lua`：

```lua
hl.window_rule({ match = { class = terminals }, opacity = "1.0 override" })
```

所以 kitty 不继承全局 `active_opacity 0.95 / inactive_opacity 0.85`；nvim 也拿不到“整窗 95%”这条路。

### 3. GUI 应用的半透明来自合成器

- `~/.config/hypr/config/decorations.lua`：`active_opacity = 0.95`、`inactive_opacity = 0.85`、`fullscreen_opacity = 1`，blur 开启（`hyprctl getoption decoration:blur:enabled` → `true`）。
- 这五个应用在 `windowrules.lua` 里没有单独规则 → 全部继承 0.95/0.85。
- 合成器把应用最终画面整体混合：`0.95×原色 + 0.05×背景`；文字也一起 95%，所以 0.95 仍可读，失焦 0.85 更明显。
- 应用本身不需要支持 alpha，这就是“原生不透明也能半透明”的原因。

### 4. 其它应用原生的支持情况

| 应用 | 原生 Linux 透明 | 备注 |
|---|---|---|
| Chrome | 无 | 只能靠 Hyprland 规则 |
| VS Code | 无；Vibrancy Continued 可打补丁 | 仅透明，模糊靠合成器；改 `/usr/share/code`（root 所有），升级要重打 |
| Obsidian | 官方明确不支持（Translucent window 仅 macOS） | CSS 只改内部配色 |
| 微信 | 无 | 定制 Qt/Chromium 客户端 |
| Clash Verge Rev | 有 CSS 注入，社区 Liquid Glass 主题声称 Linux 可用 | 待实测；否则用规则 |

## 操作（二选一）

### A. 配色自带 `transparent`（底色 = 终端背景）

**编辑对象**：新建 `~/.config/nvim/lua/plugins/colorscheme.lua`（当前不存在）。

```lua
return {
  {
    "folke/tokyonight.nvim",
    -- 与 LazyVim 自带的 { style = "moon" } 深合并，不用重复写 style
    opts = { transparent = true },
  },
  {
    "catppuccin/nvim",
    name = "catppuccin",
    opts = { transparent_background = true },
  },
}
```

不要改 `~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins/colorscheme.lua` 本体。

步骤：

1. 写入文件；若已存在先备份。
2. **完全重启 nvim**（opts 只在插件加载时读取，`:Lazy reload` 不一定生效）。
3. 验证：

   ```vim
   :lua =vim.g.colors_name
   " 预期 tokyonight-moon
   :hi Normal
   " 预期没有 guibg
   :lua =vim.api.nvim_get_hl(0, { name = "Normal" }).bg
   " 预期 vim.NIL
   ```

4. 对比 catppuccin：`:colorscheme catppuccin-mocha`；切回 `:colorscheme tokyonight-moon`。
5. 回滚：`mv ~/.config/nvim/lua/plugins/colorscheme.lua ~/.config/nvim/lua/plugins/colorscheme.lua.off`，重启 nvim。

特点与坑：

- 底色变成 kitty 默认 `#070722`，透明度由全局 `background_opacity 0.6` 决定；改它会影响 shell/opencode。
- tokyonight 主要清 `Normal/NormalNC/SignColumn/FoldColumn/TabLineFill`；状态栏、浮窗、Pmenu 仍实色。
- catppuccin 的 `transparent_background` 还会清 StatusLine、Pmenu（源码行为），两者观感不同。
- 任何终端都有效（不依赖 kitty 的按色 alpha）。

### B. kitty 按颜色给 alpha（保留原色，推荐）

**编辑对象**：`~/.config/kitty/kitty.conf`，末尾（`include themes/noctalia.conf` 之后）追加：

```conf
# nvim tokyonight moon 的 Normal 底色：保留原色，92% 不透明
transparent_background_colors #222436@0.92
```

步骤：

1. 备份：

   ```bash
   cp -a ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.bak.$(date +%F-%H%M)
   ```

2. 追加；`Ctrl+Shift+F5` 重载（没变化就重开窗口）。
3. 验证：

   ```vim
   :hi Normal
   " 预期 guibg=#222436（nvim 没被改）
   ```

   ```bash
   printf '\e[48;2;34;36;54m               \e[0m\n'
   ```

   应显示半透明块，与 nvim 编辑区观感一致。

4. 调参：`@0.95` 接近 GUI 应用观感；`@0.85` 更明显；`@0.6` 与 opencode 一样透。
5. 可选行高亮：`#2f334d@0.94`（最多 7 个颜色，空格分隔）。
6. 回滚：删行 + `Ctrl+Shift+F5`。

特点与坑：

- 只匹配**精确** hex；差一位失效。
- `background_opacity` 必须 < 1（当前 0.6）。
- 只影响列出的颜色：shell/opencode（`#070722`）不变；状态栏/浮窗/Pmenu/CursorLine 仍实色（除非加入列表）。
- 换主题要同步 hex；常用值：tokyonight moon `#222436`、storm `#24283b`、night `#1a1b26`；catppuccin mocha `#1e1e2e`、macchiato `#24273a`、frappe `#303446`（最多 7 个）。
- 仅 kitty；alacritty 无此机制。

### 进阶：让 B 自动跟随配色（未实测）

若经常用 `<leader>uC` 换主题，可以让 nvim 在换配色时通过 kitty 的 color control 协议（OSC 21 的 `transparent_background_color1..7`）登记当前 `Normal` 底色：

```lua
-- 追加到 ~/.config/nvim/lua/config/autocmds.lua
local function kitty_transparent_bg()
  if not (vim.env.KITTY_WINDOW_ID or vim.env.TERM == "xterm-kitty") then return end
  local bg = vim.api.nvim_get_hl(0, { name = "Normal" }).bg
  if type(bg) ~= "number" then return end
  vim.api.nvim_ui_send(string.format("\27]21;transparent_background_color1=#%06x@0.92\27\\", bg))
end
vim.api.nvim_create_autocmd({ "ColorScheme", "VimEnter" }, { callback = kitty_transparent_bg })
```

- 为什么带 `VimEnter`：tokyonight 的 `load()` 直接设 `colors_name` + `hi clear`，不触发 `ColorScheme`。
- 优点：不用硬编码 hex，换主题/预览自动同步。
- 风险：kitty 0.50 是否支持该动态键未实测（文档 0.51；静态选项 0.36.3 起有）；不支持时静默无效，回退静态行。
- 与静态行不要同时登记同一颜色。

## 公平对比流程

1. 基线：当前实心状态，截图。
2. A：建文件 → 重启 nvim → 记录；重点看底色、透明度、状态栏/浮窗。
3. 撤销 A：改名 `.off` → 重启 nvim → `:hi Normal` 回到 `#222436`。
4. B：加 kitty 行 → 重载 → 记录；把 `@0.92` 依次改 `0.95`/`0.85` 看差异。
5. 二选一，删掉另一套。**不要同时开**：A 生效时 Normal 无背景，B 的颜色永远匹配不到。

对比点：

| 观察点 | A | B |
|---|---|---|
| 底色 | 终端 `#070722` | tokyonight `#222436` |
| 透明度 | 全局 `background_opacity 0.6` | 独立 `@0.92`（可调） |
| 文字 | 不透明 | 不透明 |
| 与 opencode | 完全一致 | 保留 nvim 色调 |
| 调透明度影响范围 | shell/opencode 一起变 | 只影响 nvim |
| catppuccin 预览 | 透明（自带选项） | 不透明（除非加 hex） |
| 状态栏/浮窗/Pmenu | 部分实心 | 实心 |
| 终端兼容 | 任何终端 | 仅 kitty |

## 验证

```bash
# 当前状态（已实测）
kitty --version
grep -n '^background_opacity\|^background ' \
  ~/.config/kitty/kitty.conf ~/.config/kitty/themes/noctalia.conf
grep -n 'active_opacity\|inactive_opacity' ~/.config/hypr/config/decorations.lua
hyprctl getoption decoration:blur:enabled
```

- 最近实测（2026-11-19）：机制和数值已验证；A/B 的实际观感**未对比**，待落地。
- nvim 端检查：`:hi Normal` 有/无 `guibg` 即可区分 A/B。

## 风险与坑

- 透明不是“越透越好看”：GUI 整窗 0.6 会让文字发灰；nvim 的文字不受影响，但背景太透会干扰阅读。
- `transparent_background_colors` 的 alpha 与 `background_opacity` 是两个独立旋钮；改了 @ 不会改变 shell。
- 7 色上限；加满后新增主题只能替换。
- Hyprland 的 blur 有 GPU 成本；半透明面积越大越明显，Intel 核显留意滚动/视频。
- 不要把终端那条 `1.0 override` 删掉：会与 kitty 自身的 alpha 相乘（0.95×0.6≈0.57），shell/opencode 过透。
- 不要用“遍历高亮组清 bg”的透明插件：启动开销、漏组，而且只是 `bg=NONE`（不保留原色）。
- Obsidian/Chrome/微信没有通用“只透背景”的开关；GUI 应用只能整窗混合。

## 相关

- [Nvim 常用操作](Nvim%20常用操作.md)
- [VS Code 与 LazyVim](VS%20Code%20与%20LazyVim.md)
- [终端与字体](../系统/终端与字体.md)
- [Hyprland Lua 配置](../桌面/Hyprland%20Lua%20配置.md)
- [OpenCode 配置](OpenCode%20配置.md)
- [2026-11-19](../日志/2026-11-19.md)
- session：`ses_e1096df28ffenL0Z0fWGF0SGd3`
