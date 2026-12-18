---
date: 2026-11-19
updated: 2026-11-24 22:17
tags: [cachyos, 网络, 代理, clash, opencode, tun]
status: 已解决
session: ses_e0edb6337ffeav9dE0dLubAhzy
---

# 关闭 Clash 后终端断网

> [!success] 结论
> `~/.zshenv` 里手工写死的 `http_proxy/https_proxy/all_proxy=127.0.0.1:7897` 是根因：它会被**所有** zsh（含非交互脚本）继承，Clash 退出后 7897 无监听，opencode、git、curl 等一律 `ECONNREFUSED`。
>
> 2026-11-19 已删除该文件里的代理块，改为**默认纯直连，需要特殊网络时开 Clash Verge 的 TUN**。备份：`~/.zshenv.bak.2026-11-19-0847`。
>
> **2026-11-19 09:16 整体重启后验证通过**：Clash 完全关闭（7897 无监听）时 opencode 可正常对话，守护进程环境只剩 `NO_PROXY=127.0.0.1,localhost,::1`。
>
> 核心认识：**env 是"进程启动时的快照"，TUN 是"随时可切换的内核状态"**。前者会在代理进程死后变成指向死端口的定时炸弹，后者随进程生死、不留残留。

## 现象

- 关掉 Clash 后 opencode 还能启动、会话也能进，但**一发消息就失败**（界面像在转圈/重试）。
- 同一时间终端里 `git clone`、`curl`、`paru` 也不正常，报连接被拒；看起来像"网络坏了"。
- 重开 Clash 后一切恢复正常，因此很容易误判成"opencode 依赖 Clash"。

## 根因与证据

| 检查 | 实测 |
|---|---|
| `~/.zsh_history` | `cat > ~/.zshenv <<'EOF'`，时间戳 `1794896765` = 2026-11-17 14:26:05；文件 mtime/ctime 与之一致 → **手工写的**，不是 Clash |
| Clash Verge 侧 | `verge.yaml` 只有 `enable_system_proxy: false`、`enable_tun_mode: false`、`verge_mixed_port: 7897`；全盘无任何写入 `zshenv` 的痕迹 |
| 其它注入点 | `systemctl --user show-environment`、`/etc/environment`、`/etc/profile*`、`~/.config/environment.d`、`~/.config/hypr`、`~/.config/uwsm` **均无** proxy → 只有 `~/.zshenv` 一处 |
| opencode 日志 | 08:05:53 `models.opencode.ai` 报 `ECONNREFUSED`；而 `clash-verge` 进程 08:09:36 才启动 → 当时 Clash 确实没开 |
| 历史同类 | 11-18 23:43/23:45 同样 `ECONNREFUSED`，并有 `Failed to drain Session ... AI.Error.Transport: ECONNREFUSED` → **模型请求本身失败** |
| 直连可达性 | `api.deepseek.com` 直连 401/0.17s；`models.opencode.ai` 直连 200/2.8s → 目标站点本身没问题 |
| 二进制证据 | `/usr/bin/opencode` 内含 `parseProxyConfigFromEnv()`、`ProxyConfig.shouldUseProxy()`，读 `http_proxy/https_proxy/no_proxy`；启动时还会把 `127.0.0.1,localhost,::1` 合并进 `NO_PROXY` |

关键细节：

- opencode 自己把 `127.0.0.1/localhost/::1` 加进 `NO_PROXY`，所以 **TUI ↔ 本地 server 永远通**，断的只有外部请求 → 造成"opencode 没坏"的错觉。
- 真正发模型请求的是常驻进程 `opencode serve --service`，它继承**启动那一刻**的环境变量。只改当前 shell 的 env 不够，必须重启服务。

## 操作

> 已执行（2026-11-19 08:47）。

```bash
# 1) 备份（无需 sudo）
cp -a ~/.zshenv ~/.zshenv.bak.$(date +%F-%H%M)

# 2) 清空代理块，当前内容只剩注释
cat ~/.zshenv
```

当前 `~/.zshenv` 内容：

```bash
# 代理不在这里设置：默认纯直连。
# 需要特殊网络时开 Clash Verge 的 TUN 模式（全系统生效，随进程生死，无残留）。
# 历史：2026-11-17 曾在此写死 http_proxy/https_proxy/all_proxy=127.0.0.1:7897，
# 导致 Clash 退出后所有终端工具 ECONNREFUSED；2026-11-19 删除，备份见 ~/.zshenv.bak.*
```

