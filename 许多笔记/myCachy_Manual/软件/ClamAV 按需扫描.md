---
date: 2026-11-19
updated: 2026-11-19 00:55
tags: [cachyos, 软件, 安全, clamav, 杀毒]
status: 仅决策
session: ses_e108cb036ffe0HwuSdbh7sO38u
---

# ClamAV 按需扫描

> [!success] 结论
> **不装常驻、不开实时监控**；只在“给 Windows 搬文件 / 扫 U 盘 / 扫只读挂载的 NTFS 目录”时，用**手动按需**形态：装 `clamav` 包，手动 `freshclam` 更新，手动 `clamscan` 扫描，不启用任何 systemd 服务。
>
> 当前**未安装**（2026-11-19 实测：`pacman -Q clamav` 未找到，`/var/lib/clamav` 不存在，`clamav-freshclam` inactive）。
>
> 它防不住 AUR 恶意 PKGBUILD、`curl | bash`、浏览器 0day、钓鱼——这些见 [安全与账户](../系统/安全与账户.md)。别把“装了杀毒”当成安全基线。

## 一、它能做什么 / 不能做什么

| 组件 | 作用 |
|---|---|
| `clamscan` | 单次扫描；进程内加载签名库，冷启动 20–60 秒，单线程 |
| `clamd` + `clamdscan` | 常驻守护进程，签名库常驻内存；重复扫描快，内存占用数百 MB 到 1 GB 量级 |
| `freshclam` | 更新签名库；支持增量脚本更新、代理、数字签名校验 |
| `clamonacc` | 基于 fanotify 的按访问扫描，Linux 专有 |
| `sigtool` / `clamconf` | 签名分析、配置自检 |

- 检测方式：特征、哈希、字节码、启发式、YARA 规则；能扫压缩包（zip/rar/7z，内置 libclamunrar）、Office 宏、PDF、PE/ELF、脚本。
- **做不到**：行为监控、勒索回滚、云查杀、漏洞利用拦截、驱动级 rootkit 检测。
- 检测率低于商业引擎；PUA、加壳、破解、游戏 mod 容易误报。
- 官方定位更偏“邮件网关 + 按需扫描器”，不是 Windows 式的实时防护。

## 二、本机实测（2026-11-19）

| 项目 | 结果 |
|---|---|
| 包 | `extra/clamav 1.5.4-2`（180 个文件） |
| 依赖 | `curl`、`libxml2`、`openssl-3`、`pcre2`、`libmspack`、`libmilter` 等 |
| 已安装 | 否；`/var/lib/clamav` 不存在 |
| 服务 | 未启用；包内提供 `clamav-daemon.service`、`clamav-freshclam.service`、`clamav-clamonacc.service`、`clamav-freshclam-once.timer` |
| 根分区 | 325G，可用 306G（2026-11-19 实测） |
| 内存 | 30 GiB，可用约 26 GiB |
| 签名库压缩包 | `main.cvd` 84.9 MB + `daily.cvd` 22.4 MB + `bytecode.cvd` 0.3 MB ≈ 108 MB |
| 解压后占用 | 约 0.7–1.2 GB（估算，装完以 `du -sh /var/lib/clamav` 为准） |
| 下载速度（25 秒采样） | 直连 `database.clamav.net` ≈ 200 KB/s；走 Clash `127.0.0.1:7897` ≈ 400 KB/s |
| 首次更新预计 | 5–10 分钟（超过“3 分钟就停”的阈值，要预留时间） |

### 代理是最大的坑

官方文档明确：**freshclam 的代理只能写在配置文件里**（`HTTPProxyServer` / `HTTPProxyPort`），不读 `~/.zshenv`；`sudo` 默认清环境变量，systemd 更不会继承。所以“浏览器能翻墙”≠“freshclam 能更新”。

- 直连可用（实测 200 KB/s），只是慢；不急着更新可以先不配代理。
- 配了代理后，**Clash 没开时更新会直接失败**，报错不明显。

## 三、什么时候值得装

值得：

- 经常从不可信来源下载文件，再搬到 NTFS 分区给 Windows 用。
- 要检查 U 盘、移动硬盘、别人给的压缩包。
- 想在不启动 Windows 的情况下，粗查 NTFS 分区里的下载目录。
- 给别人发文件前做一次体检（尤其 Windows 可执行文件）。

不值得：

- 想靠它“日常防毒”。Linux 桌面的现实风险是 AUR 构建脚本、`curl | bash`、浏览器 0day、SSH 密钥泄露、钓鱼。
- 想开实时监控替代 Windows Defender。真要保护 Windows 文件，Defender 的实时监控、云查杀、行为拦截更专业。
- 扫整个 `/`：`/proc`、`/sys`、`/dev`、`/run` 会产生大量错误，极慢且结果无意义。

## 四、手动按需安装

> 以下命令由你执行；需要 root 的已标注 `sudo`。

### 1. 快照与装包

```bash
sudo snapper -c root create -d "before clamav"
sudo pacman -S clamav
```

- 装包本身走 pacman，`snap-pac` 会自动留 pre/post 快照；手动快照是可选的保险。
- Arch 包默认不启用服务；装完必须确认。

### 2. 确认服务没被拉起

