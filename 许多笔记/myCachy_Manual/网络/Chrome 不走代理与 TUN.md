---
date: 2026-11-19
updated: 2026-11-24 22:17
tags: [cachyos, 网络, 代理, clash, tun, chrome]
status: 已解决
session: ses_e109a538cffeFu4eY0iVW3DxJu, ses_df228b7e2ffeJbzVPj4rsCYi59
---

# Chrome 不走代理与 TUN

> [!success] 结论
> Clash 内核、节点、规则都正常，**Chrome 没走代理**：GUI 会话没有 `http_proxy`，Clash 的“系统代理”只写 gsettings，而本机 Chrome 不读 gsettings，TUN 又没开，于是 Chrome 直连被墙 + 被投毒 DNS 指向错误 IP。
>
> 解决：**开 Clash Verge 的 TUN 模式**（2026-11-19 00:59 前生效）。`Meta` 接管默认路由，Chrome 不需要任何参数；TUN 开启后 Verge 自动关掉“系统代理”。
>
> 2026-11-19 08:47 补：代理策略改为“默认直连、按需开 TUN”，`~/.zshenv` 的终端代理变量已删除，原因见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。
>
> 2026-11-24 补：**TUN 不是对所有域名都更好**。`dl.google.com` 的 IPv4/IPv6 都在国内运营商边缘，直连 28 MB/s；TUN 下 fake-ip 会把它塞进隧道，152 MB 下载在 TLS 握手阶段被断，直接导致 Chrome 升级失败。见 [TUN 模式导致 dl.google.com 下载失败](TUN%20模式导致%20dl.google.com%20下载失败.md)。

## 现象

- 开着 Clash 时，Chrome 打不开 Google：一直转圈，最终超时；国内网站正常。
- 终端里 `curl` 走 `127.0.0.1:7897` 访问 Google 却是好的，容易误判成“节点坏了”。
- `ping`/`getent` 解析 `www.google.com` 得到 `31.13.92.37`（Facebook 的 IP）或 `2001::1`，典型 DNS 投毒。

## 根因与证据

| 检查 | 实测 |
|---|---|
| Clash 监听 | `127.0.0.1:7897`（mixed-port），mode=rule，`tun.enable=false`（当时） |
| 节点质量 | gstatic 延迟 185 ms；Google 搜索 200、93 KB、有真实结果、无验证码 |
| `~/.zshenv` | 有 `http_proxy/https_proxy/all_proxy=127.0.0.1:7897`（只对 zsh 生效） |
| `~/.config/uwsm/env` | 只有输入法/光标等变量，**没有任何代理变量** |
| gsettings | `mode=manual`、host=127.0.0.1、port=7897（Verge 写的） |
| **Chrome 的实际连接** | 全是直连：`SYN-SENT` 到 `172.217.x/74.125.x/173.194.x:443`，以及被投毒的 `31.13.92.37:443`；**0 条到 7897** |
| 对照实验 | 同一 Chrome 加 `--proxy-server=http://127.0.0.1:7897` → 数秒内拿到 `<title>Google`；不加 → 40 秒超时且 Clash 日志无记录 |
| 系统 DNS | `getent ahosts www.google.com` → `31.13.92.37` + `2001::1`；本机无全局 IPv6 |

关键命令：

```bash
# 1) Chrome 到底连了谁（最直接的判据）
ss -tnp | grep -i chrome | awk '{print $5}' | sed 's/:[0-9]*$//' | sort | uniq -c | sort -rn

# 2) 绕过环境变量做对照：有 --proxy-server 能开，没有就超时
/opt/google/chrome/google-chrome --headless=new --no-sandbox --disable-gpu \
  --user-data-dir=/tmp/opencode/chrome-test --dump-dom https://www.google.com
```

结论：不是 Clash 坏，是 Chrome 直连。Chromium 虽然有 gsettings 代码（二进制里有 `SettingGetterImplGSettings`），但本机 Hyprland 会话下实测没有被采用；桌面会话也没有代理环境变量，所以 Chrome 只能直连。TUN 关闭时没有任何兜底。

## 操作

> 由你（用户）在 Clash Verge 界面执行：打开「Tun 模式」。没有手工改配置文件。

- TUN 前：`/usr/bin/clash-verge-service` 二进制已存在，但 `systemctl status clash-verge-service` 报 unit 不存在（服务未安装）。
- 开启 TUN 时 Verge 安装并启用了服务，之后 `enabled` + `active`。
- 开启后 Verge 自动把「系统代理」关掉：
  - `enable_tun_mode: true`
  - `enable_system_proxy: false`
  - `gsettings get org.gnome.system.proxy mode` → `'none'`
