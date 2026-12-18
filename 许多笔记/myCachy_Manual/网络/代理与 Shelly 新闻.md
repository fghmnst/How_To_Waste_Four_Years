---
date: 2026-11-17
updated: 2026-11-20 21:37
tags: [cachyos, 网络, 代理, shelly, 镜像源]
status: 部分解决
session: ses_e18173780ffe9iYjVb4DW0CuF4, ses_e17db875effeJ7PZTwOgGmQtia, ses_e109a538cffeFu4eY0iVW3DxJu, ses_e06f65631ffeywbnZ3D69XPtpw
---

# 代理与 Shelly 新闻

> [!success] 结论
> `shelly` 拉不到 Arch 新闻，根因是 **`archlinux.org` 直连 TLS 被重置，而终端没有代理环境变量**；Clash 只监听 `127.0.0.1:7897`，当时没有开 TUN。新建 `~/.zshenv` 写入代理变量后，CLI 已恢复。
>
> 2026-11-19 补：TUN 曾用于覆盖 GUI（Chrome 等）。**同日 08:47 已删除 `~/.zshenv` 的代理变量**，改为“默认直连、需要时开 TUN”——env 在 Clash 退出后会残留成死端口，导致 opencode/git/curl 全部 `ECONNREFUSED`。见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。
>
> 镜像源方面：**国内源有必要，而且已经在用**，不需要为了新闻失败去改镜像；Arch 的备用源里仍有海外地址，属于可选优化，已暂停。

## 现象

- `shelly news standard` 报错，exit code 1：

```text
Could not fetch Arch Linux news. The secure connection failed.
Review the TLS details and configured server; do not disable verification.

Technical details: TlsInitializationFailed
```

- 同一次 Shelly 会话里的软件包事务其实成功了：snapper 生成 pre/post 快照 `#57`/`#58`，升级约 44 个包。
- 上次交互式运行 `13:02:32 → 13:09:18`，退出码 **130**，是 Ctrl-C，不是崩溃。

## 根因与证据

| 检查 | 结果 |
|---|---|
| `getent ahosts archlinux.org` | 会话中解析到 `209.126.35.79`，不是 Arch 常用地址，疑似 DNS 污染或代理规则未覆盖 |
| `curl https://archlinux.org/feeds/news/` 直连 | `TLS connect error: ... unexpected eof while reading` |
| `curl https://aur.archlinux.org` | HTTP 200，说明 AUR 和一般 TLS 正常 |
| Clash 监听 | `127.0.0.1:7897`；`clash-verge-service` 未安装，TUN 未开（2026-11-17 当时） |
| `gsettings` 系统代理 | 已设置，但**终端程序不读 gsettings** |
| shell 环境 | 原先没有 `http_proxy`/`https_proxy` |
| 带代理实测 | `https_proxy=http://127.0.0.1:7897 shelly news -a` 能正常拉到新闻 |

结论：问题在“终端 → `archlinux.org`”这段链路上，不在 Shelly，也不在镜像源。Shelly 二进制会读取 `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`。

## 操作

> 已执行。文件由我创建；不需要 sudo。

2026-11-17 当时新建了 `~/.zshenv`（**2026-11-19 已删除，以下仅作历史记录**）：

```bash
# ---- Clash Verge mixed-port ----
export http_proxy="http://127.0.0.1:7897"
export https_proxy="$http_proxy"
export all_proxy="socks5://127.0.0.1:7897"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export ALL_PROXY="$all_proxy"

# 本机 / 内网 / 国内站点与镜像直连，不绕代理
export no_proxy="localhost,127.0.0.1,::1,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,.local,.cn,mirrors.jlu.edu.cn,mirrors.ustc.edu.cn,mirrors.tuna.tsinghua.edu.cn"
export NO_PROXY="$no_proxy"
```

### 为什么这样写（已被 2026-11-19 的结论推翻）

> [!warning] 这套写法已废弃
> `.zshenv` 会被**所有** zsh（含非交互脚本、编辑器调起的子进程）读取，等于把“代理状态”固化进每一个进程。Clash 一退出，所有继承者都指向死端口。正确做法是只保留 TUN 一个开关，见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。

- ~~用 `.zshenv` 而不是 `.zshrc`：所有 zsh 进程都会读它~~ → 这既是它当时生效的原因，也是它出问题的原因。
- `no_proxy` 里写镜像地址和 `.cn`：避免下载包、访问国内镜像时也绕 Clash，慢且费订阅流量。`.cn` 后缀和 `192.168.0.0/16` 这类 CIDR 已用 curl 8.23 实测识别。
- **sudo/pacman 不受影响**：sudo 默认清空这些变量，pacman 仍直连国内源。不要用 `sudo -E`，也不要把代理写进 `/etc/environment` 或 `pacman.conf`。
- 不要为了这个错误关闭 Shelly 的 TLS 校验。

## 验证

```bash
source ~/.zshenv
env | grep -iE '^(https?|all|no)_proxy='

curl -sS -o /dev/null --max-time 15 -w 'archlinux.org=%{http_code}\n' https://archlinux.org/feeds/news/

curl -sv -o /dev/null --max-time 10 https://mirrors.ustc.edu.cn/archlinux/core/os/x86_64/core.db 2>&1 | grep -i 'Uses proxy' || echo '镜像直连正常'
```

- 最近实测（2026-11-17 14:38）：`arch feed: 200`；USTC 镜像命中 `no_proxy`。
- `shelly news -a | head -5` 应能显示标题。

## 镜像源结论

