---
date: 2026-11-24
updated: 2026-11-24 22:17
tags: [cachyos, 网络, 代理, tun, clash, aur, chrome]
status: 已解决
session: ses_df228b7e2ffeJbzVPj4rsCYi59
---

# TUN 模式导致 dl.google.com 下载失败

> [!success] 结论
> `paru -Syu` 升级 `google-chrome` 时，Clash TUN 的 fake-ip 把 `dl.google.com` 劫持进代理隧道，152 MB 的 `.deb` 在 TLS 握手阶段被节点断开，`makepkg` 的 curl 重试 3 次后 `Aborting...`，所以只看到 `failed to build google-chrome`，pacman 从未执行安装。
>
> 关掉 TUN 后，同一个 URL 解析到中国电信边缘 `202.101.48.33`（17 ms、约 28 MB/s），2026-11-24 22:04:06 升级成功到 **158.0.8127.88-1**。
>
> 长期结论：**`dl.google.com` 直连可用且比代理快得多，不应走 TUN**；需要 TUN 时给它加 `DIRECT` 规则（未实施，见文末）。

## 现象

- 2026-11-24 21:53 执行 `paru -Syu`：仓库包 10 个全部升级成功，随后 AUR 的 `google-chrome` 报构建失败；再跑一次仍失败。
- 终端表现（推断，paru 不留构建日志）：`curl: (35) TLS connect error ... unexpected eof while reading` → `Failure while downloading ...` → `Aborting...` → `error: failed to build google-chrome`。
- 紧接着 `pacman -Syu`（一次忘了 sudo）显示无事可做 → 容易误以为“已经升好”。
- Chrome 本身没坏：升级前 `pacman -Qkk google-chrome` 为 302 个文件、0 变化，旧版 158.0.8127.36 文件完整。

## 根因与证据

### 时间线（pacman.log + journal + zsh_history）

| 时间 | 事件 |
|---|---|
| 20:13:23 | Verge 启动 `verge-mihomo`，TUN 网卡 `Meta` 建立（`198.18.0.1/30`，DNS `198.18.0.2`） |
| 21:53:14 | 用户执行 `paru -Syu` |
| 21:53:17–21:53:37 | 仓库事务成功：bpf、cachyos-drm-awaiter、cpupower、kitty 三件、opencode、parallel、python-packaging、tomlplusplus；快照 115（pre）/116（post） |
| 21:53:44 | paru 拉取 AUR 提交 `f9e8dc5 upgpkg: google-chrome 158.0.8127.88-1`（提交时间 2026-11-24 01:46 +0100，不是刚发布的边缘版本） |
| 21:54:12 | 第二次 `paru -Syu`（`histignoredups` 让历史里只剩一条）：仓库阶段 2 秒，随后进入 AUR 构建 |
| 21:54:12–21:54:30 | `makepkg` 建了空 `src/`，下载阶段失败退出；用户随后尝试 `pacman -Syu` |
| 22:04:06 | 关 TUN 后升级成功：`158.0.8127.36-1 -> 158.0.8127.88-1` |

### 关键证据

| 检查 | 结果 |
|---|---|
| `/var/log/pacman.log` | 21:53 只有仓库包；**没有任何 `pacman --upgrade ... google-chrome` 记录**，直到 22:04:06 → 安装阶段没跑过 |
| `~/.cache/paru/clone/google-chrome/` | `PKGBUILD`/`.SRCINFO` mtime 21:53（pull 成功）；`src/` 空、无 `.88` 的 `.deb` → 死在下载，而不是编译或打包 |
| TUN 状态 | `Meta` 198.18.0.1/30，`MTU 9000`；`systemd-resolved` 给 `Meta` 设 DNS 198.18.0.2 |
| TUN 开启时解析 | `getent hosts dl.google.com` → **198.18.0.71**（fake-ip，不是真实地址） |
| TUN 开启时请求 | `curl -I` 与 `Packages` 索引均 `curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading`，`http=000`，5/5 失败 |
| 同时段对照 | `archlinux.org` 200、`www.google.com` 200 → 网络整体正常，只有这条代理路径坏 |
| 关 TUN 后解析 | `202.101.48.33`（IPv4）/ `240e:983:1a04:5::1001`（IPv6），均为中国电信地址 |
| 关 TUN 后速度 | 10 MB 分段下载 **28.1 MB/s**，`connect=17 ms`、`tls=327 ms`、`http=206` |
| TUN 开启时的历史速度 | 21:56 同一 URL 曾成功：10 MB 分段 6.7 MB/s，整包 152 MB 约 12 秒；几分钟后同样请求全挂 → 节点不稳定，不是永久封锁 |
| AUR 配方本身 | 下载的 deb `sha512=5f8f70…ed34` 与 PKGBUILD `sha512sums_x86_64` **完全一致**；在 `/tmp/opencode` 用原样 PKGBUILD 重建成功（183 MB `.pkg.tar.zst`）→ 不是 PKGBUILD 或校验和的问题 |
| 失败耗时 | `/etc/makepkg.conf` 的 https 下载器是 `curl -fLC - --retry 3 --retry-delay 3`，坏路径约 10–15 秒放弃，与 21:54:14→21:54:30 吻合 |

### 为什么 TUN 会把“能下”变成“下不动”

