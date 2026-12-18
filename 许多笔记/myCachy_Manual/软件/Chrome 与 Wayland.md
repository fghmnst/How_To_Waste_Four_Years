---
date: 2026-11-18
updated: 2026-11-24 22:17
tags: [cachyos, 软件, chrome, wayland, 安全]
status: 已安装待验证
session: ses_e15d2d0b5ffesLORudauIRht8f, ses_e108cb036ffe0HwuSdbh7sO38u, ses_e109a538cffeFu4eY0iVW3DxJu, ses_e1063bad7ffe0h4J2gHxmqPVmV, ses_df228b7e2ffeJbzVPj4rsCYi59
---

# Chrome 与 Wayland

> [!success] 结论
> 选 AUR `google-chrome`，2026-11-17 23:47 安装 **157.0.8103.78-1**；与已有的 Firefox 160.0 并存，不冲突。
>
> 2026-11-19 00:16 已**首次启动**：`~/.config/google-chrome` 已生成，`~/.config/chrome-flags.conf` 已建但为 **0 字节**。Wayland/2x 缩放/fcitx5 中文输入仍未逐项实测。
>
> 同日晚补：Chrome 直连 Google 被墙的原因已查明——**它不采用 gsettings 的系统代理**，也不是终端代理变量能覆盖的；开 TUN 后正常。`chrome-flags.conf` 保持为空，不写代理参数。详见 [Chrome 不走代理与 TUN](../网络/Chrome%20不走代理与%20TUN.md)。
>
> 2026-11-24 22:04 升级到 **158.0.8127.88-1**。本次升级第一次失败，原因是 Clash TUN 把 `dl.google.com` 劫持进代理，152 MB 下载在 TLS 握手阶段被断；**关 TUN 后直连国内边缘（约 28 MB/s）一次成功**。详见 [TUN 模式导致 dl.google.com 下载失败](../网络/TUN%20模式导致%20dl.google.com%20下载失败.md)。

## 为什么选这个

| 来源 | 结论 | 原因 |
|---|---|---|
| AUR `google-chrome` | ✅ 选它 | 官方二进制重打包，能登录 Google 账号、带 Widevine；跟着 AUR 更新 |
| 仓库 `chromium` | ❌ | 没有 Google 账号同步/Widevine，和 Chrome 不是一回事 |
| 官方 `.deb` / `.rpm` | ❌ | Arch 没有 dpkg/rpm，装完没法用包管理器升级 |
| Flatpak | ❌ | 本机没装 flatpak，不想再引一套 runtime |
| 官网 `.tar.gz` | ❌ | 手动解压、手动更新、手动建 desktop，不值得 |

- 安装时 `paru -Syu` 先整体升级，避免部分升级。
- 预计下载/占用约 350 MB（会话估算，未精确统计）。

## 安装记录

已执行（pacman 日志时间）：

```text
2026-11-17T23:47:22  installed google-chrome (157.0.8103.78-1)
2026-11-19T08:33:23  upgraded google-chrome (157.0.8103.78-1 -> 158.0.8127.36-1)
2026-11-24T22:04:06  upgraded google-chrome (158.0.8127.36-1 -> 158.0.8127.88-1)
```

```bash
paru -Syu
paru -S google-chrome
```

回滚：

```bash
sudo pacman -Rns google-chrome
```

## 当前状态

| 项目 | 值 |
|---|---|
| 包 | `google-chrome 158.0.8127.88-1`（AUR，2026-11-24 22:04 升级） |
| 二进制 | `/usr/bin/google-chrome-stable` |
| 配置目录 | `~/.config/google-chrome` **已存在**（2026-11-19 00:16 首次启动生成） |
| flags 文件 | `~/.config/chrome-flags.conf` **已存在，0 字节**（无任何参数） |
| 默认平台 | 未实测 |

```bash
google-chrome-stable --version
# Google Chrome 158.0.8127.88

pacman -Q google-chrome
# google-chrome 158.0.8127.88-1
```

## 首次启动与验证

1. 从 Noctalia 启动器打开 Chrome，或：

   ```bash
   google-chrome-stable
   ```

2. 看它走哪条路：

   ```bash
   hyprctl clients -j | jq -r '.[] | select(.class|test("chrome";"i")) | "\(.class) \(.title) xwayland=\(.xwayland) size=\(.size)"'
   ```

   - `xwayland=false`：原生 Wayland，scale=2 下应清晰。
   - `xwayland=true`：走 XWayland。整数 2 倍缩放下通常也能用，但清晰度和输入法要实测。

3. 在 Chrome 地址栏打开 `chrome://gpu`，看 **Ozone platform** 是 `Wayland` 还是 `X11`，不要凭配置猜。

4. 中文输入：随便找个输入框，`Ctrl+Space` 切 fcitx5 打一段中文。

## 如果输入法打不出中文

AUR 的启动脚本会读 `~/.config/chrome-flags.conf`（已核对 `/usr/bin/google-chrome-stable` 第 6–7 行，路径是 `$XDG_CONFIG_HOME/chrome-flags.conf`）。

先只加一行：

```text
--enable-wayland-ime
```

完全退出 Chrome 再开，验证中文输入。

仍不行再退回 XWayland：

```text
--ozone-platform=x11
```

- 不要一上来就把两个参数和缩放参数一起写进去，否则出问题分不清是哪一个。
- `scale=2` 是整数缩放，XWayland 不会明显糊；判据是“能打中文、界面不糊”，不是必须原生 Wayland。
- 不要改全局 `GDK_SCALE` / `QT_SCALE_FACTOR`，会影响其他应用。

