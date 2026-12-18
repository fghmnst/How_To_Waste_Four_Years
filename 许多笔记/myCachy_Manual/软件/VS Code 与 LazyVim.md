---
date: 2026-11-17
updated: 2026-12-17 21:42
tags: [cachyos, 软件, vscode, neovim, lazyvim, lazygit]
status: 部分解决
---

# VS Code 与 LazyVim

> [!success] 结论
>
> | 需求 | 选择 | 说明 |
> |---|---|---|
> | lazygit | 仓库包 `0.66.3` | LazyVim 的 `<leader>gg` 靠它；不用 AUR |
> | LazyVim | `LazyVim/starter` 仓库 | 不是软件包；插件由 `lazy-lock.json` 锁版本 |
> | VS Code | AUR `visual-studio-code-bin`（主推）；仓库 `code`（备选） | 稳定版，x86_64，不要 Insiders |
>
> **2026-11-18 状态**：LazyVim 16.0.2 已装（32 个插件全在，`.git` 已删）；lazygit 0.66.3 已装已配；`EDITOR`/`VISUAL` 仍未设，改用 `git config --global core.editor nvim`。VS Code 1.146 仍未首次启动。
>
> **2026-11-19 00:36 状态**：VS Code 已首次启动（`~/.config/Code` 生成，当前窗口 class `com.microsoft.VSCode`，原生 Wayland）；Wayland/scale=2/fcitx5 待逐项验收。

## 当前环境判断

- CachyOS + Hyprland + Wayland + scale=2 + fcitx5。
- VS Code 1.146（2026-11-17 实装版本）：是否原生 Wayland **还没实测**；先用默认，输入法/窗口异常再按下面回退到 XWayland。
- 真正的风险点是**中文输入法**和**窗口装饰**，装完要实测。
- 你是从 Windows 迁生产环境，若需要 Microsoft Marketplace、Settings Sync、官方 Remote-SSH，只有微软品牌构建能用。

### 2026-11-17 深夜安装记录

```text
23:46  neovim 0.12.6-1.1
23:46  tree-sitter-cli 0.26.9-1.1
23:59  visual-studio-code-bin 1.146.0-1
```

- 以上来自 `/var/log/pacman.log`；安装命令见下面各节。
- 包已装，但 `~/.config/nvim`、`~/.config/Code` 都不存在：**还没 clone LazyVim，也还没首次启动 VS Code**。
- 下一步：clone `LazyVim/starter` → 设置 `EDITOR`/`VISUAL` → 实测 VS Code 的 fcitx5 中文输入。

## 一、VS Code

### 主方案：官方构建

```bash
paru -S visual-studio-code-bin
```

### 备选：仓库 Code-OSS

```bash
sudo pacman -S code
```

- `code` 是 Code-OSS，只带 Open VSX；微软专有扩展（C/C++、C# DevKit、Pylance 等）装不上或受限，官方 Remote-SSH 不工作。
- 两者都装 `/usr/bin/code`，**不能共存**，选一个。
- CachyOS 还提供 x86_64-v3 优化的 `code`，`pacman` 会自动选；`pacman -Si code` 可看实际仓库。

### 不建议

- **Insiders**：滚动预览，Wayland/Electron 回归问题先砸到它，生产环境不用。
- **官网 `.deb` / `.rpm`**：Arch 没有 dpkg/rpm 包管理，装了也没法正常升级。
- **官网 `.tar.gz`**：要手动解压、手动更新、手动建 desktop，不值得。
- **VSCodium**：除非非常在意遥测；同样没有微软 Marketplace。

### 风险与坑

1. **fcitx5 中文输入**：Wayland 原生 Electron 的 IME 支持时好时坏。验证：打开文件，`Ctrl+Space` 切 fcitx5 打中文。
   失败就在 `~/.config/code-flags.conf` 写一行回退到 XWayland：

   ```text
   --ozone-platform=x11
   ```

   scale=2 是整数缩放，XWayland 不会糊；这条文件对 `code` 和 `visual-studio-code-bin` 都生效。
2. **窗口装饰异常**：Hyprland 不画标题栏，VS Code 自己用 custom title bar，一般没事；浮窗缺装饰时再加：

   ```text
   --enable-features=WaylandWindowDecorations
   ```

