---
date: 2026-11-18
updated: 2026-11-19 01:00
tags: [cachyos, 网络, git, ssh, 代理, 安全]
status: 已解决
session: ses_e1381283dffexBzdTPxdC7LhpU, ses_e108cb036ffe0HwuSdbh7sO38u, ses_e109a538cffeFu4eY0iVW3DxJu
---

# Git 与 SSH 克隆

> [!success] 结论
> `git clone git@github.com:fghmnst/How_To_Waste_Four_Years.git` 已成功，克隆到 `~/SomeThingFunny/How_To_Waste_Four_Years`。
>
> 三点必须记住：
> 1. **`git config http.proxy` 对 `git@host:` 这类 SSH 地址完全无效**，它只作用于 http/https 远端。
> 2. **Clash 的“系统代理”对 SSH 无效**：它只写 gsettings/环境变量，`ssh` 不读环境变量；2026-11-18 时 TUN 未开，SSH 是直连 `github.com:22`，这条链路本身可用。**2026-11-19 已开 TUN**（`Meta` 198.18.0.1/30），SSH 也被透明代理覆盖，`ssh -T git@github.com` 仍正常，不需要改 `~/.ssh/config`。
> 3. `user.name` / `user.email` 只影响提交作者信息，**和网络无关**，不是 clone 成功的原因。时间线上最可能的变量是 `github.com` 主机键在 10:31 被写入 `known_hosts`。

## 现象

- 执行 `git clone git@github.com:fghmnst/How_To_Waste_Four_Years.git` 失败；**原始报错没有保留下来**，所以只能按时间线和机制反推，不能断言唯一根因。
- 当时的推测是“SSH 没走 Clash 系统代理”。这个推测在机制上成立（ssh 确实不读环境变量），但本机并不需要代理就能连 GitHub。

## 根因与证据

### 机制层

| 配置项 | 作用范围 | 对 `git@github.com:` 是否有效 |
|---|---|---|
| `git config http.proxy` | http/https 远端（走 libcurl） | **无效** |
| `HTTP_PROXY` / `ALL_PROXY` 环境变量 | 认这套变量的程序（curl、git-http 等） | **无效**（ssh 不读） |
| Clash “系统代理”开关 | 本质是设 gsettings（不写环境变量） | **无效**（ssh 不读） |
| `~/.ssh/config` 的 `ProxyCommand` | ssh 自身 | 有效，但需 `nc`/`ncat`/`socat` |
| Clash TUN | 内核路由层，透明代理 | 有效，无需改 ssh 配置 |

### 实测证据（2026-11-18 10:31 前后）

| 检查 | 结果 |
|---|---|
| `ss -ltn \| grep 7897` | `127.0.0.1:7897` 监听，Clash mixed 口正常 |
| `ip -br link` 是否存在 tun | **无** tun 接口（2026-11-18 当时）；2026-11-19 已开 `Meta` 198.18.0.1/30 |
| `github.com:22` TCP 直连 | 成功 |
| `ssh -T git@github.com` | `Hi fghmnst! You've successfully authenticated` |
| `git ls-remote git@github.com:fghmnst/How_To_Waste_Four_Years.git` | **1.09 秒**返回 `207a281 … refs/heads/main`，exit 0 |
| GitHub API | 仓库为**公开**，size ≈ 1497 KB，默认分支 `main`，无 LFS |

结论：克隆失败不是“22 端口不通”，也不是“仓库太大”。1.5 MB 的公开仓库在 1 秒内完成握手，链路是通的。

### 时间线（文件 mtime 还原）

| 时间 | 事件 |
|---|---|
| 09:59 | 生成 `~/.ssh/id_ed25519` |
| 10:07 | 写 `~/.ssh/config`，**只有 gitee / server2 段**，没有 github 段 |
| 10:14 | `known_hosts` 更新（`203.0.113.10` 等），**仍无 `github.com`** |
| **10:31:52** | 诊断时执行 `ssh -T -o StrictHostKeyChecking=accept-new git@github.com`，**主机键入库**并建立 mux 主连接 |
| 10:39:58 | 你写入 `~/.gitconfig`（`user.name` / `user.email`） |
| 10:44:26 → 10:45:48 | clone 完成 |

主嫌疑：**10:31 之前 `known_hosts` 里没有 GitHub 的主机键**。`git clone` 调 ssh 时若主机键确认没走通（非交互、误答 no、或提示被终端吞掉），报的就是 `Host key verification failed` 直接退出。次嫌疑：网络瞬时状态（Clash 节点/规则切换、WiFi 未稳）。

## 操作

> 诊断命令由我执行，全部只读；`user.name` / `user.email` 与 clone 由你执行。**`~/.ssh/config` 未做任何修改**。

### 已执行

```bash
# 你执行：全局提交身份（邮箱前缀必须等于 GitHub 数字 id）
git config --global user.name  "fghmnst"
git config --global user.email "<GitHub noreply>"

# 你执行：克隆
cd ~/SomeThingFunny
git clone git@github.com:fghmnst/How_To_Waste_Four_Years.git
```

`<GitHub 账号 id>` 是 GitHub API 查到的账号 id，前缀对得上，提交才会正确归属。

### 明确搁置（你的决定，不要自作主张去加）

- **不改 `~/.ssh/config`**：现在 22 直连可用，加配置只会引入新故障点。
- **不装 `openbsd-netcat`**：本机 `nc` / `ncat` / `socat` / `connect` 全都没有，走代理必须先装包。

