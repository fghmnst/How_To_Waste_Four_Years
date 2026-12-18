---
date: 2026-11-14
tags:
  - 决策
  - linux
  - 项目
---

# HONOR FMB-P Arch 双系统：想做清单

> 2026-11-14 调研。结论先说：**技术上可行，但不是“普通双系统”，而是长假项目；本学期不排期。** 最大的坑是这台机器的 BIOS ACPI/DSDT 缺陷——触摸板/触摸屏必须打社区补丁；Secure Boot、BitLocker、ESP、Wi-Fi、指纹也各有坑。优先走 **CachyOS 验证路线**；原版 Arch 也能做，但更手动。
>
> **启动条件**：长假 ≥3 天；重要数据已备份；BitLocker 恢复密钥已保存；有 USB 鼠标和空 U 盘。若 WSL 已满足开发需求，则不必装。
>
> **一句话选择**：想少折腾 → CachyOS；想学 Arch/完全掌控 → 原版 Arch；只是要个稳定开发环境 → 先继续用 WSL，别急。

> [!note] 这篇怎么用
> 这不是教程，是“可行性评估 + 折腾清单”。真要动手时从「九、长假执行清单」开始；前面用来理解为什么。

## 一、这台机器（2026-11-14 快照）

| 项目 | 情况 |
|---|---|
| 型号 | HONOR MagicBook Pro 14 2025（FMB-P） |
| CPU / GPU | Intel Core Ultra 5 225H / Intel Arc 130T |
| 内存 / 硬盘 | 32GB / 1TB YMTC PC411 NVMe |
| 屏幕 | 3120×2080 120Hz OLED |
| Windows | 11 家庭中文版 25H2（Build 26200），UEFI/GPT |
| 安全启动 | **已关闭** |
| 快速启动 | **已关闭** |
| 休眠 | **开启** |
| 磁盘 | C: 300GB（剩 ~138GB）；D: 624GB（剩 ~596GB）；Windows ESP 仅 **300MB**；另有 27GB 恢复分区等，共 7 个分区 |
| BIOS | 1.15（2025-12）；社区已验证 1.13/1.16 有同一个 DSDT bug；1.17 已发布但未知 |
| 存储控制器 | 标准 NVMe，不是 Intel VMD/RAID，**不需要改 BIOS 的 SATA 模式** |

> [!warning] 两个前提
> 1. 以上是 2026-11-14 的快照，动手前重新核对（尤其剩余空间和 BIOS 版本）。
> 2. 现在是在 WSL 里跑 Ubuntu；**WSL 正常不代表直装正常**，它不接触固件、ACPI、电源管理。

## 二、术语小词典

| 词 | 大白话 |
|---|---|
| ACPI | 一套让操作系统知道“主板上有哪些硬件、怎么省电”的规范 |
| DSDT | ACPI 里最重要的“硬件说明书”之一；这台机器的说明书写坏了 |
| ESP | EFI 系统分区，FAT32，放 bootloader/内核；Windows 已有一个 300MB 的 |
| Secure Boot | 固件只允许“签过名”的 bootloader 启动；关着最省事 |
| BitLocker / 设备加密 | Windows 的全盘加密；改分区/固件可能要求恢复密钥 |
| GRUB / Limine | 启动菜单程序（bootloader）；GRUB 对双系统更灵活，Limine 是 CachyOS 默认 |
| initramfs | 开机早期加载的“迷你系统”；可以把修好的 DSDT 塞进去 |
| DKMS | 内核模块的“随内核更新自动重编译”机制；风扇/背光/指纹驱动会用到 |
| CachyOS | 基于 Arch 的发行版，带优化包、定制内核和安装器 |
| VM / 虚拟机 | 用软件模拟一台电脑；适合演练配置，不能验证真实硬件 |

## 三、问题清单（按影响排序）