生效需要两步（旧状态是"每个进程各自持有"）：

```bash
# 关掉所有终端窗口重开（旧窗口仍带着老环境）
opencode service stop          # 让后台服务用新环境重启；正在会话中要先退出 opencode
```

> [!warning] “重启 opencode”并不等于重启守护进程
> opencode 是三层结构：
> 1. **TUI/CLI**：只是前端，重启它不会替换守护进程；
> 2. **`/usr/bin/opencode serve --service`**：常驻后台，**模型请求在这里发出**，环境变量在它被 spawn 的那一刻固化；
> 3. **`opencode-pty`**：守护进程的子进程，跟着一起生死。
>
> 2026-11-19 实际踩过：改完 `.zshenv` 后在**改之前就开着的终端**里启动 opencode，守护进程又继承了旧变量，表现为“删了还是必须开 Clash”。判断方法：
>
> ```bash
> P=$(pgrep -f 'opencode serve --service' | head -1)
> tr '\0' '\n' < /proc/$P/environ | grep -i proxy
> ```
>
> 输出只有 `NO_PROXY=127.0.0.1,localhost,::1` 才是干净——这三个是 opencode 启动时**硬编码**加进去的本地回环豁免。若输出里还有 `.cn,mirrors...` 或任何 `*_proxy=...7897`，说明继承了旧环境。

回滚（原始 10 行完整保留在 `~/.zshenv.bak.2026-11-19-0847`，也可从 `~/.zsh_history` 第 62 行调出）：

```bash
cp -a ~/.zshenv.bak.2026-11-19-0847 ~/.zshenv
```

## 验证

```bash
# 1) 环境变量应为空（新开的终端）
env | grep -i proxy
# 注意：在 opencode 自己启动的 shell / 会话里会看到
#   NO_PROXY=127.0.0.1,localhost,::1
# 这是 opencode 注入的本地回环豁免，不是残留；其余任何 *_proxy 才是问题。

# 2) 完全退出 Verge 后，只剩 root 服务
pgrep -a -f 'clash-verge|verge-mihomo'

# 3) 直连链路
curl -sS -o /dev/null -w '%{http_code}\n' --noproxy '*' https://api.deepseek.com/v1/models   # 401 = 通
opencode                                                                                     # 发一句话应正常

# 4) 开 TUN 后（终端不用重启）
ip -br link | grep -i meta                                                                   # 出现 Meta 网卡
curl -sS -o /dev/null -w '%{http_code}\n' https://www.google.com/generate_204                # 204
env | grep -i proxy                                                                          # 仍为空 → 证明是 TUN 在工作

# 5) 判据：日志里不再出现新的 ECONNREFUSED
grep ECONNREFUSED ~/.local/share/opencode/log/opencode.log | tail -1
```

### 重启后终局验证（2026-11-19 09:14 引导 → 09:19 检查）

| 检查 | 结果 |
|---|---|
| `ss -ltnp \| grep 7897` | 无监听（Clash 完全关闭） |
| `opencode serve --service` | PID 1810，09:16:20 启动 |
| 守护进程 environ | 仅 `NO_PROXY/no_proxy=127.0.0.1,localhost,::1`，**无任何 `*_proxy`、无 7897** |
| 对话 | 正常（用户确认） |
| 日志 | 最后一次 `ECONNREFUSED` 停在 08:51（旧守护进程），重启后无新错误 |
| 直连 | `api.deepseek.com` 401/0.24s |

最近实测（2026-11-19 08:20–08:45，直连 vs 7897）：

- 直连：`api.deepseek.com` 401/0.17s、`github.com` 200/1.2s、`git ls-remote`（HTTPS）成功、`registry.npmjs.org` 200/1.2s、`mirrors.ustc.edu.cn` 200/0.2s。
- 直连失败/很慢：`raw.githubusercontent.com` DNS 被解析成 `0.0.0.0`；`aur.archlinux.org` 超时 8s；`pypi.org` 8s 卡在超时边缘；`models.opencode.ai` 2.8–8.0s（接近 10s 超时，只影响模型目录/更新检查，不影响对话）；Google/YouTube 超时。
- 经 7897：以上全部正常。

