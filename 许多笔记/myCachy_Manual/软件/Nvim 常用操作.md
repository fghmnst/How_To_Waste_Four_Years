---
date: 2026-11-18
updated: 2026-11-18 11:54
tags: [cachyos, 软件, neovim, 快捷键]
status: 持续维护
session: ses_e1372749cffekBKxDFYSRns9aG
---

# Nvim 常用操作

> [!tip] 先记三条
> 1. `<Space>` 是 leader；不知道下一步按什么，就按 `<Space>` 停半秒看 which-key。
> 2. 查当前 buffer 的键位：`<Space>?`；搜索全部键位：`<Space>sk`。
> 3. 保存/退出：`<Space>w` 或 `:w`；`:q`、`:wq`；`<Space>qq` 退出全部。

## 0. 当前环境基线

| 项 | 值 |
|---|---|
| 版本 | nvim 0.12.6 + LazyVim 16.0.2 |
| 配置 | `~/.config/nvim`（自定义在 `lua/config/`、`lua/plugins/`） |
| 补全 | blink.cmp：菜单 5 行，Tab/Enter 接受首个，↑/↓ 选择 |
| LSP | clangd（C/C++）、pyright + ruff（Python） |
| 调试 | codelldb（C/C++）、debugpy（Python） |
| Git | lazygit + gitsigns |
| 拼写 | markdown 开启，`spelllang = { "en", "cjk" }`，中文不标红 |

键位以当前配置为准；升级 LazyVim 后可能有变化，用 `<Space>sk` 查。

## 1. 模式与保存退出

| 操作 | 键 |
|---|---|
| 进入插入 | `i`（光标前）/ `a`（光标后）/ `I`（行首）/ `A`（行尾）/ `o`（下方新行）/ `O`（上方新行） |
| 回普通模式 | `Esc` |
| 保存 | `<Space>w`（会等 300ms，见下方说明）；`:w`；`<C-s>` 也有映射，但终端可能拦截 |
| 退出 | `:q`；不保存 `:q!`；保存并退出 `:wq` 或 `ZZ` |
| 退出全部 | `<Space>qq` |
| 另存/打开 | `:w 文件名`、`:e 文件名` |

> `<Space>w` 同时是窗口前缀（`wd`/`wm`），单独按会等 `timeoutlen`（300ms）再保存；连续按 `<Space>wd`/`<Space>wm` 不受影响。要立刻保存用 `:w`。

## 2. 移动与编辑（Vim 基础）

| 操作 | 键 |
|---|---|
| 上下左右 | `h` `j` `k` `l` |
| 按词移动 | `w` / `b` / `e` |
| 行首/行尾 | `0` / `$` |
| 文件头/尾 | `gg` / `G` |
| 上/下半页 | `<C-u>` / `<C-d>` |
| 跳到匹配括号 | `%` |
| 删除/复制/粘贴 | `dd` / `yy` / `p`（`P` 粘到前面） |
| 删除到行尾 | `D`；改到行尾 `C` |
| 撤销/重做 | `u` / `<C-r>`（undofile 开启，重开文件也能撤销） |
| 合并下一行 | `J` |
| 缩进 | `>>` / `<<`；可视模式 `>` / `<` |
| 大小写 | `gu` / `gU` + 动作 |
| 注释 | `gcc` 当前行；`gc` + 动作；`gcO` 上方加注释、`gco` 下方加注释 |
| 可视模式 | `v` 字符 / `V` 行 / `<C-v>` 块 |
| 文本对象 | `ciw` 改词、`ci"` 改引号内、`ci(` 改括号内、`dap` 删段落 |
| 复制到系统剪贴板 | 默认 `y` 已同步（`clipboard=unnamedplus`）；`"+y` 也可 |

> `s` 在当前配置里是 **Flash 跳转**，不是 Vim 的替换字符；替换用 `:s`。

## 3. 搜索与替换

| 操作 | 键 |
|---|---|
| 向下/向上搜 | `/关键词` / `?关键词` |
| 下一个/上一个 | `n` / `N` |
| 搜光标下单词 | `*` |
| 清除高亮 | `<Esc>` |
| 当前行替换 | `:s/old/new/g` |
| 全文件替换 | `:%s/old/new/g`；确认版 `:%s/old/new/gc` |
| 可视选区替换 | 选中后 `:s/old/new/g` |
| 项目内搜索替换 | `<Space>sr`（grug-far） |
| 项目内 grep | `<Space>sg`（根目录）/ `<Space>sG`（当前目录） |
| 搜光标下单词（项目） | `<Space>sw`（根目录）/ `<Space>sW`（当前目录） |
| 只搜已打开 buffer | `<Space>sB` |
| 搜索历史/寄存器 | `<Space>s/` / `<Space>s"` |