| 问题 | 会发生什么 | 处理难度 |
|---|---|---|
| **ACPI/DSDT 缺陷** | 触摸板/触摸屏失效；老内核/Ubuntu 安装器可能看不到 NVMe/USB；Arch 7.x 能看盘但触摸板仍死 | **高：必须打 DSDT 补丁** |
| **Secure Boot** | 未签名的 Arch 启动不了；这台 BIOS 切换 SB 会清自定义密钥 | 中高：建议保持关闭 |
| **BitLocker/设备加密** | 改分区/引导可能触发恢复；D 盘加密则 Linux 读不了 | 中高：先备份密钥/暂停 |
| **分区/ESP** | 没有未分配空间；300MB ESP 偏小 | 中：缩 D + 新建 2–4GB ESP |
| **Windows 休眠** | Linux 挂 D 读写可能损坏 NTFS | 中：关闭休眠 |
| **Wi-Fi 热重启** | 间歇性没有 Wi-Fi | 中：冷启动绕过 |
| **指纹** | 需第三方驱动；Windows 会清 Linux 指纹模板 | 低：可不用 |
| **声音/键盘** | 新内核基本 OK；旧内核需启动参数 | 低 |
| **挂起/风扇/背光/电池/HDR** | S0ix only；DKMS/EDID；BIOS 1.15 无电池阈值 | 低–中 |
| **BIOS/Windows 更新** | 可能重置 SB/引导顺序；BIOS 更新后 DSDT 要重打 | 中：长期维护 |

## 四、关键问题详解

### 1. ACPI/DSDT：最大的坑

DSDT 可以理解成“BIOS 给 Linux 的硬件说明书”。这台机器的说明书写坏了：加载时执行 `NFC0` 里的 `GNUM(0x0014080A)`，触发有问题的 `GINF`，导致整张表加载中断，半个 ACPI 命名空间建不起来。结果就是：

- 触摸板节点不存在，触摸板不能用。
- 触摸屏不工作。
- 在某些内核/安装器上，还会连带影响 NVMe/USB（Ubuntu 安装器有“看不到盘”的报告；Arch 7.x 实测 NVMe/USB 正常，只有触摸板/触摸屏死）。

**当前 Arch 7.x 的实际情况**：CachyOS 团队在 7.1.3 上实测，系统能装、能启动，NVMe/USB 正常，但触摸板/触摸屏是死的；安装时要用 USB 鼠标，触摸板/触摸屏要打补丁才能恢复。

**修法不是刷 BIOS**，而是在 Linux 启动时加载一份修正过的 ACPI 表：

1. 在**物理机 live USB** 里 dump 本机 DSDT：`/sys/firmware/acpi/tables/DSDT`。
2. 用 `iasl` 反编译，删掉 `NFC0` 里的两行加载时调用（或整个 NFC0 块），把 OEM revision 从 `0x02` 提到 `0x03`，重新编译成 AML。
3. 把 AML 放到 `/etc/initcpio/acpi_override/dsdt.aml`，在 `/etc/mkinitcpio.conf` 的 `HOOKS` 里加 `acpi_override`，运行 `mkinitcpio -P`；或者用 GRUB 的 `acpi /dsdt.aml`。

> [!important] 三个要点
> - **补丁只影响 Linux 启动，不改 BIOS，也不影响 Windows。**
> - **每次 BIOS 更新后要重新 dump/重新打补丁。**
> - **不要直接拿别人的 AML 就上**：你的 BIOS 是 1.15，社区验证的是 1.13/1.16；中国版还有“需要用 global DSDT”的案例。最稳是自己 dump 自己打；用现成补丁时先试 global 版，并在 `dmesg` 里确认 `ACPI: Table Upgrade: override` 生效。

触摸屏打补丁后会活，但还要用 udev 规则屏蔽它附带的假键盘接口，否则会有幽灵按键/麦克风静音灯闪烁。CachyOS 的 `honor-fmbp-config` 包已经处理；原版 Arch 需要自己加规则。

参考：见文末「十一、参考」里的 DSDT 补丁仓库和 Arch Wiki。

### 2. Secure Boot / BitLocker

**Secure Boot**：现在关着，这是最省事的；Arch ISO/GRUB 都没签名，SB 开着就启动不了。除非你要在 Windows 玩强制 SB 的反作弊游戏（Valorant/FACEIT 等），否则建议保持关闭。

要开 SB 的话，这台 BIOS 没有 key management，只有开/关，而且从关切到开会清掉自定义密钥；必须按 CachyOS 的 **sbctl + Limine** 流程，且 DSDT override 在 SB 下只是靠内核加载顺序的漏洞，未来内核可能失效。

**BitLocker/设备加密**：在 Windows「设置 → 隐私和安全性 → 设备加密」确认。如果开了：

- 先把恢复密钥存到微软账户/U 盘。
- 改分区/固件前用 `manage-bde` 暂停保护，装完再恢复。
- D 盘如果也加密，Linux 不能直接读，只能 `dislocker` 或留 Windows 用。
- 改固件/引导后，Windows Hello PIN/指纹也可能要重新设置；确保 Microsoft 账户密码可用。

### 3. 分区 / ESP