- 结果：所有应用（含 Chrome、root 进程）默认走 `Meta`，不再依赖应用是否读代理变量。

## 验证

```bash
ip -brief addr show Meta
# Meta  UNKNOWN  198.18.0.1/30 fe80::.../64

ip -4 route show table 2022
# default via 198.18.0.2 dev Meta

resolvectl status | grep -A3 'Link .*Meta'
# Current DNS Server: 198.18.0.2；DNS Domain: ~.

getent ahosts www.google.com
# 198.18.0.53（fake-ip，正常）

# 不用任何代理变量，直接测“透明代理”是否生效
curl --noproxy '*' -sS -o /dev/null -w '%{http_code} %{time_total} %{remote_ip}\n' https://www.google.com
```

最近实测（2026-11-19 00:59）：

| 目标 | 结果 |
|---|---|
| `https://www.google.com`（`--noproxy '*'`） | 200，1.98 s，`remote_ip=198.18.0.53` |
| `https://www.gstatic.com/generate_204` | 204，1.20 s |
| `https://www.google.com/search?q=test` | 200，1.27 s |
| `https://www.baidu.com` | 200，0.14 s（国内直连，未绕远） |
| `ssh -T git@github.com` | `Hi fghmnst!` 认证成功（TUN 下 SSH 也正常） |
| Chrome | 打开 Google 正常（用户确认） |

## 风险与坑

- **TUN 依赖服务**：`clash-verge-service` 必须 active。升级 Clash Verge 后若 TUN 失效，先 `sudo systemctl restart clash-verge-service`，再不行 `clash-verge-service-uninstall` + `clash-verge-service-install`。
- **路由冲突**：TUN 会改默认路由（表 2022）。以后装 Docker、WireGuard、Tailscale、libvirt 时，先看 `ip route show table all | grep -E '198.18|default'`；出问题先关 TUN 定位。
- **fake-ip 不是故障**：`ping google.com`、`dig google.com`、`getent` 看到 `198.18.x.x` 是 mihomo 的 fake-ip 机制，真实解析在远端完成；`www.baidu.com` 等国内域名仍返回真实 IP。
- **不要同时开系统代理**：TUN 下系统代理已被 Verge 关掉。手工再开会让部分应用多绕一层（本地 7897 仍可用，不会环路，但没必要）。
- **关掉 TUN 就回到直连**：Chrome 不读 gsettings，也不建议加 `--proxy-server`（关 Clash 时会 `ERR_PROXY_CONNECTION_FAILED`）。需要访问被墙站点时开 TUN 即可。
- **`~/.zshenv` 已不再设置代理**：TUN 关掉时终端就是直连（opencode/git 正常，AUR/raw/Google 失败）；不要再把变量写回去，见 [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)。
- **DNS fallback 有噪音**：Clash 日志出现 `1.1.1.1:853 ... context canceled`，是 `fallback` 里的 DoT 拨号失败；当前不影响使用，暂不动。
- **TUN 的例外**：`dl.google.com`（AUR 构建 Chrome 的下载源）直连更快更稳，TUN 下反而在长下载时 `TLS unexpected eof`。需要常开 TUN 的话，加 `DOMAIN-SUFFIX,dl.google.com,DIRECT`（见新笔记）；判断方法仍是 `getent hosts dl.google.com` 是否返回 `198.18.x.x`。
- **订阅/节点信息不要入库**：`clash-verge.yaml` 里有节点地址和密码，笔记只记机制，不贴配置。

## 相关

- [00 索引](../00%20索引.md)
- [VPN 与代理工具](VPN%20与代理工具.md)
- [代理与 Shelly 新闻](代理与%20Shelly%20新闻.md)
- [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)
- [TUN 模式导致 dl.google.com 下载失败](TUN%20模式导致%20dl.google.com%20下载失败.md)
- [Chrome 与 Wayland](../软件/Chrome%20与%20Wayland.md)
- [2026-11-19](../日志/2026-11-19.md)
- [2026-11-24](../日志/2026-11-24.md)
- session：`ses_e109a538cffeFu4eY0iVW3DxJu`（2026-11-19 TUN）、`ses_df228b7e2ffeJbzVPj4rsCYi59`（2026-11-24 dl.google.com 例外）