| 目标 | 实测 |
|---|---|
| 官方 `geo.mirror.pkgbuild.com` 直连 | 约 22 KB/s，25 秒只下到 0.56 MB |
| 官方源走 Clash | 约 1.17 MB/s |
| JLU 镜像（当前第一顺位） | 约 27 MB/s |
| USTC 镜像 | 约 10 MB/s |
| CachyOS 源 | 首选已是 USTC |

- 组合建议：**软件包走国内源直连，新闻/AUR 网页/GitHub 走 Clash**。
- 镜像新鲜度当时正常：JLU 约 15 分钟前同步，USTC 约 38 分钟前。
- 当前 `/etc/pacman.d/mirrorlist` 仍是 4 条：

```text
Server = https://mirrors.jlu.edu.cn/archlinux/$repo/os/$arch
Server = https://fastly.mirror.pkgbuild.com/$repo/os/$arch
Server = https://mirrors.teamcloud.am/archlinux/$repo/os/$arch
Server = https://geo.mirror.pkgbuild.com/$repo/os/$arch
```

### CachyOS 源的新鲜度（2026-11-20）

> [!warning] 结论
> CachyOS 的 `cachyos-extra-v3` 镜像同步**比 Arch 慢得多**，而且代理只改路径、不改内容。2026-11-20 20:20 的升级就因为在“重编窗口”里拿到旧库，导致 Noctalia 起不来；详见 [升级后 Noctalia 桌面消失](../包管理/升级后%20Noctalia%20桌面消失.md)。

| 镜像 | DB `Last-Modified`（21:26） | 落后 | 速度 |
|---|---|---|---|
| `mirrors.ustc.edu.cn`（首选） | 06:40 UTC | 6h46m | 5.6 MB/s |
| `mirror.krfoss.org`（第二） | 13:21 UTC | 5m | 1.8 MB/s |
| `mirror.cachyos.org`（官方） | 2026-10-18 | 约 33 天 | 1.8 MB/s |

- 开 Clash TUN 后重测，USTC 的库仍是旧的：**代理不会让镜像变新**。
- 更新前查新鲜度（只读）：

```bash
for h in mirrors.ustc.edu.cn mirror.krfoss.org; do
  printf "%-22s " "$h"
  curl -sI "https://$h/cachyos/repo/x86_64_v3/cachyos-extra-v3/cachyos-extra-v3.db" | grep -i last-modified
done
date -u
```

- 想换镜像：备份 `cachyos-v3-mirrorlist` 后把 krfoss 提前；但 `cachyos-rate-mirrors.timer` 明天 15:33 可能按“最快”重排，改完要观察。

## Clash Verge 与 TUN

`clash-verge-rev-bin 2.5.10-1`，`clash-verge-service` enabled + active。TUN 曾于 2026-11-19 00:59 开启（`Meta` 198.18.0.1/30，默认路由表 2022），**08:47 起改为按需手动开关**；2026-11-20 21:16 为镜像实测又开过一次。系统代理始终由 Verge 关闭。

- 终端**不再设置代理变量**（`~/.zshenv` 已清空为注释）；需要特殊网络时开 TUN，见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。
- Chrome 实测**不读 gsettings 的系统代理**：TUN 之前它直连 Google 被墙，TUN 之后正常；排查见 [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)。
- GUI 应用现在不需要额外配置；root 进程、SSH 也被 TUN 覆盖（`ssh -T git@github.com` 正常）。
- 升级后 TUN 失效的处理：

```bash
sudo systemctl restart clash-verge-service.service
# 仍不行：
sudo clash-verge-service-uninstall
sudo clash-verge-service-install
```

- 服务安装/网络路由的坑见 [VPN 与代理工具](VPN%20与代理工具.md)。

## 未完成 / 风险

> [!warning] 暂停中的改动
> 原计划把 USTC、TUNA 插到 fastly 前面，但你决定**暂停修改，后续出问题再说**。因此 mirrorlist 未改，`cachyos-rate-mirrors.timer` 也仍启用。

- **自动重写风险**：`mirrorlist` 由 `rate-mirrors` 在 2026-11-15 13:08 生成；`cachyos-rate-mirrors.timer` 下次触发 **2026-11-21 15:33**。它可能重写该文件；当前网络下脚本大概率失败、不写文件，但要观察。
- **插 USTC/TUNA 的做法（未执行）**：备份后在第 34 行 JLU 下方插入两行，验证 `pacman-conf --repo=core | grep '^Server'`；再用方案 A 关 timer 或方案 B 限制 `RATE_MIRRORS_INCLUDE_COUNTRIES=CN`。
- **代理只留一个开关**：需要时开 TUN，不需要直接退出 Verge（省 ~323 MB 内存）；gui 应用不再需要 `uwsm/env` 或 Chrome flags。
- **Clash 不在也照样能用**：opencode/git/npm/pacman 直连可用；只有 `aur.archlinux.org`、`raw.githubusercontent.com`、Google 生态、pip 这类需要开 TUN。
- **老旧程序可能不认 `no_proxy` 的后缀/CIDR**：真遇到就让那条命令单独 `env -u http_proxy ...`。

## 相关

- [00 索引](../00%20索引.md)
- [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)
- [VPN 与代理工具](VPN%20与代理工具.md)
- [2026-11-17](../日志/2026-11-17.md)
- [更新策略与缓存](../包管理/更新策略与缓存.md)
- [升级后 Noctalia 桌面消失](../包管理/升级后%20Noctalia%20桌面消失.md)
- session：`ses_e18173780ffe9iYjVb4DW0CuF4`（13:09–13:13）、`ses_e17db875effeJ7PZTwOgGmQtia`（14:14–14:27）、`ses_e109a538cffeFu4eY0iVW3DxJu`（2026-11-19）、`ses_e06f65631ffeywbnZ3D69XPtpw`（2026-11-20 镜像实测）
