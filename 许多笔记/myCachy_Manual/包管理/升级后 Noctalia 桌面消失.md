---
date: 2026-11-20
updated: 2026-11-20 21:35
tags: [cachyos, 包管理, pacman, paru, soname, noctalia, 镜像]
status: 已解决
session: ses_e06f65631ffeywbnZ3D69XPtpw
---

# 升级后 Noctalia 桌面消失

> [!success] 结论
> 不是配置丢失，是 **Noctalia 进程起不来**：2026-11-20 20:20 的升级把 `libjxl` 升到 soname 0.13，而 CachyOS 仓库里的 `noctalia`、`ffmpeg`、`imlib2` 还是按 0.12 编译的旧包，动态链接器找不到 `libjxl.so.0.12`。21:15 第二次 `pacman -Syu`（同步到更新的 CachyOS 数据库）自动换成重编版 `noctalia 5.5.0-2.1`，问题消失。**`~/.config` 下的配置全程未动。**
>
> 一句话判据：桌面壳消失时先跑 `ldd /usr/bin/noctalia | grep "not found"`，不要先怀疑配置。

## 现象

- 20:20 `paru -Syu` 成功；20:54 重新登录后顶栏、壁纸、通知、锁屏面板全没了，像“桌面配置被重置”。
- Hyprland 本身正常：`3120x2080@60`、`scale=2`、94 条键位、fcitx5 自启都在；`hyprctl monitors` 显示配置已加载。
- `pgrep -a noctalia` 为空；手动运行直接报错：

```text
noctalia: error while loading shared libraries: libjxl.so.0.12: cannot open shared object file
```

- 同一错误也出现在 `ffmpeg`、`mpv`、VLC 的 ffmpeg 插件、`gst-libav`（都链接 `libavcodec.so.63`）。

## 根因与证据

### 1. libjxl 换了 soname，CachyOS 重编滞后

- 20:20:12 升级 `libjxl 0.12.0-1.1 → 0.13.0-1`（来自 Arch `extra`）。
- 同一事务里 CachyOS 已重编的 `hyprgraphics 0.6.0-2.1` 依赖 `libjxl.so=0.13-64`，因此解析器必须拉 0.13。
- 但 CachyOS 的 `noctalia`、`ffmpeg`、`imlib2` 没跟着重编，仍链接 `libjxl.so.0.12`；系统里已没有这个文件。

```bash
ldd /usr/bin/noctalia | grep -i jxl
#     libjxl.so.0.12 => not found
```

### 2. 为什么 pacman 当时没报错

CachyOS 的包**没有写 soname 依赖**，pacman 无法在安装时发现不兼容：

```bash
pacman -Qi hyprgraphics | grep -o 'libjxl[^ ]*'
# libjxl.so=0.13-64        ← 已重编，有约束
pacman -Qi noctalia | grep -o 'libjxl[^ ]*'
# libjxl                   ← 只写包名，无 soname 约束
```

同样的情况：`ffmpeg`、`imlib2` 也只写 `libjxl`。

### 3. 为什么 `pacman -Qu` 是 0，extra 明明有新版

`/etc/pacman.conf` 的仓库顺序是：

```text
cachyos-v3 → cachyos-extra-v3 → cachyos-core-v3 → cachyos → core → extra → multilib
```

CachyOS 仓库排在前面，同名旧包会挡住 Arch `extra` 的新构建。20:57 时 `pacman -Si noctalia` 已能看到 `extra/noctalia 5.5.0-2`，但 `pacman -Qu` 仍显示 0 条升级。

### 4. 镜像滞后把“重编窗口”变成了事故

| 时间点 | 本地同步到的数据库 | 结果 |
|---|---|---|
| 20:20（paru） | `cachyos-extra-v3.db` = 11:19 构建 | 缺重编包，拉 Arch 的 0.13 顶替 → 半新半旧 |
| 21:05（pacman） | 同一文件变成 14:40 构建 | 含 CachyOS 重编包，21:15 一次修好 |

镜像实测（2026-11-20 21:26，TUN 已开）：

```text
USTC   cachyos-extra-v3.db  Last-Modified 06:40 UTC  → 落后 6h46m，速度 5.6 MB/s
krfoss cachyos-extra-v3.db  Last-Modified 13:21 UTC  → 落后 5m，  速度 1.8 MB/s
官方   mirror.cachyos.org   Last-Modified 2026-10-18 → 约 33 天，不可依赖
```