盘上已经没有未分配空间，需要从 **D 盘**缩。D 剩 596GB，缩 **150–250GB** 很容易；用 Windows 磁盘管理，不要用 Linux 缩 NTFS。

缩完在 D 后面建：

- **2–4GB 新 ESP**（FAT32、esp 标志）
- **150–250GB root**（ext4 或 btrfs）
- 可选 swap（要 Linux 休眠就 ≥32GB，否则 zram/小 swap 即可）

**Windows 的 300MB ESP 不要动。** 新建 ESP 可以避免 Windows 更新碰 Linux 引导，也避免 300MB 被多内核/UKI 塞满。

| 引导方式 | 建议布局 |
|---|---|
| GRUB（原版 Arch 推荐） | `/boot` 放 root；新 ESP 挂 `/efi`，只放 `grubx64.efi` |
| systemd-boot / UKI | ESP 挂 `/boot`，至少 2GB |
| Limine（CachyOS 默认） | ESP 挂 `/boot`，至少 2GB |

要 LUKS 的话，GRUB 对 LUKS2 Argon2 支持有限，建议 systemd-boot/UKI 或 PBKDF2。

### 4. Windows 休眠 / NTFS

快速启动已经是关的，但**休眠还开着**。Windows 休眠后 NTFS 是脏的，Linux 挂 D 读写可能损坏；建议管理员运行：

```powershell
powercfg /h off
```

或者永远不要在 Windows 休眠后挂 D。关闭休眠还能删掉 C 盘的 `hiberfil.sys`。

### 5. Wi-Fi / 指纹

**Wi-Fi**：AX201 有 `iwlwifi` 驱动，但这台机器有“热重启后 Wi-Fi 消失”的已知案例：Arch 7.2.9 上大约每隔一次 `reboot` 就没 `wlan0`，冷关机再开恢复。双系统切换尽量**关机再开机**，不要 restart；如果持续出现，可尝试降级 `linux-firmware-intel`。

**指纹**：EgisTec ET171，需要 libfprint 的 SDCP 第三方包；更麻烦的是 **Windows 会把 Linux 在传感器里注册的模板清掉**。想用 Linux 指纹，就在 Windows 设备管理器里禁用指纹设备，否则每次进 Windows 都要重录；不想折腾就跳过。

### 6. 挂起 / 风扇 / 背光 / 电池 / HDR / 更新

- 这台是 **S0ix-only**，`/sys/power/mem_sleep` 只有 `s2idle`；**不要**按网上教程强开 S3/deep，会硬冻结。休眠 S4 可以，但 swap 要 ≥ RAM。
- 风扇转速、键盘背光、电池阈值需要社区 DKMS/EC 驱动；电池阈值还要 **BIOS ≥1.16**，你的 1.15 不行。
- OLED HDR 在 KDE 下要 EDID 补丁，GNOME 正常；续航/风扇调度可能不如 Windows。
- BIOS 1.17 已出，但 1.16 没修 DSDT；更新后要重新 dump/打 DSDT，而且可能把 SB 重新打开、重置启动顺序。
- Windows 大版本更新也可能把 Windows Boot Manager 放回第一；留一个 Arch live USB，出问题用 `efibootmgr`/F12 修。
- **不要用荣耀一键恢复**，它可能按整盘恢复，清掉 Linux。

## 五、CachyOS 是什么

**一句话**：CachyOS 是一个基于 Arch Linux 的滚动发行版，主打“性能优化 + 开箱即用”。它 2021 年 7 月由 Peter Jung（ptr1337）和 Vladislav Nepogodin（vnepogodin）发起；底层仍然是 Arch——`pacman`、AUR、Arch Wiki 都能用，不是另起炉灶的独立系统。

它主要做了这些：

- **优化仓库**：把 Arch 的包按 `x86-64-v3`、`x86-64-v4`、`Zen4+` 重新编译，部分核心包加 LTO/PGO/BOLT。你的 Core Ultra 5 225H 预计用 **v3**（v4 需要 AVX-512，Arrow Lake 消费级一般没有），安装器会自动选。
- **定制内核**：默认 `linux-cachyos`，Clang ThinLTO + AutoFDO，EEVDF 调度器做了桌面响应优化；另有 `linux-cachyos-bore`、`sched-ext`、`BMQ`、`RT`、`LTS`、`hardened` 等变体。
- **安装器**：图形化 Calamares + CLI 安装器；可选 **17+ 桌面环境/窗口管理器**，默认 **KDE Plasma**；启动器可选 **Limine（默认）、GRUB、systemd-boot、rEFInd**。
- **默认配置**：默认 **Btrfs + Snapper** 快照（安装时可换 ext4/xfs）；预装 CachyOS Hello、Package Installer、`rate-mirrors` 等工具。
- **硬件检测**：`chwd` 自动识别 GPU/网卡并装驱动，对新硬件比较友好。
- **游戏向**：Steam/Proton/Wine/MangoHud/gamemode 一套；还有面向掌机的 **Handheld Edition**。

