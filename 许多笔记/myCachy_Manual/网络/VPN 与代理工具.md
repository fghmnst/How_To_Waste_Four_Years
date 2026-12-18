---
date: 2026-11-15
updated: 2026-11-19 08:47
tags: [cachyos, 网络, vpn, clash, tailscale, wireguard]
status: 参考
session: ses_e2011eeb2ffeqh2fo7u4kOVI4e, ses_e17db875effeJ7PZTwOgGmQtia, ses_e109a538cffeFu4eY0iVW3DxJu
---

# VPN 与代理工具

> [!success] 结论
> 当前用的是 **Clash Verge Rev**（`clash-verge-rev-bin 2.5.10-1`），监听 `127.0.0.1:7897`。**2026-11-19 起策略为“默认纯直连，需要时开 TUN”**：`~/.zshenv` 的全局代理变量已删除，TUN 当前关闭，Verge 平时可完全退出（省约 323 MB 内存）。
>
> Chrome 曾因“不读 gsettings + 无代理变量 + TUN 关闭”而直连被墙，排查过程见 [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)。
>
> 机场/订阅类首选 Clash Verge Rev；远程组网首选 Tailscale；有 VPS 自建选 WireGuard；公司 SSL VPN 用 OpenConnect；商业 VPN 用 Proton/Mullvad。不要装 NordVPN/ExpressVPN 的 deb。

## 一、当前状态

| 项目 | 当前值 |
|---|---|
| 代理客户端 | `clash-verge-rev-bin 2.5.10-1`（AUR） |
| 端口 | `127.0.0.1:7897`（mixed-port） |
| TUN | **按需手动开关**（当前关闭）；开启时为 `Meta` 198.18.0.1/30；`clash-verge-service` enabled + active（6 MB，TUN 免密靠它） |
| 系统代理 | **始终关闭**（`gsettings mode=none`）；Verge 在 Hyprland 下写它约等于无效，还会留 dconf 残留 |
| shell 代理 | **已清空**（`~/.zshenv` 只剩注释，2026-11-19）；默认直连，见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md) |
| 其他 VPN | `openvpn 2.7.9`、`networkmanager-openvpn 1.12.5` 已装；Tailscale/WireGuard 未装 |

详见 [代理与 Shelly 新闻](代理与%20Shelly%20新闻.md)。

## 二、Clash Verge Rev

### 安装

```bash
sudo pacman -Syu
paru -S --needed clash-verge-rev-bin
```

- 不要装旧的 `clash-verge-bin`（1.3.8，不是 Rev）。
- 不要装源码包 `clash-verge-rev`（需要 Rust/Node/pnpm 编译）。
- `clash-verge-rev-autobuild-bin` 版本新但不如稳定包。

### 启动与订阅

```bash
clash-verge
```

或应用菜单 **Clash Verge Rev**。首次进入 **Profiles** 导入订阅，再按需开系统代理/TUN。

### TUN 服务

> 2026-11-19 已安装并启用；以下命令留作重装/排障。

```bash
sudo clash-verge-service-install
systemctl status clash-verge-service.service
```

- 升级后 TUN 异常：

```bash
sudo systemctl restart clash-verge-service.service
```

- 服务损坏：

```bash
sudo clash-verge-service-uninstall
sudo clash-verge-service-install
```

> [!warning] Hyprland 下没有 polkit 认证代理
> GUI 里点“安装服务”可能弹不出授权框。要么在终端跑上面的 `sudo`，要么先装 `hyprpolkitagent`。本机 2026-11-19 开启 TUN 时服务已可正常安装/启动，当前 `enabled + active`。

### 系统代理 vs TUN

- Hyprland 没有 GNOME/KDE 的桌面代理配置；实测 **Chrome 不采用 gsettings 的系统代理**，只认 `--proxy-server` 或环境变量。
- 现在用 **TUN 模式**（透明代理，GUI/root/SSH 都覆盖），按需开关；系统代理保持关闭。
- 不开 TUN 时就是纯直连，不需要任何备选配置。真要给单个程序挂代理，用 `~/.zshrc` 里的 `proxyn`/`proxyoff` 函数（**不要写回 `~/.zshenv`**）：