3. **文件对话框**：Wayland 下走 portal；弹不出时确认 `xdg-desktop-portal-hyprland` 在跑。
4. **设置目录不同**：官方版 `~/.config/Code/` + `~/.vscode/`；`code` 是 `~/.config/Code - OSS/` + `~/.vscode-oss/`。从 Windows 迁设置别拷错。

### 验证

```bash
code --version
hyprctl clients
```

- 应显示 1.146.x + x64。
- 找 VS Code 窗口看 `xwayland: 0/1`；能用就不必强求原生，尤其输入法正常时。

### OS keyring 弹窗（2026-11-19 已解决）

第一次启动会弹“无法识别用于存储加密相关数据的 OS keyring”。原因是 Chromium/Electron 不认 `XDG_CURRENT_DESKTOP=Hyprland`，退回弱加密后端，不是缺 `gnome-keyring`。

```bash
printf '%s\n' '--password-store=gnome-libsecret' > ~/.config/code-flags.conf
```

完全退出后重启，密钥环里会出现 `Chromium Safe Storage`（`application=Code`）。不要点“使用较弱的加密”。细节与验证见 [OS keyring 与 Hyprland](../系统/OS%20keyring%20与%20Hyprland.md)。

## 二、lazygit

### 结论与现状

| 项 | 值 |
|---|---|
| 包 | 仓库 `lazygit 0.66.3-1.1`（`cachyos-extra-v3`），不是 AUR |
| 配置 | `~/.config/lazygit/config.yml`，只改 5 项 |
| 状态 | 2026-11-18 已装已配；独立运行与 nvim 内均可用 |

- 装它不只是为了终端 UI：LazyVim 的 `<leader>gg` / `<leader>gG` 在**启动时检测到 `lazygit` 二进制**才注册；没装就没有这两个键位。
- 本机**不需要装 `lazygit.nvim`**。LazyVim 16.0.2 用的是 `snacks.nvim` 内置的 lazygit 集成，自动做两件事：按当前 colorscheme 生成 lazygit 主题、把 `os.editPreset` 覆盖成 `nvim-remote`。

### 配置（2026-11-18 实装）

```yaml
gui:
  nerdFontsVersion: "3"   # Maple Mono NF CN 是 Nerd Font v3；显示方块就改成 ""
  colorScheme: dark
  sidePanelWidth: 0.3     # 默认 0.3333

os:
  editPreset: nvim        # 独立运行时 e 用 nvim 打开

update:
  method: never           # 升级交给 pacman

disableStartupPopups: true
```

为什么只有这几项：

- **剪贴板不用配**：lazygit 0.66 的剪贴板库在 `WAYLAND_DISPLAY` 存在时自动用 `wl-copy`/`wl-paste`，本机 `wl-clipboard` 已装。
- **主题不用配**：nvim 内由 snacks 生成；独立运行用默认绿边即可。lazygit 没有“主题名”，只有颜色键。
- **键位不用改**：默认就是 hjkl + `?` + `<space>` 暂存。

### 配置怎么被读取

- 独立运行：读 `~/.config/lazygit/config.yml`。
- nvim 内：snacks 先跑 `lazygit -cd` 找配置目录，把 `config.yml` 当**基础**配置，再追加自己生成的主题文件（后加载覆盖先加载）。所以 `editPreset` 在 nvim 内变成 `nvim-remote`，文件在当前 nvim 的新 tab 打开。
- 优先级实测：`lazygit -ucf A,B` 里 B 生效 → 确认“后加载覆盖”。

### 验证（2026-11-18 实测）

| 检查 | 命令 | 实测 |
|---|---|---|
| 版本 | `lazygit --version` | 0.66.3，binaryRelease |
| 配置被读取 | 在非仓库目录跑 `lazygit -ucf <本机 config>,<带 notARepository: quit 的文件>` | 立刻 `Error: must be run inside a git repository` |
| 剪贴板 | nvim 里 `:lua print(vim.fn['provider#clipboard#Executable']())` | `wl-copy` |
| nvim 键位 | `:lua print(vim.fn.maparg('<leader>gg','n',false,true).desc)` | `Lazygit (Root Dir)` |
| NVIM 传递 | `termopen` 子进程 `printf $NVIM` | `/run/user/1000/nvim.*`，`nvim-remote` 可用 |