| | CachyOS | 原版 Arch | EndeavourOS | Manjaro |
|---|---|---|---|---|
| 安装 | 图形/CLI | 手动 | 图形 | 图形 |
| 软件源 | Arch + 优化仓库 | Arch 官方 | Arch 官方 | 独立延迟仓库 |
| 内核 | 定制多版本 | 官方 | 官方 | 官方 |
| 默认 | KDE + Limine + Btrfs | 无 | 多选 | 多选 |
| 适合 | 想少折腾的性能/游戏用户 | 想完全掌控 | 想接近 Arch 但有安装器 | 想延迟更新 |

**优点**：省去 Arch 手动安装/配置；开箱有性能优化、Btrfs 快照、KDE、游戏工具；仍然是 Arch，包新、AUR 全。

**缺点**：仍是滚动发行版，更新可能翻车；需要 Arch 排错能力；社区比 Arch/Ubuntu 小；性能提升日常不一定明显；默认配置比较有主见；安装需要联网。

### 为什么它是这台机器最省事的路线

`drphilth/honor-magicbook-pro-14-cachy` 就是按 **CachyOS + Limine + KDE** 验证的，DSDT、风扇/背光 DKMS、指纹、HDR 都打包了。CachyOS 的默认组合正好和它的 runbook 对上；它的仓库还提供 remaster 脚本，可以把 DSDT/包直接塞进 ISO。**但 CachyOS 不会自动解决 DSDT 问题**：原版 ISO 启动后触摸板还是死的，需要 remaster 过、带 DSDT 的 ISO，或者用 USB 鼠标安装，并在首次启动前把 DSDT 放进新系统。

> [!tip] 原版 Arch + GRUB 的注意点
> CachyOS 的 `honor-fmbp-dsdt` 包默认按 Limine 配置；如果你用原版 Arch + GRUB，要把 AML 放到 `/etc/initcpio/acpi_override/` 并用 `acpi_override` hook，不要照搬它的 Limine 配置。

## 六、原版 Arch vs CachyOS

| | 原版 Arch | CachyOS |
|---|---|---|
| 安装 | 手动 `archinstall`/命令 | 图形/CLI 安装器 |
| 默认引导 | 自己选（建议 GRUB） | Limine（默认） |
| 包 | Arch 官方通用包 | Arch + CPU 优化包 |
| 这台机器的补丁 | 手动打 DSDT、装 DKMS | 社区包基本打包好 |
| 适合 | 想学 Arch、完全掌控 | 想少折腾、快点用上 |
| 风险 | 步骤多、容易漏 | 滚动更新、默认配置多 |

**建议**：第一次装、目标“能日常用” → CachyOS；目标“学 Arch/自己掌控每一层” → 原版 Arch + 本文清单。若 WSL 已够用，就别装。

## 七、VM 预演方案

**可以，而且推荐。** 但要区分：

| 做法 | 可行性 | 说明 |
|---|---|---|
| A. VM 里装好 Arch，保存整个磁盘/分区，恢复到物理盘 | 可行但坑多 | 硬件不同，initramfs/fstab/引导/UUID/驱动都要重做；不推荐第一次双系统这么做 |
| B. VM 里准备配置/脚本/包缓存/定制 ISO，物理机正式安装 | **推荐** | VM 验证流程，物理 live USB 验证硬件，最后正常安装 |

### VM 能帮你做什么

- 验证 **UEFI/GPT** 安装流程，练习分区：2–4GB ESP + root + swap。
- 验证 **GRUB / Limine / systemd-boot** 配置。
- 试桌面环境、dotfiles、systemd 服务、udev 规则、软件包组合。
- 生成 `pacman -Qqe` 包列表、AUR 列表、`post-install.sh`。
- 用 `archiso` 做**自定义 Arch ISO**，把 DSDT、离线包、脚本塞进去。
- 测试 Btrfs/Snapper 快照、回滚、离线包缓存。

### VM 不能帮你做什么

