---
date: 2026-11-16
updated: 2026-11-18 23:58
tags: [cachyos, 软件, opencode, 配置, 快捷键, 主题]
status: 已解决
session: ses_e1afe6066ffeJOXd1biMXt0WDH, ses_e1ff13961ffelLzwDiH2sZKEGw, ses_e1357874fffe8OQi8Y4l5M5ge0
---

# OpenCode 配置

> [!success] 结论
> OpenCode 当前版本 **v2.3.0**。发送键已改为 **Enter 和 Ctrl+Enter 都发送**，换行用 **Shift+Enter / Alt+Enter / Ctrl+J**；主题是自定义半透明 `lucent-wave84`（基于 `synthwave84` 配色 + 亚克力透明）。
>
> OpenCode 没有 Hermes 那种自动跨会话记忆；长期规则靠 `~/AGENTS.md`，每次会话启动自动加载。

## 一、当前配置

`~/.config/opencode/cli.json`：

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "theme": {
    "name": "lucent-wave84"
  },
  "keybinds": {
    "input.submit": "return,ctrl+return",
    "input.newline": "shift+return,alt+return,ctrl+j"
  }
}
```

- `input.submit` 默认就是 `return`；加上 `ctrl+return` 后两个键都发送。
- `input.newline` 默认含 `ctrl+return`，必须去掉；保留 `shift+return`、`alt+return`、`ctrl+j`。
- 保存即生效，不用重启；也不需要 sudo。

### 半透明主题 `lucent-wave84`（实现方案）

> [!success] 结论
> TUI 主题支持 `"transparent"`，可以让界面不画底色，露出 kitty 的 `background_opacity 0.6` + Hyprland blur。2026-11-18 实测：首页 prompt 卡片已确认透出，侧边栏/工具输出等 `raised` 表面共用同一套透明 token；顶部 tab 条受混色函数限制不能真透明，改用 wave84 同色系 `#1e1a29`；弹窗保持实底可读；配色沿用 `synthwave84`。

#### 1. 现象与目标

- 默认主题和内置 `synthwave84` 会涂满不透明底色，kitty 的透明和 Hyprland 的 blur 被完全挡住，和其他终端窗口观感割裂。
- 内置 `lucent-orng` 已证明透明链路可用，但橙色配色不统一。
- 目标：保留 `synthwave84` 的粉/青/紫语法色，背景透明；对话框仍可读。

#### 2. 机制（为什么这样写）

- **颜色格式**：主题值可以是 `"transparent"`、hex、或对 `defs`/其他 token 的引用。8 位 hex 的 alpha 在终端里**不是真透明**：`0 < alpha < 1` 会被渲染器先合成成不透明色；只有 alpha=0（`"transparent"` 或 `#rrggbb00`）才不画背景。`#1e1a2900` 这种“有色 + alpha=0”的值就是利用这一点：原生填充跳过它，混色函数仍能读到 RGB。
- **旧结构仍可用**：2.3.0 同时接受旧版 `defs` + `theme`（内置 `synthwave84`、`lucent-orng` 就是这个结构）和 V2 的 `base` + `hue`。这里用旧结构，改动最小。
- **V1 → V2 映射**：`background` → `neutral.800/900` → `background.base`；`backgroundPanel` → `neutral.700` → `background.raised.base`；`backgroundElement` → `neutral.600` → `background.raised.high`；`backgroundMenu` 单独保留，并参与对话框兜底。
- **首页 prompt 卡片的底色**不是 `backgroundPanel`，而是 `decrease(background.raised.base)`：沿 neutral 色阶降一档，落到 `neutral.600`，也就是 `backgroundElement`。所以只把 panel 设透明时，卡片仍是一块实色。
- **顶部 tab 条会发黑**：顶部 tab 组件背景 = `Jr(background.base 或 action.primary.hovered, decrease(background.raised.base), 选中比例)`；`Jr` 只混合 RGB 并固定 alpha=255。`background` 和 `backgroundElement` 都是 `transparent`（RGB #000000）时，混出来就是纯黑。只改 `backgroundPanel` 修不到顶部条（那是另一套侧边 tab）。修复：`background`、`backgroundPanel`、`backgroundElement` 统一用 `#1e1a2900`（wave84 RGB + alpha 0）——原生填充看到 alpha=0 仍然透明，混色函数看到 RGB 就得到 `#1e1a29`。tab 条因此不能真透明，只能换成同色系深紫。
- **对话框**：解析器在 `backgroundPanel` 不是全不透明时，会从 panel/menu/element/background 里取第一个 alpha>0 的颜色，并把 alpha 强制成 255。`backgroundMenu` 是 `#1e1a29cc`，所以弹窗是实底 `#1e1a29`，这是预期行为。

