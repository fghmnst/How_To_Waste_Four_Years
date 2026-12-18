---
date: 2026-11-28
updated: 2026-11-28 18:52
tags: [cachyos, 硬件, 内核]
status: 已解决
session: ses_dde4f1abaffeEQWL9v6ofKeFgp
---

# U 盘无法识别与内核升级未重启

> [!success] 结论
> U 盘本身没坏，USB 层也已枚举成功，但**运行时内核里有 `usb_storage`/`uas` 等模块缺失**：当天 15:50 升级了 `linux-cachyos 7.3.6-1 → 7.3.6-3`，而系统 15:29 启动、升级后没重启，仍在跑旧内核 `7.3.6-1-cachyos`，其 `/lib/modules/7.3.6-1-cachyos` 已被升级删除，模块无法加载 → 没有 `/dev/sda`。**重启到 7.3.6-3 后立刻恢复**，盘自动出现为 `/dev/sda`，用 `udisksctl` 挂载即可。

## 现象

- 插入 U 盘后 `lsblk` 里**完全没有 `sda`**，只有 `nvme0n1` 与 `zram0`。
- `lsusb` 能看到设备：`090c:2320 Silicon Motion ... YSUYVP-1TSN`；`lsusb -t` 显示 `Bus 004 Port 001, Class=Mass Storage, Driver=[none], 5000M` —— 设备枚举成功，但**没有绑定任何驱动**。
- 系统其他一切正常：WiFi、音频、摄像头、触控板、磁盘读写都照常，所以很容易误判成"U 盘坏了"或"接口坏了"。

## 根因与证据

三步坐实：**内核版本与模块目录不一致** + **驱动是模块不是内置** + **pacman.log 时间对得上**。

```bash
uname -r                                  # 7.3.6-1-cachyos（在跑的是旧的）
ls /usr/lib/modules/                      # 只有 6.18.65-1-cachyos-lts、7.3.6-3-cachyos
modprobe -n -v usb_storage                # FATAL: Module usb_storage not found in directory /lib/modules/7.3.6-1-cachyos
zgrep -E 'CONFIG_(USB_STORAGE|USB_UAS|EXFAT_FS|NTFS3_FS|FAT_FS)=' /proc/config.gz
grep linux-cachyos /var/log/pacman.log | tail -3
uptime -s
```

关键输出：

```text
CONFIG_USB_STORAGE=m
CONFIG_USB_UAS=m
CONFIG_FAT_FS=m
CONFIG_EXFAT_FS=m
CONFIG_NTFS3_FS=m

[2026-11-28T15:50:55+0800] [ALPM] upgraded linux-cachyos (7.3.6-1 -> 7.3.6-3)
[2026-11-28T15:50:59+0800] [ALPM] upgraded linux-cachyos-headers (7.3.6-1 -> 7.3.6-3)
启动时间 2026-11-28 15:29:40
```

要点：

1. 内核升级会把旧版本的 `/lib/modules/<旧版本>` **整个删掉**，正在跑的内核从此失去全部未加载模块的映射。
2. `usb_storage`/`uas` 是 `=m`（模块），启动时没用过就**从未加载过**，升级后**再也没有文件可加载**。
3. `CONFIG_SCSI=y`、`CONFIG_BLK_DEV_SD=y` 是内置的，所以 NVMe、已有 USB 外设全部正常 —— 这也解释了为什么"只有新插的 U 盘不认"。
4. `FAT/EXFAT/NTFS3` 同样是模块，所以即便拿到了块设备，未重启前也挂不上 exFAT。
5. 本次是 `7.3.6-1 → 7.3.6-3`，**内核版本号相同、只有 pkgrel 变了**，所以"`uname -r` 看着是 7.3.6，好像没升级"极具迷惑性；真正的判据是 pkgrel 与 `/lib/modules/` 目录名。

## 操作

> 本节命令均由用户执行；`sudo` 不动。重启前先做只读检查，确认 DSDT 覆盖随 initramfs 一起重建成功。

### 1. 重启前检查（sudo，只读）

```bash
sudo lsinitcpio /boot/initramfs-linux-cachyos.img | grep -i dsdt
sudo grep -n 'vmlinuz-linux-cachyos' /boot/grub/grub.cfg | head
sudo snapper -c root list | tail -5
```

判据：能看到 `dsdt.aml`；GRUB 指向 `/boot/vmlinuz-linux-cachyos`；有当天升级前后由 snap-pac 生成的 pre/post 快照。任一不满足就先别重启。

### 2. 重启

```bash
sudo reboot
uname -r        # 必须是 7.3.6-3-cachyos
```

### 3. 拔插一次 U 盘（重启前枚举过的设备不会自动重新绑定）

```bash
lsblk -f        # 出现 sda / sda1
```

### 4. 挂载访问（无需 sudo）

```bash
udisksctl mount -b /dev/sda1
# Mounted /dev/sda1 at /run/media/fghmnst/Ventoy
cd /run/media/fghmnst/Ventoy && ls
```