```bash
systemctl is-enabled clamav-daemon clamav-freshclam clamav-clamonacc 2>&1
systemctl is-active  clamav-daemon clamav-freshclam 2>&1
```

预期全是 `disabled` / `inactive`。若出现 `enabled`：

```bash
sudo systemctl disable --now clamav-daemon.service clamav-freshclam.service
```

### 3. 配代理（可选）

```bash
sudo cp -a /etc/clamav/freshclam.conf /etc/clamav/freshclam.conf.bak.$(date +%F-%H%M)
sudoedit /etc/clamav/freshclam.conf
```

取消注释并填：

```text
HTTPProxyServer 127.0.0.1
HTTPProxyPort 7897
```

不想引入“Clash 必须开着”的依赖，就接受直连。

### 4. 首次更新

```bash
sudo freshclam -v
```

- 预期末尾：`Database updated (xxxxxxx signatures) on ...`。
- 成功标志：`/var/lib/clamav` 下出现 `main.cvd`、`daily.cvd`、`bytecode.cvd` 及解压后的 `.hdb`/`.hdu` 等。
- 中途 Ctrl-C 会留残包，freshclam 下次会重下。

### 5. 扫描

```bash
mkdir -p ~/clamav-logs
clamscan -r -i --no-summary \
  --max-filesize=100M --max-scansize=400M \
  --exclude-dir='\.git$' --exclude-dir='node_modules' --exclude-dir='\.cache' \
  -l ~/clamav-logs/scan-$(date +%F-%H%M).log \
  ~/下载
```

参数：

- `-r` 递归；`-i` 只打印感染项（`--infected`）；`-l` 写日志便于回看。
- `--max-filesize` / `--max-scansize` 防止 zip 炸弹把扫描拖死。
- **不要加 `--remove`**。默认只报告；确认误报还是真货后再人工处理，或 `--move=` 到隔离目录。

扫只读 NTFS：

```bash
sudo mkdir -p /mnt/win-data
sudo mount -o ro /dev/nvme0n1p4 /mnt/win-data
clamscan -r -i -l ~/clamav-logs/win-$(date +%F).log /mnt/win-data/Users/xxx/Downloads
```

- 只读挂载，确认 Windows Fast Startup/休眠已关闭。
- 退出码：`0` 干净、`1` 发现感染、`2` 出错。**别把 2 当干净**。

## 五、验证：EICAR 测试串

EICAR 是业界标准的无害测试文件，用来确认签名库真的加载了。

```bash
cat > /tmp/eicar.com <<'EOF'
X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
EOF
clamscan /tmp/eicar.com
rm -f /tmp/eicar.com
```

- 预期：`Eicar-Test-Signature FOUND`，退出码 1。
- 没报：先跑 `clamconf` 看 `Database directory` 是否指向 `/var/lib/clamav`，再确认 `freshclam` 真的成功过。

## 六、风险与坑

1. **别扫 `/`**：排除 `/proc`、`/sys`、`/dev`、`/run`；不要扫 `~/.cache`、`.git`、`node_modules`。
2. **clamscan 单线程**：18 GB 全盘约 5–15 分钟；600 GB 的 NTFS 分区约 1.5–4 小时（估算，实测为准）。
3. **btrfs 压缩文件会先解压再扫**，速度低于普通文件。
4. **签名库在 `@` 子卷内**：snapper 的 timeline 快照当前是关闭的（`TIMELINE_CREATE=no`），只有 pacman 事务快照；影响可控。真在意可给 `/var/lib/clamav` 建嵌套子卷——btrfs 快照不包含嵌套子卷（可选进阶）。
5. **freshclam 别跑太勤**：官方 CDN 有频率限制；一天几次足够。无 UA 的裸 `curl` 可能拿到 403，正常客户端带 UA 没问题，别据此判断“被墙”。
6. **权限**：若 `sudo freshclam` 后 clamd 报数据库不可读，检查 `freshclam.conf` 的 `DatabaseOwner clamav` 和 `/var/lib/clamav` 属主。
7. **误报**：`--infected` 只报告；`--remove` 前必须人工确认。破解工具、加壳程序、游戏 mod 最容易中招。
8. **卸载要清干净**：`sudo pacman -Rns clamav` 不会删除 `/var/lib/clamav`（约 1 GB），需手动 `sudo rm -rf /var/lib/clamav`。

## 七、不推荐的形态

- `clamav-daemon` + `clamonacc` 实时监控：内存开销大、误报会锁文件、与 btrfs/snapper 交互复杂，桌面收益低。
- AUR 的 `clamtk`：会拉一堆 Perl GTK 依赖，界面不必要。
- AUR 的 `fangfrisch` / `clamav-unofficial-sigs`：第三方签名源，增加误报和冲突风险；本机不需要。

## 相关

- [安全与账户](../系统/安全与账户.md)（威胁模型、AUR 审查、SSH、钓鱼）
- [代理与 Shelly 新闻](../网络/代理与%20Shelly%20新闻.md)（Clash 7897、`~/.zshenv`）
- [更新策略与缓存](../包管理/更新策略与缓存.md)
- [2026-11-19](../日志/2026-11-19.md)
- session：`ses_e108cb036ffe0HwuSdbh7sO38u`