## 4. 文件、缓冲区、窗口、标签

| 操作 | 键 |
|---|---|
| 找文件（根目录） | `<Space><Space>` 或 `<Space>ff` |
| 找文件（当前目录） | `<Space>fF` |
| 最近文件 | `<Space>fr` |
| Git 内文件 | `<Space>fg` |
| 文件树 | `<Space>e`（根）/ `<Space>E`（当前目录） |
| 新建文件 | `<Space>fn` |
| 缓冲区列表 | `<Space>,` |
| 切换缓冲区 | `<Space>bb`；上一个/下一个 `H` / `L` |
| 关闭缓冲区 | `<Space>bd`；关其他 `<Space>bo` |
| 分屏 | `<Space>-` 下分 / `<Space>\|` 右分 |
| 窗口间跳转 | `<C-h>` `<C-j>` `<C-k>` `<C-l>` |
| 调整窗口大小 | `<C-Left/Right/Up/Down>` |
| 关闭窗口 | `<Space>wd` |
| 放大当前窗口 | `<Space>wm` |
| 新标签页 | `<Space><Tab><Tab>` |
| 下一个/上一个标签 | `<Space><Tab>]` / `<Space><Tab>[` |
| 关闭标签 | `<Space><Tab>d` |

> `H` / `L` 在这里是“上一个/下一个缓冲区”，不是屏幕顶部/底部。

## 5. 补全（blink.cmp，已按你的要求定制）

| 操作 | 键 |
|---|---|
| 接受高亮项 | `Tab` 或 `Enter` |
| 上下选择 | `↑` / `↓`；也可 `<C-p>` / `<C-n>` |
| 取消补全 | `<C-e>` |
| 手动唤出 | `<C-space>` |
| 跳到下一个片段占位符 | 菜单关闭后按 `Tab` |

- 菜单竖向最多 **5 行**，第 6 个候选起按 `↓` 滚动；到底不循环。
- 第一个候选默认已高亮；Tab/Enter 直接接受。
- 菜单打开时 `Enter` 是“接受补全”，不是换行；要换行先 `<C-e>`。
- 函数补全接受后，`Tab` 可跳参数占位符（clangd 已启用 placeholders）。

## 6. LSP / 代码操作

| 操作 | 键 |
|---|---|
| 跳定义 | `gd` |
| 跳声明 | `gD` |
| 跳实现 | `gI` |
| 跳类型定义 | `gy` |
| 查引用 | `gr` |
| 悬停文档 | `K` |
| 函数签名 | `gK`；插入模式 `<C-k>` |
| 代码操作（修复/导入） | `<Space>ca` |
| 重命名符号 | `<Space>cr` |
| 格式化 | `<Space>cf`（普通/可视）；注入语言 `cF` |
| 当前行诊断 | `<Space>cd` |
| 文档符号 | `<Space>cs` |
| 引用/定义列表 | `<Space>cS` |
| LSP 信息 | `<Space>cl` |

诊断与提示：

| 操作 | 键 |
|---|---|
| 下/上一条诊断 | `]d` / `[d` |
| 下/上一条错误 | `]e` / `[e` |
| 下/上一条警告 | `]w` / `[w` |
| 全部诊断列表 | `<Space>xx`；当前 buffer `<Space>xX` |
| 诊断 picker | `<Space>sd`；当前 buffer `<Space>sD` |
| 开关行内提示 | `<Space>uh` |
| 开关诊断显示 | `<Space>ud` |

> 无 LSP 的 buffer 里 `gd` 是 gitsigns 的“看 hunk diff”；LSP 附加后会被 buffer 局部映射覆盖为“跳定义”。

## 7. Git

| 操作 | 键 |
|---|---|
| lazygit（仓库根） | `<Space>gg` |
| lazygit（当前目录） | `<Space>gG` |
| Git 状态 | `<Space>gs` |
| Git log（根/当前） | `<Space>gl` / `<Space>gL` |
| 当前行 blame | `<Space>gb` |
| 当前文件历史 | `<Space>gf` |
| 当前文件 hunk diff | `gd`（无 LSP 时；有 LSP 时 `gd` 是跳定义） |
| 浏览器打开 / 复制链接 | `<Space>gB` / `<Space>gY` |
| 暂存 hunk | `<Space>ghs` |
| 撤销 hunk | `<Space>ghr` |
| 预览 hunk | `<Space>ghp` |
| hunk 间跳转 | `]h` / `[h` |

lazygit 内部常用键：`?` 帮助、`<space>` 暂存、`a` 全暂存、`c` 提交、`A` amend、`P` 推送、`p` 拉取、`e` 用 nvim 打开、`<tab>` 切面板、`q` 退出。

## 8. 调试（DAP）