1. **换了一条路**：TUN 抢走默认路由，数据变成 本机 → 本地 mihomo → 境外节点 → Google，跨境往返，每个字节走两遍。
2. **fake-ip 没有回退**：`dl.google.com` 被解析成 `198.18.0.71`，只能进隧道；节点一坏就是硬失败，不会像直连那样换个边缘 IP 重试。
3. **长连接最考验节点**：共享带宽 + 流超时 + 健康检查切换，任何一次重置都会断掉这条 152 MB 的 TCP；curl 只有 3 次快速重试。
4. **CDN 选点变远、IP 信誉差**：从境外出口看，Google 会选更远的 PoP；机房/代理 IP 对持续大流量常被限速或 RST。
5. **MTU 不匹配（次要嫌疑）**：`Meta` 是 `MTU 9000`，真实链路 1500；MSS 处理不完美时，握手阶段的大包被丢，表现正是“TLS 永远不完成”。
6. **节点可能中途切换**：负载均衡/健康检查换节点会直接杀掉已建立的连接。

> [!note] 不是“TUN 一律不好”
> TUN 对 `aur.archlinux.org`、`raw.githubusercontent.com`、Google 搜索这类被墙/被投毒的域名仍然必要。本例只是说明：**`dl.google.com` 属于“直连更好”的例外**，它的 IPv4/IPv6 都落在国内运营商边缘。

## 操作

> 由用户执行：关闭 Verge 的 TUN 模式，再升级。

```bash
# 1) 确认 TUN 已关（无输出才对）
ip -br link | grep -i meta

# 2) 确认解析回到真实地址
getent hosts dl.google.com        # 期望 202.101.48.33 或 240e:...，不能是 198.18.x.x

# 3) 升级 AUR 包（先仓库后 AUR，避免部分升级）
paru -Syu
```

可选的长期做法（**未执行，待验证**）：在 Clash Verge 的 Merge/扩展配置里给下载域名加直连规则，这样开着 TUN 也不影响 Chrome 更新。

```yaml
prepend-rules:
  - DOMAIN-SUFFIX,dl.google.com,DIRECT
  - DOMAIN-SUFFIX,gvt1.com,DIRECT
```

- 只加这两条，**不要**把整个 `google.com` 设成 DIRECT（搜索、账号仍需代理）。
- `gvt1.com` 是 Chrome 组件更新 CDN；不确定时先只加 `dl.google.com`。
- 加完 reload 配置，再按上面的 `getent` 验一次。

## 验证

```bash
pacman -Q google-chrome
# google-chrome 158.0.8127.88-1

grep "google-chrome" /var/log/pacman.log | tail -3
# 2026-11-24T22:04:06 upgraded google-chrome (158.0.8127.36-1 -> 158.0.8127.88-1)

google-chrome-stable --version
# Google Chrome 158.0.8127.88

# 下载链路（任选一个）
getent hosts dl.google.com
curl -sS -o /dev/null -r 0-10485759 -w '%{speed_download} B/s\n' \
  https://dl.google.com/linux/chrome/deb/pool/main/g/google-chrome-stable/google-chrome-stable_158.0.8127.88-1_amd64.deb
```

- 预期：包版本 `.88`；直连解析为国内地址；分段下载 ≥20 MB/s。
- 最近实测（2026-11-24 22:14）：`202.101.48.33`、28.1 MB/s、`http=206`；22:04:06 升级成功。

## 风险与坑

- **fake-ip 是最好用的判据**：`getent hosts <域名>` 返回 `198.18.x.x` 就说明走了 TUN；真实 IP 才是直连。
- **大文件是代理的薄弱点**：小请求（网页、API）走节点通常没问题，150 MB 的持续下载才会暴露带宽、超时和节点切换问题。
- **curl 只重试 3 次**：`--retry-delay 3` 决定了失败在 10 秒级别就结束，不会“自己慢慢下完”。
- **`-C -` 会续传**：反复失败可能在 `~/.cache/paru/clone/google-chrome` 留下 `.part`；重新下载前先看有没有残留，必要时删掉再跑。
- **不要用 `pacman -Sy` 或 `pacman -Syu` 修 AUR 包**：pacman 看不见 AUR 包，只会得到“无事可做”。
- **代理节点质量会漂移**：几分钟前还能跑到 6.7 MB/s（10 MB 分段），随后同样请求全挂；不要用一次成功证明“路径稳定”。
- **测试本身也会触发限速**：本次排查中连续下载了两次 152 MB，可能加剧了当时的节点/出口限速，记录在此避免误判。
- **paru 不写构建日志**：`~/.cache/paru/clone/<包>/` 里只有源码和产物；判断失败阶段要看 `src/` 是否为空、`pacman.log` 有没有 `--upgrade` 记录。
- **缓存会变大**：该目录现有 157/158.36/158.88 三个 `.deb` 和三个 `.pkg.tar.zst`，约 1.1 GB；`paru -Sc` 可清（未执行，清了下次要重下）。
- **MTU 9000 值得留意**：TUN 开着时若别的大文件也卡在握手，先把 MTU 降到 1500 复测。

## 相关

- [00 索引](../00%20索引.md)
- [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)
- [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)
- [VPN 与代理工具](VPN%20与代理工具.md)
- [Git 与 SSH 克隆](Git%20与%20SSH%20克隆.md)
- [更新策略与缓存](../包管理/更新策略与缓存.md)
- [Chrome 与 Wayland](../软件/Chrome%20与%20Wayland.md)
- [2026-11-24](../日志/2026-11-24.md)
- session：`ses_df228b7e2ffeJbzVPj4rsCYi59`