这些必须在物理机上验证：

- **FMB-P 的 DSDT/触摸板/触摸屏**：VM 的 ACPI 是虚拟的，不是这台机器的；在 VM 里加载真实 DSDT 可能报错或无效。
- **Wi-Fi、GPU、音频、挂起/休眠、指纹、风扇、键盘背光、电池、HDR**。
- **Secure Boot / BIOS 开关 / BitLocker / Windows 双启动**。
- **性能调优/调度器对比**：VM 数据不可迁移，别在 VM 里调 BORE/sched-ext 然后当真。

### 推荐工作流

1. **物理 live USB（先不装）**：Arch 2026.11.01，UEFI 启动，插 USB 鼠标；确认 `lsblk` 看到 `nvme0n1`、键盘可用；把 DSDT dump 到 U 盘；可临时用 GRUB `acpi /dsdt.aml` 验证触摸板。
2. **VM 里演练和定制**：VM 用 **UEFI + GPT**（不要 BIOS/CSM），同版本 ISO，分区布局和物理机一致；装好后配桌面/dotfiles/脚本；把物理机 dump 的 DSDT 拷进 VM，用 `iasl` 打补丁；可选做自定义 ISO。
3. **保存到 U 盘**：建议 exFAT 或 Ventoy + 数据区：
   ```text
   /iso/           自定义或原版 Arch ISO
   /packages/      pacman 包列表、离线包缓存
   /configs/       dotfiles、/etc 片段（不要带 fstab/initramfs/引导项）
   /scripts/       post-install.sh、分区/引导脚本
   /dsdt/          物理机 dump 的 DSDT + 编译好的 AML
   SHA256SUMS
   README.md
   ```
4. **物理机正式安装**：从 U 盘启动，缩 D、建新 ESP/root、装 Arch；首次重启前把 DSDT 放进 `/etc/initcpio/acpi_override/`，加 `acpi_override` hook，`mkinitcpio -P`；然后跑 post-install 脚本，装 HONOR DKMS/config 包，最后验证。

### 如果你坚持克隆 VM 系统

可以做，但要按“迁移”而不是“复制”来做：

- **不要 `dd` 整块虚拟盘到物理盘**，那会覆盖 Windows。
- 用 `rsync -aHAX --numeric-ids` 或 `tar` 复制 root；ESP 重新建、bootloader 重新装。
- `arch-chroot` 后：`genfstab -U / > /etc/fstab`、更新 `/etc/crypttab`、`mkinitcpio -P`、`grub-install`/`bootctl install`/Limine 安装。
- 重新生成 `/etc/machine-id`、SSH host keys。
- 删除 VM 专用包：`virtualbox-guest-utils`、`open-vm-tools`、`qemu-guest-agent`、`spice-vdagent` 等。
- 检查 hostname、网络、GPU/音频配置；VM 的 `/etc/fstab`、`/etc/X11`、NetworkManager 连接不要直接带。
- 重新安装 `intel-ucode`、`linux-firmware`、`sof-firmware`、`mesa`、`vulkan-intel` 等物理机需要的包。
- 最后仍然要重新放 DSDT、重建 bootloader 配置、`efibootmgr` 建启动项。

## 八、风险与“不做什么”

- **不排进本学期计划**：这是长假项目，不新增主场，不挤占数据结构/电学主线。
- **不删 Windows ESP/恢复分区**；不要用荣耀一键恢复。
- **不用 Linux 缩 NTFS**；缩 D 只在 Windows 磁盘管理里做。
- **不随便开 Secure Boot**；除非你确认需要，并且愿意走 sbctl+Limine 流程。
- **不在 Windows 休眠后挂 D 读写**。
- **不把 VM 的 fstab/initramfs/引导项直接搬到物理机**。
- **不买第二块 SSD**，除非先确认有空余 M.2 槽且预算允许；加装 SSD 是最干净的物理方案，但不是必需。

## 九、长假执行清单

> [!tip] 最小可行目标（MVP）
> Windows 和 Arch 都能启动；触摸板可用；Wi-Fi/声音正常；DSDT override 生效。指纹、HDR、电池阈值、风扇转速、键盘背光都算“完整体验”，可后补。

### Phase 0：评估与准备