## 三、VPN/代理工具选型

### 机场/订阅类

| 工具 | 安装 | 适合 |
|---|---|---|
| **Clash Verge Rev** | `paru -S --needed clash-verge-rev-bin` | 首选；Tauri + WebKit，Wayland 支持较好 |
| FlClash | `paru -S --needed flclash-bin` | 轻量 Flutter，界面简单；依赖 ayatana |
| Mihomo Party | `paru -S --needed mihomo-party-bin` | 功能多；Electron，走 XWayland |
| v2rayA | `paru -S --needed v2raya` | Web UI + systemd，适合无 GUI/服务器 |
| sing-box | `sudo pacman -S sing-box` | 纯 CLI，最灵活，适合高级用户 |
| NekoRay | `paru -S --needed nekoray-bin` | Qt5，界面旧；备选 |

### 真正的 VPN / 远程组网

| 工具 | 安装 | 适合 |
|---|---|---|
| **Tailscale** | `sudo pacman -S tailscale` | 零配置 mesh，远程访问家里/公司设备 |
| **WireGuard** | `sudo pacman -S wireguard-tools` | 自建首选，内核模块已有，速度最快 |
| NetBird | `paru -S --needed netbird` | 可自建 WireGuard mesh，Tailscale 替代 |
| ZeroTier | `sudo pacman -S zerotier-one` | 虚拟局域网，远程游戏/访问 NAS |
| OpenVPN | 已安装 | 兼容性最好，导入 `.ovpn` |
| OpenConnect | `sudo pacman -S openconnect networkmanager-openconnect` | Cisco AnyConnect/GlobalProtect/Pulse |

### 商业 VPN

| 工具 | 安装 | 适合 |
|---|---|---|
| Proton VPN | `sudo pacman -S proton-vpn-gtk-app` | 官方仓库，GTK4，Wayland 原生；有免费档 |
| Mullvad | `paru -S --needed mullvad-vpn-bin` | 隐私性强，WireGuard，付费 |
| IVPN | `paru -S --needed ivpn-ui` | 隐私型，CLI/UI |

- **不建议**直接装 NordVPN/ExpressVPN/Surfshark 的 deb；在 Arch 上兼容性差。
- 更稳的做法：官网生成 WireGuard 配置，用 NetworkManager 导入。

## 四、按场景选择

| 目的 | 推荐 |
|---|---|
| 替代机场客户端、导入订阅 | Clash Verge Rev |
| 轻量、少资源 | FlClash |
| 远程访问家里 NAS/电脑 | Tailscale |
| 自建 VPN、追求速度 | WireGuard |
| 公司 Cisco/GlobalProtect | OpenConnect |
| 商业 VPN、要免费档 | Proton VPN |
| 商业 VPN、重视隐私 | Mullvad |
| 无 GUI/服务器 | sing-box 或 v2rayA |

## 五、注意事项

- 没有 polkit 认证代理时，GUI 的 TUN 安装/NetworkManager 修改可能弹不出授权框。
- Tailscale/WireGuard 需要内核模块和 `resolvconf`；当前内核已有 WireGuard 模块。
- 代理/机场订阅属于敏感信息，不要写进笔记或提交到公开仓库。
- 端口/策略变更只改 Verge 侧；不要回退到“全局 env 代理”，原因见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。

## 相关

- [00 索引](../00%20索引.md)
- [代理与 Shelly 新闻](代理与%20Shelly%20新闻.md)
- [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)
- [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)
- [2026-11-15](../日志/2026-11-15.md)
- [安全与账户](../系统/安全与账户.md)
- session：`ses_e2011eeb2ffeqh2fo7u4kOVI4e`、`ses_e17db875effeJ7PZTwOgGmQtia`、`ses_e109a538cffeFu4eY0iVW3DxJu`