## 三层代理模型（本机）

| 层 | 谁写 | 谁读 | Clash 退出后 |
|---|---|---|---|
| shell 环境变量 | `~/.zshenv`（手工，已删除） | curl/git/opencode/Bun/Node 等 | **残留**，指向死端口 → 本次故障 |
| gsettings 系统代理 | Verge（`mode/port` 写 dconf） | 部分 GTK/libproxy 应用；**Chrome 实测不读** | 正常退出会复位，崩溃则残留 |
| TUN | Verge → mihomo 内核 | 全系统（含 GUI、root、SSH） | 网卡随核心消失，自动恢复直连 |

推论：

- 只想要"一个开关"→ 只用 TUN。
- 开 Verge 的"系统代理"在 Hyprland 上约等于无效（Chrome 不读、CLI 不读），却会留下 dconf 残留；当前 `mode='none'`，`host/port=127.0.0.1:7897`、`autoconfig-url=http://127.0.0.1:43147/...` 都是历史残留，无害。
- 关 Clash 省内存的实测：`clash-verge` 224 MB + `verge-mihomo` 99 MB 随 GUI 退出释放；`clash-verge-service` 仅 6.2 MB，**要保留**（TUN 免密创建靠它）。

## 风险与坑

- **别把代理写进 `~/.zshenv`**：它会被非交互 shell（脚本、cron、编辑器调用）继承，影响面比 `.zshrc` 大。要临时用就在 `.zshrc` 里做 `proxyn`/`proxyoff` 函数。
- **opencode 后台服务会固化环境**：先 export 再启动 opencode，`opencode serve --service` 会带着代理跑到下次重启。应急函数里最好把 `.deepseek.com,.opencode.ai` 放进 `no_proxy`。
- **`opencode service restart` 也会继承当前 shell**：在旧窗口里执行等于把旧代理装回去；`stop`/重启都要在 `env | grep -i proxy` 为空的终端里做。
- **环境是否干净看 `/proc/<pid>/environ`，不要看当前 shell**：干净时守护进程只会有 `NO_PROXY=127.0.0.1,localhost,::1`（opencode 硬编码）；出现 `.cn`、`mirrors` 或任何 `*_proxy=...7897` 就是继承了旧值。
- **`no_proxy` 的 CIDR 不生效**：opencode/Node 这套实现只认精确 host、`.后缀`、`*.后缀`、`a.b.c.d-e.f.g.h` IP 段；原文件里的 `192.168.0.0/16` 等条目实际无效（curl 认，Node 不认）。
- **直连状态下 AUR / raw.githubusercontent 会失败**：这不是故障，是“该开 TUN”的信号。`paru` 以普通用户身份走 git/curl，不受 sudo 清环境影响。
- **但 TUN 也有反例**：`dl.google.com`（AUR 构建 Chrome 的下载源）直连国内边缘约 28 MB/s，TUN 下 fake-ip 会劫持它，152 MB 下载在 TLS 握手阶段被断。遇到大文件失败先 `getent hosts 域名`，`198.18.x.x` 就说明走了 TUN。见 [TUN 模式导致 dl.google.com 下载失败](TUN%20模式导致%20dl.google.com%20下载失败.md)。
- **不要再开 Verge 的"系统代理"**，也不要给 Chrome 加 `--proxy-server`（`~/.zsh_history` 里曾出现过这条），否则关 Clash 时浏览器会 `ERR_PROXY_CONNECTION_FAILED`。
- **TUN 与 LAN**：Verge `use_default_bypass: true`，默认排除 `10.0.0.0/8`、`192.168.0.0/16` 等；本机 `10.180.190.0/24` 在内。NAS/打印机异常时先查 TUN 路由排除。

## 相关

- [00 索引](../00%20索引.md)
- [Chrome 不走代理与 TUN](Chrome%20不走代理与%20TUN.md)
- [VPN 与代理工具](VPN%20与代理工具.md)
- [代理与 Shelly 新闻](代理与%20Shelly%20新闻.md)
- [Git 与 SSH 克隆](Git%20与%20SSH%20克隆.md)
- [TUN 模式导致 dl.google.com 下载失败](TUN%20模式导致%20dl.google.com%20下载失败.md)
- [2026-11-19](../日志/2026-11-19.md)