### 坑

- `lazygit -c` 只打印**默认**配置（不合并用户配置），别拿它验证配置是否生效。
- 未知键不报错，会被静默忽略（实测加 `nonsenseFooBar: 1` 无任何提示）；键名只能对照 `docs/Config.md`，或 `grep -a <键名> /usr/bin/lazygit` 验存在。
- **空 `config.yml` 也合法**：2026-11-18 检查时文件是 0 字节，等于全默认；“能跑”不代表“配置对”。
- nvim 内按 `e` 会先给终端发 `q` 关闭浮窗，再在新 tab 打开文件；要回 lazygit 再按 `<leader>gg`。

## 三、LazyVim

### 先纠正预期

LazyVim **不是软件包，也没有“下载哪个版本”**：它是一套 Neovim 配置，官方安装方式是 clone `LazyVim/starter` 仓库；插件版本由 `lazy-lock.json` 锁定，升级靠 `:Lazy update`。所以“版本”实际取决于 Neovim。

- 仓库稳定版 Neovim `0.12.6`（截至 2026-11-17 会话），满足 LazyVim 要求（≥0.11.2 且带 LuaJIT）。
- **不要** `neovim-git` / `neovim-nightly-bin`；配置没问题时 nightly 只会添不确定性。

### 依赖现状（2026-11-18 复核）

| 已满足 | 缺失 |
|---|---|
| git、rg、fd、fzf、curl、gcc、make、unzip、wl-clipboard、`neovim 0.12.6`、`tree-sitter-cli 0.26.9`、`lazygit 0.66.3` | 可选：`nodejs`/`npm` |
| Maple Mono NF CN、kitty | — |

`tree-sitter-cli` 是 LazyVim 官方要求（nvim-treesitter 编译 parser 用），已安装。

### 安装（2026-11-18 已执行）

```bash
# 2026-11-17 已装 neovim、tree-sitter-cli；2026-11-18 补 lazygit
sudo pacman -S lazygit

# LazyVim starter：走 SSH 22 直连，比 https 走 Clash 稳
git clone git@github.com:LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git

nvim
```

实测：首次启动拉完 32 个插件并生成 `~/.config/nvim/lazy-lock.json`，LazyVim 版本 16.0.2。`.git` 已删：删的只是模板仓库历史，LazyVim 本体由 lazy.nvim 管理，`:Lazy update` 照常；要版本管理就自己 `git init` 推私有远端。

### 验证（2026-11-18 实测）

| 检查 | 命令 | 实测 |
|---|---|---|
| 版本 | `nvim --version` | 0.12.6 + LuaJIT |
| 插件齐全 | `lazy-lock.json` 32 条 ↔ `~/.local/share/nvim/lazy` 32 个目录 | 无缺失 |
| lazygit 键位 | `:lua print(vim.fn.maparg('<leader>gg','n',false,true).desc)` | `Lazygit (Root Dir)` |
| 剪贴板 provider | `:lua print(vim.fn['provider#clipboard#Executable']())` | `wl-copy` |
| 集成前提 | `termopen` 子进程读 `$NVIM` | 有值 → `nvim-remote` 可用 |

人工项（headless 验不了）：`:LazyHealth` 全绿、`:Mason` 能开、`<Space>ff` 找文件、`"+y` 进系统剪贴板、insert 打中文。

- `<leader>gg` 只在 nvim 启动时检测到 `lazygit` 才注册；先装 lazygit 再开 nvim，否则重启一次 nvim。
- LazyVim 16 的 git UI 是 `snacks.nvim` 的 lazygit 模块，**不是** `lazygit.nvim`；旧教程的插件名/键位会误导。
- `:LazyExtras` 目前为空（`lazyvim.json` 的 `extras: []`），按需再开，不要一次全开。

### 坑

- **GitHub 慢/断**：首次要拉大量插件；必要时给 git 设代理，或先确认终端能访问 GitHub。
- **没装 node/npm**：核心编辑不受影响，但 Mason 装 `pyright`、`vtsls`、`bashls` 会失败。要写 Python/TS 再补：

  ```bash
  sudo pacman -S nodejs npm
  ```