- [ ] 确认长假 ≥3 天，且 WSL 不是已经够用；决定是否真要装
- [ ] 备份 Windows/重要数据；准备 Windows 恢复 U 盘
- [ ] 确认 BitLocker/设备加密状态；保存恢复密钥；必要时暂停保护
- [ ] 管理员运行 `powercfg /h off`
- [ ] 记录 Windows 分区布局；确认 D 盘可缩 150–250GB
- [ ] 准备 USB 鼠标、≥8GB U 盘、Arch 2026.11.01 ISO
- [ ] 可选：BIOS 更新到 1.17（先看社区反馈；更新后确认 SB 关；之后重打 DSDT）

### Phase 1：物理 live USB 验证（不装）

- [ ] UEFI 启动 Arch ISO；`cat /sys/firmware/efi` 确认是 UEFI
- [ ] `lsblk` 看到 `nvme0n1`；键盘可用；能联网
- [ ] 把 `/sys/firmware/acpi/tables/DSDT` dump 到 U 盘
- [ ] 可选：临时 GRUB `acpi /dsdt.aml` 测试触摸板
- [ ] 记录 Wi-Fi/声音/挂起是否工作
- [ ] 若 live USB 看不到盘或键盘不可用，**先停**，不要动硬盘

### Phase 2：VM 定制与演练

- [ ] VM 用 UEFI + GPT，同版本 Arch ISO
- [ ] 按 2–4GB ESP + root（+swap）分区，和物理机一致
- [ ] 选好 bootloader（原版 Arch 建议 GRUB；CachyOS 用 Limine）
- [ ] 配桌面、dotfiles、systemd/udev、软件包
- [ ] 写 `post-install.sh`，在 VM 里跑通
- [ ] 用物理机 dump 的 DSDT 打补丁、编译 AML
- [ ] 可选：`archiso` 做自定义 ISO
- [ ] 导出 `pacman -Qqe`/`pacman -Qqm`，把配置包和包缓存放 U 盘

### Phase 3：物理安装

- [ ] Windows 磁盘管理缩 D；留出 150–250GB 未分配空间
- [ ] 新建 2–4GB ESP + root（+swap）；不要格式化 Windows ESP/恢复分区
- [ ] 安装 Arch；新 ESP 安装 bootloader；启用 `os-prober` 检测 Windows
- [ ] 首次重启前：DSDT 放到 `/etc/initcpio/acpi_override/dsdt.aml`；加 `acpi_override` hook；`mkinitcpio -P`
- [ ] 重启；`dmesg | grep -i 'Table Upgrade'` 确认 override；触摸板是否恢复
- [ ] 安装 HONOR DKMS/config 包；指纹可选
- [ ] 验证声音、挂起、Wi-Fi、亮度、HDR
- [ ] `efibootmgr` 把 Arch 放第一；确认 Windows 仍能启动

### Phase 4：收尾

- [ ] 从 Arch 重启进 Windows，确认 BitLocker 不要求恢复（若开了）
- [ ] 决定 Windows 休眠是否恢复；若恢复，Linux 永不挂 D 读写
- [ ] 保留 Arch live USB；记录本次用的 ISO/内核/BIOS 版本
- [ ] 在本文「决策记录」里补实际结果与踩坑
- [ ] 后续 BIOS/内核/Windows 大版本更新后复查 DSDT、引导顺序、快速启动

## 十、决策记录

- **2026-11-14**：完成调研并留档。结论：技术上可行，但属于长假项目，本学期不排期；优先 CachyOS 验证路线；启动前先做物理 live USB 验证 + 数据备份 + BitLocker 密钥保存。
- **放弃条件**：live USB 看不到盘/键盘不可用且无法解决；没有可靠备份；WSL 已满足需求；不愿接受后续维护成本。
- （以后每次实际折腾后在这里追加日期和结果。）

## 十一、参考

- CachyOS 官网：<https://cachyos.org/>
- CachyOS Wiki（为什么优化、安装、内核）：<https://wiki.cachyos.org/>
- 这台机器的 CachyOS/Arch 补丁与 runbook：<https://github.com/drphilth/honor-magicbook-pro-14-cachy>
- 这台机器的 Linux 兼容性记录：<https://github.com/colorcube/Linux-on-Honor-Magicbook-14-Pro>
- DSDT 补丁（denis-bb）：<https://github.com/denis-bb/honor-fmb-p-dsdt>
- Arch Wiki DSDT：<https://wiki.archlinux.org/title/DSDT>
- 指纹驱动（EgisTec ET171）：<https://github.com/drphilth/honor-fmbp-libfprint-sdcp>

## 关联

- [Windows 版本升级与更新暂停策略](../环境排障/Windows-版本升级与更新暂停策略.md)
- [somezhishi 索引](../somezhishi.md)
