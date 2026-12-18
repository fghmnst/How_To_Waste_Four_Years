---
date: 2026-11-15
updated: 2026-11-17 14:50
tags: [cachyos, 输入法, fcitx5, wayland, noctalia]
status: 部分解决
session: ses_e221cc717ffevD1QdUjlj1eqT6, ses_e1e341b4bffeo33PtCtxPxIH9P, ses_e1e32d135ffe5k8NL0KpW8sNWT
---

# fcitx5 输入法与主题

> [!success] 结论
> 当前输入法链路正常：`fcitx5 + fcitx5-pinyin + zhwiki`，桌面用 `breeze-opaque-dark-purple` 主题，Noctalia 的 fcitx5 用户模板已禁用，主题不会再被重启改回 `noctalia`。
>
> 还有两件事没清干净：**登录瞬间的重复启动**（`autostart.lua` 仍有 `fcitx5 -d --replace`）和 **`QT_IM_MODULE=fcitx` 仍被导出**（GTK 已注释）。当前只有一个 fcitx5 进程，但配置层面不是最干净状态。

## 当前状态

| 项目 | 当前值 |
|---|---|
| 进程 | `fcitx5 -d --replace`，单实例，RSS 约 408 MB |
| 主题 | `~/.config/fcitx5/conf/classicui.conf`：`Theme=breeze-opaque-dark-purple`、`DarkTheme=breeze-opaque-dark-purple`、`UseDarkTheme=True` |
| Noctalia 模板 | `[theme.templates.user.fcitx5] enabled = false` |
| 环境变量 | `~/.config/uwsm/env`：`GTK_IM_MODULE` 已注释；`QT_IM_MODULE=fcitx`、`XMODIFIERS=@im=fcitx`、`SDL_IM_MODULE=fcitx` 保留 |
| 服务 | `app-org.fcitx.Fcitx5@autostart.service` 当前 inactive；实际由 Hyprland autostart 启动 |
| 词典 | `fcitx5-pinyin-zhwiki 1:0.3.1.20261018-1` |

## 一、反复弹出的 GTK/QT 通知

### 现象

fcitx5 启动后反复提示：

```text
Detect GTK_IM_MODULE and QT_IM_MODULE being set and Wayland Input method frontend is working.
It is recommended to unset GTK_IM_MODULE and use Wayland input method frontend instead.
```

### 根因

- 文案来自 `/usr/lib/fcitx5/libwayland.so` 的 `waylandmodule.cpp`，启动时自检环境。
- `~/.config/uwsm/env` 里原本导出了 `GTK_IM_MODULE=fcitx` 和 `QT_IM_MODULE=fcitx`，fcitx5 进程继承后触发提示。
- 这不是错误，也不影响输入；但会反复弹。

### 已做

- `~/.config/uwsm/env` 中注释掉 `GTK_IM_MODULE`：

```bash
# export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export SDL_IM_MODULE=fcitx
```

- 保留 `XMODIFIERS`（XWayland 程序靠 XIM）和 `SDL_IM_MODULE`（游戏）。
- 当前会话的 systemd 用户环境曾用 `systemctl --user unset-environment GTK_IM_MODULE QT_IM_MODULE` 清理。

### 现状与代价

- `GTK_IM_MODULE` 已取消；`QT_IM_MODULE` 仍保留。若通知再次出现，下一步才是评估取消 QT。
- **GTK3 / X11 程序可能失去中文输入**（例如 `wechat-universal`）。这类程序单独用：

```bash
GTK_IM_MODULE=fcitx some-app
```

- 不要为了一个应用把全局变量加回来。

## 二、主题重启后被改成 Noctalia

### 根因

- `~/.config/noctalia/config.toml` 里有 `[theme.templates.user.fcitx5]`，默认 `enabled = true`。
- 模板的 `post_hook` 调用 `~/.config/noctalia/templates/fcitx5/apply.sh`，里面有：

```bash
set_kv Theme noctalia
set_kv DarkTheme noctalia
```

- 每次 Noctalia 启动、换壁纸或应用模板，都会把 fcitx 主题改回 `noctalia`；`~/.cache/noctalia/fcitx5-theme.log` 有对应记录。

### 修法（当前已生效）

1. 关闭 Noctalia 的 fcitx5 用户模板：

```toml
[theme.templates.user.fcitx5]
enabled = false
```