- **不要直接改 LazyVim 本体**：自定义写到 `~/.config/nvim/lua/plugins/`，否则升级冲突。
- **LSP/parser 首次安装需要网络和编译**，第一次打开大文件会慢几十秒，正常。
- `EDITOR`/`VISUAL` 仍未设：2026-11-18 只做了 `git config --global core.editor nvim`（够 `git commit` 和 lazygit 用）。全局导出 `EDITOR=nvim` 会连带 `visudo`/`sudoedit` 走 nvim，等真需要再设。
- `~/.config/nvim/lua/plugins/example.lua` 可留可删：文件头是 `if true then return {} end`，当前等于禁用，不会加载示例插件。

## 四、补全 / 语法检查 / 断点（2026-11-18 实装）

### 启用的 extras

`~/.config/nvim/lazyvim.json` 里加了：

```json
"extras": [
  "lazyvim.plugins.extras.dap.core",
  "lazyvim.plugins.extras.lang.clangd",
  "lazyvim.plugins.extras.lang.python"
]
```

带来 `nvim-dap`、`nvim-dap-ui`、`nvim-dap-virtual-text`、`nvim-dap-python`、`clangd_extensions.nvim`、`mason-nvim-dap.nvim`、`venv-selector.nvim` 等；`lazy-lock.json` 从 32 条增到 40 条。

### Mason 包（全部用户级，无 sudo）

| 包 | 版本 | 用途 | 占用 |
|---|---|---|---|
| `pyright` | npm 1.1.414 | Python LSP（补全/类型检查） | 34M |
| `ruff` | 0.17.5 | Python lint（F401/F821 等） | 25M |
| `debugpy` | pypi 1.8.22 | Python DAP（`debugpy-adapter`） | 35M |
| `codelldb` | v1.12.3 | C/C++ DAP | 165M |

- **clangd 不用 Mason**：`~/.config/nvim/lua/plugins/lsp.lua` 里 `clangd = { mason = false }`，用系统 `/usr/bin/clangd 23.1.5`；Mason 里没有第二份。

### blink 配置

`~/.config/nvim/lua/plugins/blink.lua`：

```lua
return {
  {
    "saghen/blink.cmp",
    opts = {
      completion = {
        menu = { max_height = 5 },
        list = { cycle = { from_top = false, from_bottom = false } },
      },
      keymap = {
        preset = "enter",
        ["<Tab>"] = { "select_and_accept", "snippet_forward", "fallback" },
        ["<CR>"] = { "select_and_accept", "fallback" },
        ["<Up>"] = { "select_prev", "fallback" },
        ["<Down>"] = { "select_next", "fallback" },
      },
    },
  },
}
```

- 竖向最多 5 个，第 6 个起按 `↓` 滚动；`cycle=false` 到底不绕回。
- Tab/Enter 都是“接受首个”（`select_and_accept` 找不到选中项时先选第一个）。
- 菜单关闭后 Tab 仍跳 snippet/缩进，Enter 仍换行；不想要补全时 `<C-e>` 取消。
- 实测合并后的配置：`max_height=5`、`preset=enter`、`<Tab>={select_and_accept,snippet_forward,fallback}`。

### 验证（2026-11-18 实测）

| 检查 | 方法 | 结果 |
|---|---|---|
| C 补全/LSP | headless 打开 `bad.c` | clangd 报 `Call to undeclared function`；treesitter parser=`c` |
| Python LSP | headless 打开 `bad.py` | pyright 报类型错误 + ruff 报 `os imported but unused`；parser=`python` |
| Python 调试 | headless 跑 `hello.py` | `debugpy-adapter` 启动，`exited code=0`、`terminated` |
| C 调试 | `gcc -g -O0` 后跑 codelldb | `exited code=0`、`terminated` |
| 键位 | `maparg` | `<leader>db`、`<leader>dc`、`<leader>du`、`<leader>dO` 已注册 |
| parsers | `site/parser/` | c、python、cpp、rst、ninja 都在 |
| 启动 | 连续两次 `nvim --headless +qa` | exit 0，无报错 |

> 待人工验收：菜单是否真的 5 行、Tab/Enter 手感、断点 UI 的视觉布局（headless 验不了 UI 外观）。

### 用法与坑