## 代理（2026-11-19）

> [!success] 结论
> Chrome 不读 gsettings 的系统代理；Hyprland 会话也没有 `http_proxy`。TUN 之前它直连 Google，被墙 + DNS 投毒，表现为一直转圈。

| 检查 | 实测 |
|---|---|
| Chrome 连接 | 全部直连 `172.217.x/74.125.x/31.13.92.37:443`，0 条到 7897 |
| 对照 | 加 `--proxy-server=http://127.0.0.1:7897` 能秒开 Google；不加 40 秒超时 |
| 当前方案 | Clash Verge TUN（`Meta` 198.18.0.1/30），Chrome 无需任何 flags |

- 现在 `~/.config/chrome-flags.conf` 保持 **0 字节**，不要为代理加参数。
- 如果以后关掉 TUN，二选一：
  1. `~/.config/chrome-flags.conf` 写一行 `--proxy-server=http://127.0.0.1:7897`（wrapper 会读，**不要加引号**），完全退出 Chrome 再开；
  2. 把代理变量写进 `~/.config/uwsm/env`，重新登录。
- 排查细节（`ss` 判据、headless 对照实验）见 [Chrome 不走代理与 TUN](../网络/Chrome%20不走代理与%20TUN.md)。

## 安全相关

> [!warning] 别为了“能跑”加危险参数
> 0day 防不住，但可以缩短窗口、限制影响。

- `~/.config/chrome-flags.conf` 当前为空，保持这样或只加 Wayland 相关；永远不要 `--no-sandbox`、`--disable-web-security`、`--disable-site-isolation-trials`。
- 扩展就是高权限代码：只留 uBlock Origin 这类必需项，定期在 `chrome://extensions` 删不用的。
- 网银/邮箱/GitHub 用独立 profile（`--user-data-dir=~/.config/chrome-sensitive`）或独立浏览器；profile 不是沙箱，但能减少 cookie 和扩展权限混用。
- 密码不要存浏览器；用 KeePassXC/Bitwarden。Linux 上 Chrome 的密码库在没有 keyring 时是弱加密。
- 及时更新：Chrome 走 AUR，`paru -Syu` 才更新；至少每周一次全系统更新。
- 下载目录里的 `.sh`、`.desktop`、`.AppImage` 不要双击执行。

完整威胁模型见 [安全与账户](../系统/安全与账户.md)。

## 坑

- **下载走 `dl.google.com`**：AUR 构建时 `makepkg` 以你的身份 `curl`（现在没有代理环境变量）。**TUN 开启时这个域名会被 fake-ip 劫持进隧道，152 MB 长连接常在 TLS 握手阶段被断**；直连国内边缘可达 28 MB/s。升级 Chrome 前先 `getent hosts dl.google.com`：出现 `198.18.x.x` 就关 TUN 或给该域名加 `DIRECT` 规则。详见 [TUN 模式导致 dl.google.com 下载失败](../网络/TUN%20模式导致%20dl.google.com%20下载失败.md)。
- **不要用 Chromium 代替 Chrome**：账号同步、Widevine、部分企业功能不一样。
- **不要混装官方 `.deb`/`.rpm`/tar.gz**：更新路径会乱。
- **已首次启动，但 Wayland/IME 未逐项验收**：`~/.config/google-chrome` 已生成，`chrome-flags.conf` 是空文件；不要以为“已经配好 Wayland”。
- **OS keyring 探测失败（2026-11-19 确认）**：`Local State` 里 `os_crypt.portal.prev_init_success=False`，Hyprland 下落回弱加密。需要存密码时在 `chrome-flags.conf` 加 `--password-store=gnome-libsecret`；原理与 VS Code 相同，见 [OS keyring 与 Hyprland](../系统/OS%20keyring%20与%20Hyprland.md)。

## 验证清单

```bash
google-chrome-stable --version
hyprctl clients -j | jq -r '.[] | select(.class|test("chrome";"i")) | "xwayland=\(.xwayland)"'
ls -l ~/.config/chrome-flags.conf 2>/dev/null || echo "no flags file"
```

最近实测（2026-11-24 22:14）：包版本 `158.0.8127.88-1`（22:04:06 由 paru 升级）；`pacman -Qkk` 升级前为 302 文件 0 变化；Wayland/scale/fcitx5 仍未逐项验证。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-17](../日志/2026-11-17.md)
- [2026-11-18](../日志/2026-11-18.md)
- [2026-11-19](../日志/2026-11-19.md)
- [VS Code 与 LazyVim](VS%20Code%20与%20LazyVim.md)
- [代理与 Shelly 新闻](../网络/代理与%20Shelly%20新闻.md)
- [Chrome 不走代理与 TUN](../网络/Chrome%20不走代理与%20TUN.md)
- [TUN 模式导致 dl.google.com 下载失败](../网络/TUN%20模式导致%20dl.google.com%20下载失败.md)
- [安全与账户](../系统/安全与账户.md)
- [OS keyring 与 Hyprland](../系统/OS%20keyring%20与%20Hyprland.md)
- [2026-11-24](../日志/2026-11-24.md)
- session：`ses_e15d2d0b5ffesLORudauIRht8f`（2026-11-17 23:43）、`ses_e108cb036ffe0HwuSdbh7sO38u`（2026-11-19 复核）、`ses_e109a538cffeFu4eY0iVW3DxJu`（代理/TUN）、`ses_e1063bad7ffe0h4J2gHxmqPVmV`（keyring）、`ses_df228b7e2ffeJbzVPj4rsCYi59`（2026-11-24 升级到 158.0.8127.88）