| 操作 | 键 |
|---|---|
| 切换断点 | `<Space>db` |
| 条件断点 | `<Space>dB` |
| 启动/继续 | `<Space>dc` |
| 带参数启动 | `<Space>da` |
| 单步跳过 | `<Space>dO` |
| 单步进入 | `<Space>di` |
| 单步跳出 | `<Space>do` |
| 运行到光标 | `<Space>dC` |
| 暂停 | `<Space>dP` |
| 结束会话 | `<Space>dt` |
| 开关调试 UI | `<Space>du` |
| REPL | `<Space>dr` |
| 求值 | `<Space>de` |
| 变量悬浮 | `<Space>dw` |

C/C++：

```bash
gcc -g -O0 -o /tmp/demo /tmp/demo.c
```

打开源码 → `<Space>db` 打断点 → `<Space>dc` → 输入 `/tmp/demo`。

Python：打开 `.py` → `<Space>db` → `<Space>dc` → 选 `Launch file`。

## 9. 终端、文件树、会话、通知

| 操作 | 键 |
|---|---|
| 浮动终端（根/当前） | `<Space>ft` / `<Space>fT` |
| 开关终端 | `<C-/>` 或 `<C-_>` |
| 文件树 | `<Space>e` / `<Space>E` |
| 恢复会话 | `<Space>qs` |
| 恢复上次会话 | `<Space>ql` |
| 选择会话 | `<Space>qS` |
| 当前会话不保存 | `<Space>qd` |
| 通知历史 | `<Space>n` |
| 清空通知 | `<Space>un` |

终端 buffer 里：`<Esc><Esc>` 或 `<C-\><C-n>` 回普通模式，`i` 回终端输入，`q` 隐藏浮窗。

## 10. Markdown 与中文

| 操作 | 键/命令 |
|---|---|
| 开关拼写检查 | `<Space>us` |
| 下/上一个拼写错误 | `]s` / `[s` |
| 拼写建议 | `z=` |
| 把词加入词典 | `zg` |
| 标记为错误 | `zw` |
| 开关自动换行 | `<Space>uw` |
| 查看语法树 | `<Space>uI` 或 `:InspectTree` |

- `spelllang = { "en", "cjk" }`：中文不再标红，英文错词仍会标红。
- 如果中文又出现红波浪线，先查 `:set spelllang?` 是否包含 `cjk`。

## 11. 帮助与配置管理

| 操作 | 命令 |
|---|---|
| 帮助 | `:help`、`:help 主题` |
| 键位搜索 | `<Space>sk` |
| 当前 buffer 键位 | `<Space>?` |
| 健康检查 | `:LazyHealth`、`:checkhealth` |
| 插件管理 | `:Lazy`、`:Lazy sync` |
| 启用/关闭功能包 | `:LazyExtras` |
| 语言服务管理 | `:Mason` |
| 消息历史 | `:messages` |
| 重启 LSP | `:LspRestart`（只重启客户端） |

配置改动位置：

- 键位/选项：`~/.config/nvim/lua/config/keymaps.lua`、`options.lua`、`autocmds.lua`
- 插件覆盖：`~/.config/nvim/lua/plugins/*.lua`
- **不要**改 `~/.local/share/nvim/lazy/LazyVim/` 本体。

> 改了 `lua/plugins/lsp.lua` 这类 LSP 配置后，必须完全退出并重开 nvim；`:LspRestart` 不会重新读取配置。

## 12. 常见坑

- **`s` 不是替换**：当前是 Flash 跳转；替换用 `:s`。
- **`H`/`L` 是切 buffer**，不是屏幕顶部/底部。
- **`gd` 有歧义**：LSP 附加时是跳定义；没有 LSP 时是 git hunk diff。
- **补全菜单打开时 Enter 不换行**：先 `<C-e>` 取消。
- **`<C-s>` 保存可能被终端流控拦截**：优先 `<Space>w` 或 `:w`。
- **`<Space>w` 有 300ms 等待**：因为它同时是窗口前缀；急的时候直接用 `:w`。
- **C 文件结尾没有换行**曾导致 clangd 丢文档、刷 `-32602 non-added`；现在 clangd 用整篇同步，已规避。保存一次会自动补结尾换行。
- **同一个文件开多个 nvim** 会出现 swap 文件警告；确认没有另一个实例在改，再按提示处理。
- 中文标红是拼写检查，不是 LSP 错误；用 `<Space>us` 或检查 `spelllang`。

## 相关

- [00 索引](../00%20索引.md)
- [VS Code 与 LazyVim](VS%20Code%20与%20LazyVim.md)
- [2026-11-18](../日志/2026-11-18.md)
- session：`ses_e1372749cffekBKxDFYSRns9aG`