- 补全：`<Tab>` / `<Enter>` 接受首个，`↑`/`↓` 选择；输入过程中第一个候选默认已高亮。
- C 检查：项目根放 `compile_flags.txt`（如 `-std=c17 -Wall -Wextra -Iinclude`）或 `compile_commands.json`；否则跨文件头文件可能假报错。
- 调试 C：必须 `-g` 编译；`<leader>dc` 会提示输入可执行文件路径。
- 调试 Python：`<leader>dc` 选 `Launch file`；adapter 来自 Mason，debuggee 用系统 `python3`（已实测可行）。
- `lang.python` 会要求 `ninja` parser，首次下载可能因网络中断失败；清 `~/.cache/nvim/tree-sitter-ninja*` 后 `:TSInstall ninja` 可修复。
- Python 3.14 + pyright 1.1.414 实测正常；若以后报解析错，在 `lua/config/options.lua` 设 `vim.g.lazyvim_python_lsp = "basedpyright"`。
- **clangd 一编辑就报 `-32602 non-added`（2026-11-18 修复）**：C 文件最后一行为 `}`、无结尾换行（`eol=false`）时，Neovim 的增量同步与 clangd 的行数会失步；日志先出现 `Failed to update ... Line value is out of range (24)`，随后所有请求都报 `trying to get AST for non-added document`，LSP 没有重新同步机制，不会自愈。
  修复：`lua/plugins/lsp.lua` 给 clangd 设 `flags.allow_incremental_sync = false`（整篇同步），并把 `--function-arg-placeholders` 改成 `--function-arg-placeholders=1`（clangd 23 要求带布尔值）。实测 `inc_sync=false`、启动 argv 正确、EOF 插入后 `documentSymbol` 正常。
- 注意：**改完必须完全退出并重开 nvim**；`:LspRestart` 只会用进程里已加载的旧配置重启客户端，不会重新读 `lua/plugins/lsp.lua`。
- clangd 23 仍会在 `lsp.log` 里提示 `offsetEncoding capability is a deprecated clangd extension`；实测仍协商为 utf-16（client `offset_encoding=utf-16`、server `positionEncoding=utf-16`），不影响使用，等 clangd 24 再迁移到标准 `positionEncodings`。
- **中文 markdown 满屏红波浪线（2026-11-18 修复，2026-11-20 改为全关）**：LazyVim 对 markdown 打开 `spell`，默认 `spelllang = { "en" }`，CJK 字符会被当成拼写错误。`lua/config/options.lua` 加 `vim.opt.spelllang = { "en", "cjk" }` 只解决了中文；英文仍会标红，于是 2026-11-20 直接关掉拼写检查，见下一节「关闭拼写检查」。
- 回滚：删 `lua/plugins/blink.lua`、`lua/plugins/lsp.lua`；`:LazyExtras` 关掉三项；`:MasonUninstall pyright ruff debugpy codelldb`。`lsp.lua` 与 `options.lua` 的备份在 `*.bak.2026-11-18-1147`。

### 诊断显示时机与底部进度提示（2026-11-19 修改）

- **现象**：插入模式打字时，屏幕底部反复闪出一行 ruff/pyright 的进度小字，看起来像“边打字边检查”。
- **根因**：那是 `noice.nvim` 的 LSP progress（`lsp.progress.view = "mini"`，`throttle = 1000/10`），不是语法错误提示。真正的诊断由 `vim.diagnostic.config().update_in_insert` 控制，LazyVim 默认已是 `false`：插入模式不刷新，退出插入模式（Esc）后一次性显示。`nvim-lint` 的触发事件是 `BufWritePost/BufReadPost/InsertLeave`，也不是打字时实时跑。
- **改动**：
  - 新建 `~/.config/nvim/lua/plugins/noice.lua`，设 `opts.lsp.progress.enabled = false`。
  - `~/.config/nvim/lua/plugins/lsp.lua` 显式写 `diagnostics.update_in_insert = false`（语义声明，防止以后被升级或其他插件覆盖）。
- **验证（2026-11-19 实测）**：
  - lazy 合并后的 opts：`progress.enabled=false`、`view=mini`，LazyVim 的 `routes/presets/lsp.override` 仍在。
  - headless 打开 `.py`（1 个 LSP client）：`vim.diagnostic.config().update_in_insert == false`。
  - 人工验收待做：重开 nvim，插入模式输入不再出现底部进度小字；Esc 后波浪线/状态栏计数一次性更新。