图形等价做法：打开 `dolphin`，左侧设备栏点 `Ventoy`，dolphin 走的是同一套 udisks，挂载点相同。

手动兜底（仅当 udisks 出错）：

```bash
sudo mkdir -p /mnt/ventoy
sudo mount -o uid=1000,gid=1000,umask=022,iocharset=utf8 /dev/sda1 /mnt/ventoy
```

exFAT 不存 Unix 权限，`uid/gid` 决定归属，`umask=022` 保证可写；不带这些参数会以 `root:root` 出现。

### 5. 安全弹出

```bash
lsof +f -- /run/media/fghmnst/Ventoy   # 无输出才继续
cd ~                                   # 终端别停在挂载点里
udisksctl unmount -b /dev/sda1         # 刷盘
udisksctl power-off -b /dev/sda        # 断电停转，之后拔出
```

## 验证

```bash
uname -r
lsusb -t | grep -i mass
lsblk -f
findmnt -S /dev/sda1 -o TARGET,FSTYPE,OPTIONS
journalctl -b -k --no-pager | grep -iE 'uas|usb-storage|Attached SCSI'
```

- 预期：`7.3.6-3-cachyos`；`Driver=uas`；`sda1 exfat Ventoy`；挂载选项含 `uid=1000,gid=1000,fmask=0022,dmask=0022,errors=remount-ro`。
- 最近实测（2026-11-28 18:31）：`scsi host0: uas`、`uas`/`usb-storage` 注册成功、`[sda] 1.00 TB`、`sda: sda1 sda2`；18:38 挂载到 `/run/media/fghmnst/Ventoy`。
- 弹出实测（18:44:32）：`udisksd: Successfully sent SCSI command SYNCHRONIZE CACHE` → `START STOP UNIT` → `Powered off /dev/sda` → `usb 4-1: USB disconnect, device number 2`，之后 `lsblk` 无 `sda`。
- 重启后 DSDT 仍生效的间接证据：`/sys/class/power_supply/` 有 `BAT0`/`ADP1`，`hyprctl devices` 有 `bltp7853:00-347d:7853-touchpad`。

## 风险与坑

- **不要 `insmod --force` 把新内核的 `usb-storage.ko.zst` 塞进旧内核**。vermagic 与结构体 CRC 都可能不匹配，最坏直接 panic 或静默写坏数据。重启 1 分钟的事，不值得冒险。
- **不要把 LTS 内核当绕路方案**：`linux-cachyos-lts 6.18.65-1` 的 initramfs 未打 DSDT 补丁，进去电池/触控板/Fn 亮度键立刻失效，而且同样要重启。详见 [DSDT 覆盖与触控板电池](DSDT%20覆盖与触控板电池.md)。
- **升级后不重启的通用症状**：已加载的模块继续工作，**任何"首次使用才加载"的模块全部失效**（新插 U 盘、新接蓝牙设备、某些 USB 网卡、exFAT/NTFS 盘）。所以"老设备都好、只有新设备不认"几乎就是这个原因。
- **只有 pkgrel 变的升级最难察觉**（7.3.6-1 → 7.3.6-3）。判断是否该重启看 `uname -r` 与 `/usr/lib/modules/` 目录名是否对齐，别只看版本号。
- **exFAT 无日志**：必须 `udisksctl unmount` 后再拔。`umount -l`（lazy）不算安全 —— 内核仍会往盘里写缓存，此时拔盘最易坏盘。`sync` 后直接拔同样不安全。
- 报 `target is busy` 时按 `sudo fuser -vm /run/media/<用户>/<卷标>` 找占用进程；最常见的元凶是停在挂载点里的 shell 或 dolphin 窗口。
- `Synchronize Cache(10) failed: Result: hostbyte=DID_ERROR` 是 `power-off` 断电顺序导致的**正常噪声**，紧跟其后就是 `USB disconnect`，不是故障。
- 这支 U 盘是 **Ventoy 启动盘**（`sda1` exFAT 卷标 `Ventoy` 931.5G + `sda2` vfat `VTOYEFI` 32M）。`VTOYEFI` 是引导分区，写入/格式化会毁掉启动能力；也不要在挂载状态下跑 `Ventoy2Disk` 这类直接写块设备的操作。exFAT 数据分区可以放心当普通 U 盘用。
- `udisksctl power-off` 之后再插回来，设备和盘符可能变化（`sda` → `sdb`），一律按 `lsblk -f` 现查，不要记死盘符。

## 相关

- 相关笔记：[DSDT 覆盖与触控板电池](DSDT%20覆盖与触控板电池.md)、[升级后 Noctalia 桌面消失](../包管理/升级后%20Noctalia%20桌面消失.md)、[更新策略与缓存](../包管理/更新策略与缓存.md)、[00 索引](../00%20索引.md)
- 日志：[2026-11-28](../日志/2026-11-28.md)
- session：ses_dde4f1abaffeEQWL9v6ofKeFgp