### 若要显式补齐 github 段（未执行，可选）

写在 `~/.ssh/config` 末尾即可，`Host *` 在前面不影响（ssh 对每个参数取**第一个**匹配值，而 `Host *` 没设这几项）：

```text
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

### 若 22 被限速/封掉（未执行，二选一）

```text
# 备选 A：走 443 端口（GitHub 官方提供）
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# 备选 B：经 Clash SOCKS（需先 sudo pacman -S openbsd-netcat）
Host github.com
    ProxyCommand nc -X 5 -x 127.0.0.1:7897 %h %p
```

用 B 时 `nc` 必须是 openbsd-netcat（支持 `-X 5`），GNU netcat 不认这个参数。

## 私钥口令（2026-11-19 复核）

> [!warning] 当前状态
> 私钥文件一旦被同账号进程读到，就能直接冒用 GitHub、Gitee 和 `server2`。本文不记录当前口令状态；建议按下面步骤加口令。
> 检查方法：`ssh-keygen -y -P '' -f ~/.ssh/id_ed25519` 如果成功，说明还没有口令。

```bash
# 1. 备份到权限 600 的临时位置（确认能用后立刻删）
cp -a ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.bak.$(date +%F-%H%M)

# 2. 加口令：旧口令直接回车，新口令输两次
ssh-keygen -p -f ~/.ssh/id_ed25519

# 3. 让 agent 记住（每次登录输一次）
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

- 公钥不变，GitHub/Gitee 上不用重新添加；指纹也不变。
- `~/.ssh/config` 的 `Host *` 里加 `AddKeysToAgent yes`（可选），以后第一次用自动进 agent。
- 验证：`ssh-keygen -y -P '' -f ~/.ssh/id_ed25519` 应报错；`ssh -T git@github.com` 仍应成功（exit 1 正常）。
- 坑：忘了口令 = 丢 key，口令存密码管理器；确认新口令能登录后立刻删 `.bak`，长期备份放加密容器或离线 U 盘。
- 不要 `ForwardAgent yes`；跳板用 `ssh -J`。

完整威胁模型和 P0/P1/P2 优先级见 [安全与账户](../系统/安全与账户.md)。

## 验证

```bash
git -C ~/SomeThingFunny/How_To_Waste_Four_Years remote -v
git -C ~/SomeThingFunny/How_To_Waste_Four_Years status -sb
git -C ~/SomeThingFunny/How_To_Waste_Four_Years log --oneline -1
```

- 预期：`origin` 指向 `git@github.com:fghmnst/How_To_Waste_Four_Years.git`；分支 `## main...origin/main`；HEAD = `207a281 小改readme`。
- 最近实测（2026-11-18 10:47）：以上全部符合，`.git` 体积 1.5 MB，工作区干净，无 `.gitattributes`/LFS。

身份一致性：

```bash
git config --global --get user.email        # 应为 <GitHub noreply>
curl -s https://api.github.com/users/fghmnst | grep '"id"'
```

## 风险与坑

- **`ControlMaster auto` + `ControlPersist 10m` 是未来最可能咬人的一处**。睡眠唤醒、切 WiFi、Clash 换节点后，旧 mux socket（`~/.ssh/cm-*`）会变成“连不上也不报错”的僵尸，症状正是 `git fetch` 卡住不动。清理：

  ```bash
  ssh -O exit github.com 2>/dev/null; rm -f ~/.ssh/cm-*
  ```

- `ssh -T git@github.com` 的 **退出码 1 是正常的**（GitHub 不给 shell），别当成失败。
- 现在 `ssh -G github.com` 的 `user` 是 `fghmnst`（本地用户名），因为 `Host *` 没写 `User git`。**不影响 git 命令**（URL 自带 `git@`），但裸 `ssh github.com` 行为会不一样；加了上面的 `Host github.com` 段后才统一。`identityfile` 目前是默认那串（`id_rsa`、`id_ecdsa`、`id_ed25519`…），实际只有 `id_ed25519` 存在，所以暂未触发“试太多 key 被拒”。
- 判断“是不是代理问题”的顺序：先 `ssh -v -T git@github.com` 看卡在哪一步，再看 `grep -c github.com ~/.ssh/known_hosts` 是否为 1，最后才考虑 ProxyCommand/TUN。**不要给一条本来能直连的链路加代理**。
- https 与 ssh 是两套身份：`https://github.com/...` 走代理 + token，`git@github.com:...` 走 22 + SSH key。换 remote 地址时要同步想到这一点。
- 仓库放在 `~/SomeThingFunny/` 而不是 `~/项目/`，是当时的实际选择；`~/项目` 仍为空。

## 相关

- [代理与 Shelly 新闻](代理与%20Shelly%20新闻.md)
- [关闭 Clash 后终端断网](关闭%20Clash%20后终端断网.md)（代理策略：默认直连、按需开 TUN；`~/.zshenv` 已于 2026-11-19 清空）
- [VPN 与代理工具](VPN%20与代理工具.md)
- [安全与账户](../系统/安全与账户.md)（私钥口令、AUR 审查、威胁模型）
- [2026-11-18](../日志/2026-11-18.md)
- [2026-11-19](../日志/2026-11-19.md)
- [00 索引](../00%20索引.md)
- session：`ses_e1381283dffexBzdTPxdC7LhpU`