#### 3. 实现

文件：`~/.config/opencode/themes/lucent-wave84.json`

```sh
mkdir -p ~/.config/opencode/themes
# 写入主题 JSON
jq -e . ~/.config/opencode/themes/lucent-wave84.json >/dev/null && echo OK
```

主题结构：`defs` 放颜色变量，`theme` 放 dark/light 两套映射。关键字段：

| token | dark 值 | 作用 |
|---|---|---|
| `background` | `#1e1a2900` | 主背景；alpha=0 透明，RGB 供顶部 tab 混色 |
| `backgroundPanel` | `#1e1a2900` | 侧边栏 / raised.base；alpha=0 保持透明 |
| `backgroundElement` | `#1e1a2900` | prompt 卡片 / raised.high / 顶部 tab 选中色；alpha=0 保持透明 |
| `backgroundMenu` | `#1e1a29cc` | 菜单；同时决定弹窗实底 RGB |
| `diffAddedBg` / `diffRemovedBg` | `#1a3a2a80` / `#3a1a2a80` | diff 50% 色块 |
| `diffContextBg` | `transparent` | diff 上下文不涂色 |
| `border` | `#495495` | 常规边框 |
| `borderSubtle` | `#241b2fcc` | 弱边框 |
| `selectedListItemText` | `#0a0a0a` | 选中项文字（primary 青底） |

`defs` 里的粉/青/紫/黄/绿/红沿用 `synthwave84`：`#ff7edb`、`#36f9f6`、`#b084eb`、`#fede5d`、`#72f1b8`、`#fe4450`；前景 `#ffffff`，弱文字 `#848bbd`。完整文件以磁盘版本为准，重建时按上表 + 这组色值即可。

切换到主题（`~/.config/opencode/cli.json`）：

```json
{
  "theme": {
    "name": "lucent-wave84"
  }
}
```

- 主题文件只在 TUI **启动时**扫描，新增/修改后必须重开 `opencode`；`cli.json` 是热重载。
- 不碰 kitty 的 `background_opacity`，也不给 opencode 单独加窗口 opacity rule：现有 `terminals → opacity 1.0 override` 就是让 kitty 自己控制透明度，叠加窗口透明会把文字一起变淡。

#### 4. 验证

```sh
# 不进 cli.json 也能试
OPENCODE_CLI_CONFIG_CONTENT='{"theme":{"name":"lucent-wave84"}}' opencode
```

- 重开 TUI → `Ctrl+P` → **Open settings** → **Theme**，或 `/themes`，列表里应有 `lucent-wave84`。
- 实测 2026-11-18：首页 prompt 卡片已确认透出模糊背景；侧边栏、工具输出、悬停行使用同一组 `raised` token，预期同样透明（未逐项截图）；对话框为实底 `#1e1a29`；diff 靠 50% 色块和 +/- 仍可区分。
- 顶部 tab 条：需要 `background`、`backgroundPanel`、`backgroundElement` 三个都设为 `#1e1a2900`；顶部条由 `background.base` 与 `decrease(raised.base)` 混色，预期 `#1e1a29`（wave84 深紫），不再是纯黑。待重启确认。

#### 5. 调参

| 症状 | 改哪里 |
|---|---|
| 悬停行/工具输出需要底色 | `backgroundElement` 改回 `#2a2139`（实底，prompt 卡片也会跟着变实） |
| 菜单太透 | `backgroundMenu` 的 `cc` → `e6` |
| tab 条颜色 | 改 `panelInk` 的 RGB（`#1e1a29` → `#2a2139`），alpha 保持 `00`；它同时供 `background`/`backgroundPanel`/`backgroundElement` 使用 |
| diff 色块太重 | `glassAdded` / `glassRemoved` 的 `80` 调到 `4d` 或 `transparent` |
| 侧边栏文字发灰 | `textMuted` 从 `#848bbd` 换成 kitty 的 `#a9aefe` |
| 边框太硬 | `border` 加 alpha（但注意不会真透明，只会变深） |