- **坑**：
  - 这是全局关闭，clangd 首次索引的进度也看不到；不影响诊断、补全、格式化。
  - 不要把 ruff 改成 `lint.run = "onSave"`：ruff 只有 `onType` / `onSave`，改 `onSave` 后 Esc 不会产生最新错误，只有保存才检查。
  - 改完必须完全退出并重开 nvim（noice 在 VeryLazy 阶段 setup，`:Lazy reload` 不保证重跑）。
- **回滚**：删 `lua/plugins/noice.lua`；`lsp.lua` 用 `lsp.lua.bak.2026-11-19-0815` 恢复（或删掉 `diagnostics` 段）。

### 关闭拼写检查（2026-11-20）

- **现象**：打开 `.md`，英文单词下面有红色波浪线；中文不标红（`spelllang` 已含 `cjk`）。
- **根因**：LazyVim 的 `lua/lazyvim/config/autocmds.lua` 里 `lazyvim_wrap_spell` 这个 augroup 会给 `text`、`plaintex`、`typst`、`gitcommit`、`markdown` 五种 FileType 设 `vim.opt_local.spell = true`（连带 `wrap = true`）。`spelllang` 只决定检查哪门语言，**不是开关**。
- **改动**：`~/.config/nvim/lua/config/autocmds.lua` 追加一个 FileType autocmd（group `user_no_spell`），对同样五种 FileType 设 `vim.opt_local.spell = false`，保留 `wrap`。
  - 生效原理：`lazyvim/config/init.lua:296-300` 先加载 `lazyvim.config.autocmds`、再加载用户的 `config.autocmds`；两条同事件 autocmd 按注册顺序执行，用户这条最后把 `spell` 改回 `false`。
  - 没有用 `nvim_del_augroup_by_name("lazyvim_wrap_spell")`：那样会连 `wrap`（自动换行）一起关掉。
- **验证（2026-11-20 实测）**：
  - `nvim --headless -i NONE t.md` → `ft=markdown spell=false wrap=true`。
  - `nvim --headless -i NONE t.txt` → `ft=text spell=false wrap=true`。
  - 注意不能用 `vim.bo.spell` 查：`spell` 是 **window-local**，要 `:setlocal spell?` 或 `:lua =vim.wo.spell`。
- **坑**：
  - headless 里 `-c 'edit x.md'` 测得 `wrap=false` 是假象：`argc=0` 时 LazyVim 把 autocmds 推迟到 `VeryLazy` 才加载，而 `-c` 在那之前执行；真实交互不受影响。
  - 已经打开的旧 buffer 不会自己变，`:setlocal nospell` 或重开文件。
  - `<leader>us` 只是当前窗口的临时开关（Snacks toggle 用 `local` scope）；想对单个文件开拼写就用它或 `:setlocal spell`。
  - `options.lua` 的 `spelllang = { "en", "cjk" }` 现在是无作用兜底，留着无妨。
- **回滚**：删掉 `lua/config/autocmds.lua` 里的 `user_no_spell` 段；或恢复 `autocmds.lua.bak.2026-11-20-2138`。

### 文件树/文件搜索显示隐藏文件（.gitignore）（2026-12-17）

- **现象**：snacks 的 explorer 与文件搜索默认过滤 `.` 开头文件，`.gitignore`、`.latexmkrc` 看不到（此前 2026-12-03 已设 explorer `ignored = true` 显示被 gitignore 的条目，但 hidden 仍过滤）。
- **改动**：`~/.config/nvim/lua/plugins/snacks.lua` 的 `picker.sources`：
  - `explorer`：`hidden = true`、`ignored = true`（文件树显示 `.gitignore` 等隐藏文件，仍显示被 gitignore 的条目）。
  - `files`：`hidden = true`（`<leader><space>` / `<leader>ff` 文件搜索也能搜到隐藏文件；`ignored` 保持 `false`，`build/` 等被 gitignore 的条目不出现；`.git` 目录仍由 fd/rg 默认参数排除）。
- **验证（2026-12-17 实测）**：
  - headless 读 snacks 合并后配置：`explorer hidden=true ignored=true`，`files hidden=true ignored=false`。
  - 在示例项目的 `latex/` 下按 files 源参数跑 `fd --type f --type l --color never -E .git --hidden`，输出含 `.gitignore`、`.latexmkrc`。
  - headless 打开 `.gitignore` → `filetype=gitignore`（原生识别，无需额外插件）。