```bash
noctalia msg config-reload
noctalia msg config-get theme.templates.user.fcitx5.enabled   # false
```

2. 在 `fcitx5-configtool` → 附加组件 → Classic UI 里，把 **主题** 和 **深色主题** 都选成同一个；或直接编辑 `classicui.conf`：

```ini
Theme=breeze-opaque-dark-purple
DarkTheme=breeze-opaque-dark-purple
UseDarkTheme=True
```

3. 让 fcitx 立即重载：

```bash
busctl --user call org.fcitx.Fcitx5 /controller \
  org.fcitx.Fcitx.Controller1 ReloadAddonConfig s classicui
```

4. 验证不会被改回去：

```bash
noctalia msg templates-apply
grep -E '^(Theme|DarkTheme|UseDarkTheme)' ~/.config/fcitx5/conf/classicui.conf
tail ~/.cache/noctalia/fcitx5-theme.log
```

- 模板禁用后，重新应用模板也不会改主题。
- 当前主题是 `breeze-opaque-dark-purple`，不是早期尝试的 `noctalia` 自定义主题；自定义主题方案已回滚，不再使用。

## 三、登录瞬间重复启动

### 现状

`~/.config/hypr/config/autostart.lua` 仍有：

```lua
hl.exec_cmd("fcitx5 -d --replace")
```

同时 uwsm 有 `app-org.fcitx.Fcitx5@autostart.service`。历史上登录日志出现过：

```text
Failed to create addon: dbus
Unable to request dbus name. Is there another fcitx already running?
```

当前服务是 inactive，实际只有 autostart 拉起的一个进程；但配置层面仍是“两套入口”。

### 建议（未执行）

- 删除 autostart 里的 `fcitx5 -d --replace`，交给 uwsm/systemd 托管。
- 重新登录后验证：

```bash
pgrep -a fcitx5                                  # 只有 1 个
journalctl --user -b | grep 'another fcitx'      # 无输出
systemctl --user is-active app-org.fcitx.Fcitx5@autostart.service
```

- 回滚：把 `fcitx5 -d --replace` 加回 `autostart.lua`。

## 四、内存占用 408 MB

### 构成（2026-11-16 实测）

| 项目 | 数值 |
|---|---|
| RSS | 约 400 MB |
| PSS | 约 363 MB |
| 私有脏页 | 约 302 MB |
| CPU 累计 | 5 秒 / 20 分钟（约 0.4%） |

- 主要来自 `fcitx5-pinyin-zhwiki` 的词典：`zhwiki.dict` 35 MB、`zhwikisource.dict` 38 MB、`zhwiktionary.dict` 5 MB。
- libime 读入后构建 Trie，运行时膨胀到原文件 2–4 倍。
- 语言模型 `zh_CN.lm` 以 mmap 方式映射，约 31 MB；字体驻留约 16 MB；其余是 addon `.so`。
- 不是内存泄漏：20 分钟 RSS 只涨约 0.5 MB。

### 想降内存

1. `fcitx5-configtool` → 拼音 → 词典，取消 `zhwiki` / `zhwikisource`，保留基础词典。
2. 或直接卸载：

```bash
sudo pacman -Rns fcitx5-pinyin-zhwiki
```

- 预计降到 150–220 MB；代价是生僻词/维基词条候选变少。
- 常驻内存几乎不耗电，真正相关的是 CPU 0.4%；**不要为了续航强行卸载**。

## 五、排查命令

```bash
pgrep -a fcitx5
ps -o pid,rss,comm -C fcitx5
systemctl --user status app-org.fcitx.Fcitx5@autostart.service --no-pager
grep -E 'GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS|SDL_IM_MODULE' ~/.config/uwsm/env
grep -E '^(Theme|DarkTheme|UseDarkTheme)' ~/.config/fcitx5/conf/classicui.conf
noctalia msg config-get theme.templates.user.fcitx5.enabled
```

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-15](../日志/2026-11-15.md)
- [2026-11-16](../日志/2026-11-16.md)
- [终端与字体](../系统/终端与字体.md)
- [亮度与续航](../硬件/亮度与续航.md)
- [QQ 与微信](../软件/QQ%20与微信.md)
- session：`ses_e221cc717ffevD1QdUjlj1eqT6`、`ses_e1e341b4bffeo33PtCtxPxIH9P`、`ses_e1e32d135ffe5k8NL0KpW8sNWT`