#### 6. 风险与坑

- 只有 alpha=0（`"transparent"` 或 `#rrggbb00`）是真透明；不要用 `0 < alpha < 1` 的 `#rrggbbaa` 做“半透明面板”，会被合成成实色。
- `backgroundElement` 和 `raised.high` 共用，悬停/选中/工具输出会一起透明；需要底色时只能整体改回实色，prompt 卡片也会变实。
- tab 条依赖 `Jr` 混色时忽略 alpha 的行为：`background`、`backgroundPanel`、`backgroundElement` 必须保留 `#1e1a2900` 这种“有色但 alpha=0”的值。若未来 TUI 改成 alpha 感知混色，tab 条可能又变透明或变色，需要重调。
- 旧版 `defs` + `theme` 结构是 2.3.0 的兼容路径；未来若只保留 V2 结构，需要迁移成 `base` + `hue`。
- 自定义主题文件被删除或名字不匹配时，`theme.name` 会找不到；先把 `theme.name` 改回 `synthwave84`。

#### 7. 回滚

```sh
cp -a ~/.config/opencode/cli.json.bak.2026-11-18-1129 ~/.config/opencode/cli.json
# 或只把 theme.name 改回 synthwave84
```

## 二、验证

- 输入文字按 **Enter** → 发送；
- 再输入文字按 **Ctrl+Enter** → 也发送；
- 按 **Shift+Enter** 或 **Alt+Enter** → 换行；
- 自动补全弹窗打开时，Enter 仍由 `prompt.autocomplete.select` 先接管，选中补全项而不是发送；这是原有行为。

## 三、坑

- 如果终端不区分 Ctrl+Enter（把它当普通 Enter 发 `\r`），结果仍是发送，不会出错，只是没有“两个键”的区分意义；kitty 下通常能区分。
- 之前尝试过“Enter 换行、Ctrl+Enter 发送”，结果把 `input.submit` 改成只留 `ctrl+return`，导致 Enter 不发送；现在已改回双发送。
- 主题被重置时，检查 `cli.json` 是否被覆盖；当前 `theme.name` 是 `lucent-wave84`（自定义主题文件在 `~/.config/opencode/themes/`）。
- 删掉自定义主题文件后，`theme.name` 会回退到内置主题；如果 TUI 报找不到主题，先把 `theme.name` 改回 `synthwave84`。
- 主题的 alpha/透明规则见上面「实现方案」第 2 节：只有 `"transparent"` 是真透出。
- 回滚：删掉 `keybinds` 整段即恢复默认（Enter 发送、Ctrl+Enter 换行）。

## 四、长期记忆

- 当前对话会记得；会话记录存在 `~/.local/share/opencode/opencode.db`，但新会话不会自动读取旧对话。
- OpenCode 的长期规则机制是 `AGENTS.md`：每次会话启动加载全局/工作区各级 `AGENTS.md`。
- 所以“以后都按这个习惯”要写进 `~/AGENTS.md`，不要指望模型自动记住。
- 如果需要检索历史对话，需要额外接 MCP memory 或插件；目前没有。

## 五、本次相关的行为规则

- 用户指定 Fn+R 时，Linux 收不到 Fn，正确做法是说明限制并询问替代键，而不是擅自改成 `Super+Shift+R`。
- 这条教训已写进 `AGENTS.md` 的“不要擅自替换用户指定方案”相关规则。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-16](../日志/2026-11-16.md)
- [2026-11-18](../日志/2026-11-18.md)
- [Hyprland Lua 配置](../桌面/Hyprland%20Lua%20配置.md)
- [内屏刷新率与功耗](../显示/内屏刷新率与功耗.md)
- session：`ses_e1afe6066ffeJOXd1biMXt0WDH`、`ses_e1ff13961ffelLzwDiH2sZKEGw`、`ses_e1357874fffe8OQi8Y4l5M5ge0`