- **坑**：snacks 配置启动时加载，**改完要完全退出并重开 nvim**；文件搜索里会多出其他 dotfiles，如只想文件树显示可把 `files.hidden` 去掉。
- **回滚**：恢复 `~/.config/nvim/lua/plugins/snacks.lua.bak.2026-12-17-2132`。

## 五、nvim 能代替 VS Code 吗？

**能替代大部分，但不能无痛全面替代。** 你的用法（终端 + 配置文件 + 脚本 + 少量项目代码）nvim 完全够，而且启动快、Wayland 下输入法更稳；但 Jupyter、Java/C#、Remote-SSH、重度 GUI 扩展，VS Code 仍明显省事。

| 场景 | nvim | 说明 |
|---|---|---|
| 改配置、shell/Python 脚本、看日志、Git | ✅ 完全能 | lazygit、fzf-lua、终端集成顺 |
| C/C++ | ✅ 能 | 已装 `clangd` + `gdb`；断点调试要配 nvim-dap + codelldb |
| Python | ✅ 能 | basedpyright + ruff，Mason 走 pip，不需要 node |
| 前端/TS/JS | ⚠️ 要补 node | vtsls、eslint 走 npm；GUI 扩展不如 VS Code |
| Java/C#/Kotlin | ❌ 不推荐 | LazyVim 支持弱，VS Code/IDEA 更省事 |
| Jupyter/Notebook | ❌ 不推荐 | molten.nvim 能跑，体验差距大 |
| Remote-SSH / 容器 / 大 monorepo | ❌ VS Code 更稳 | 官方 Remote-SSH 只认微软构建 |
| Live Share、数据库 GUI、REST 客户端 | ⚠️ 有替代 | 要自己配 |

### 三条路线

- **A. 混合（推荐）**：VS Code 官方版 + LazyVim 并存；日常小改用 nvim，重型项目/调试/远程用 VS Code。想统一按键，可在 VS Code 装 `vscode-neovim`。
  - 坑：`vscode-neovim` 要用**独立的最小 init**，不要加载 LazyVim，否则状态栏/UI 插件会打架；它不继承 LazyVim 的 LSP/补全。
- **B. 纯 nvim（1–2 周磨合）**：补 `nodejs/npm`，`:LazyExtras` 开 `dap.core`、`lang.python`、`lang.clangd`，`:Mason` 装 codelldb/debugpy。C/C++ 条件最好，clangd 已就位。
- **C. 纯 VS Code + Vim 插件**：成本最低，按键不如 LazyVim 纯正，适合“只想少折腾”的过渡期。

### 怎么判断

用两周记录：**每天因为编辑器不顺、切回 VS Code 的次数**。

- 每天 > 3 次 → 保持混合。
- 每天 < 1 次，且工作主要在终端 → 可以纯 nvim。
- 验收：C 文件有补全/跳转/报错；能下断点；中文输入在 insert/normal 切换不炸；`:LazyHealth` 全绿；`"+y` 能进系统剪贴板。

### 可选：中文输入小补丁

如果确认用 nvim，退出插入模式时自动切回英文：

```lua
vim.api.nvim_create_autocmd("InsertLeave", {
  callback = function() vim.fn.system("fcitx5-remote -c") end,
})
```

`fcitx5-remote` 已有；代价是每次退出插入模式起一个进程，量很小。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-17](../日志/2026-11-17.md)
- [2026-11-18](../日志/2026-11-18.md)
- [Obsidian](Obsidian.md)
- [Chrome 与 Wayland](Chrome%20与%20Wayland.md)
- [Nvim 常用操作](Nvim%20常用操作.md)
- session：`ses_e17fef263ffeDsCWSOFaG7ynjn`（2026-11-17 13:35–13:42）、`ses_e15d2d0b5ffesLORudauIRht8f`（2026-11-17 23:43）、`ses_e1372749cffekBKxDFYSRns9aG`（2026-11-18 10:55 起：LazyVim/lazygit 实装与配置补齐）、`ses_e0edde132ffeGsKavBUe9QUPMy`（2026-11-19 08:15：诊断显示时机/noice 进度）