结论：**代理只改路径，不改镜像内容**；开 Clash TUN 不会让 USTC 的库变新。

### 5. 21:15 修复事务（CachyOS 官方补齐）

```text
libjxl   0.13.0-1   -> 0.13.0-1.1   (编译 12:09)
noctalia 5.5.0-1.1  -> 5.5.0-2.1    (编译 12:33)
ffmpeg   2:9.0.2-5.1 -> 2:9.1-1.1   (编译 13:56)
imlib2   1.13.0-1.1 -> 1.13.0-2.1
mpv      1:0.42.0-2.1 -> 1:0.42.0-3.1
mesa     3:26.2.6-1 -> 3:26.3.1-4
```

## 操作

> 需要 root 的命令由我执行；本次修复由 21:05 的 `sudo pacman -Syu` 完成。

```bash
# 1) 先重新同步一次仓库再全量升级
sudo pacman -Syu

# 2) 检查桌面壳是否恢复
ldd /usr/bin/noctalia | grep "not found"

# 3) 启动（当前会话不会自动拉起）
noctalia -d
pgrep -a noctalia
```

- **不需要**手动装 `extra/noctalia`：CachyOS 自己补的 `5.5.0-2.1` 比 extra 的 `5.5.0-2` 还新。
- **不要**降级 `libjxl` 到 0.12：会弄坏已按 0.13 重编的 `noctalia-greeter`、`hyprgraphics`、`glycin`、`webkit2gtk`（greeter 坏可能连图形登录都出问题）。
- 修完后建议重启一次：本次同时升级了 `mesa 26.3.1`，pacman 也提示 `Reboot is recommended`。

## 验证

```bash
ldd /usr/bin/noctalia | grep -i jxl        # 应指向 libjxl.so.0.13，且无 not found
ffmpeg -version | head -1                  # n9.1
mpv --version | head -1                    # v0.42.0
pacman -Qu | wc -l                         # 0（注意：0 不代表一定最新）
noctalia -d && pgrep -a noctalia
```

最近实测（2026-11-20 21:18）：

- `ldd`：`libjxl.so.0.13 => /usr/lib/libjxl.so.0.13`，无缺失
- `ffmpeg version n9.1`、`mpv v0.42.0` 正常
- `pacman -Qu` 为 0
- Noctalia 尚未启动（当前会话 20:54 启动，早于修复），需 `noctalia -d` 或重启

## 风险与坑

- **`pacman -Qu` 显示 0 不等于最新**：被 CachyOS 仓库优先级挡住时，`extra` 的新版不会出现在升级列表；用 `pacman -Si <包>` 看所有仓库，用 `pacman -Q <包>` 看实际版本。
- **CachyOS 包缺 soname 依赖**：`hyprgraphics` 有 `libjxl.so=0.13-64`，`noctalia`/`ffmpeg`/`imlib2` 只有 `libjxl`，所以升级时不报错、运行时才炸。大库换 soname 时都可能复现。
- **镜像新鲜度比速度重要**：USTC 快但可能滞后数小时；krfoss 慢一点但基本实时；官方 `mirror.cachyos.org` 实测是旧库。换镜像不需要代理。
- **大更新后别急着重启**：旧进程还活着时桌面可用，先 `ldd` 检查再重启，出问题还有活会话能修。
- **代理不解决这类问题**：Clash TUN/HTTP 代理只改变到达镜像的路径，不改变镜像上的内容，也不改变 ABI 兼容性。
- **快照**：snap-pac 自动建了 91（20:20 前）、92（20:20 后）、93（21:15 前）、94（21:15 后）。回滚会连内核/glibc 一起退，本次不需要。

> [!todo] 待办
> 写一个镜像新鲜度检测脚本：更新前对比 `/etc/pacman.d/cachyos-v3-mirrorlist` 各镜像的 `cachyos-extra-v3.db` 的 `Last-Modified` 与当前 UTC，落后太多就提示等待或换镜像。先记在 [00 索引](../00%20索引.md) 的待办里。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-20](../日志/2026-11-20.md)
- [更新策略与缓存](更新策略与缓存.md)
- [Noctalia 与快捷键](../桌面/Noctalia%20与快捷键.md)
- [代理与 Shelly 新闻](../网络/代理与%20Shelly%20新闻.md)
- [关闭 Clash 后终端断网](../网络/关闭%20Clash%20后终端断网.md)
- session：`ses_e06f65631ffeywbnZ3D69XPtpw`
