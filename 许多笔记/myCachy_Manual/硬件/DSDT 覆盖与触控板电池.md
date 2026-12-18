---
date: 2026-11-15
updated: 2026-11-17 14:50
tags: [cachyos, 硬件, dsdt, 触控板, 电池, acpi]
status: 已解决
session: ses_e203beb89ffedUW1THQUJf4w9E
---

# DSDT 覆盖与触控板电池

> [!success] 结论
> 触控板消失和电量看不到是**同一个根因**：FMB-P 的 DSDT 在 `NFC0` 里于 ACPI 表加载阶段执行 `INT1 = GNUM (0x0014080A)`，ACPICA 报 `AE_AML_INTERNAL`，整个 DSDT 加载中止，EC 和 I2C-HID 触控板都没被枚举。
>
> 用 initramfs 的 `acpi_override` 加载修正后的 DSDT 后，`BAT0`/`ADP1` 和 `BLTP7853` 触控板都恢复。**当前主内核已生效；LTS 内核未打补丁。**

## 现象

- `/sys/class/power_supply/` 为空，`upower -e` 只有 `DisplayDevice`。
- `/proc/bus/input/devices` 没有触控板，`dmesg` 没有 `i2c-hid` 设备。
- 换内核、装驱动、调 libinput/Hyprland 都不会好，因为设备根本没被 ACPI 枚举。

## 根因与证据

```text
ACPI Error: AE_AML_INTERNAL, While resolving operands for [Index]
ACPI Error: Aborting method \_SB.GINF due to previous error
ACPI Error: Aborting method \_SB.GNUM due to previous error
ACPI Error: AE_AML_INTERNAL, [DSDT] table load failed
```

- 问题在 DSDT 的 `Device (NFC0)`：

```asl
CreateWordField (SBGF, 0x17, INT1)
INT1 = GNUM (0x0014080A)
```

- 这行在表加载阶段执行，此时还没有执行线程，`GNUM → GINF → Index` 报错，DSDT 加载中止。
- Windows 的 AML 解释器会跳过，所以 Windows 下电池/触控板正常；Linux 不会。
- BIOS 1.16 仍确认有同一个 `NFC0` bug；升级 BIOS 不是解决办法。

## 操作

> 需要 sudo，由我执行。只重建主内核，不动 LTS。

补丁内容：

- 删掉 `CreateWordField (SBGF, 0x17, INT1)` 和 `INT1 = GNUM (0x0014080A)`。
- OEM revision `0x00000002` → `0x00000003`。
- 删掉 13 个 `EFUN.CRFI` External、4 个 `PS0X/PS3X` External 及对应死代码块（standalone 编译需要）。
- `iasl -on -tc DSDT.dsl`，0 errors，生成约 522 KB `dsdt.aml`。

安装：

```bash
sudo mkdir -p /etc/initcpio/acpi_override
sudo cp dsdt.aml /etc/initcpio/acpi_override/
# HOOKS 末尾加 acpi_override
sudo mkinitcpio -p linux-cachyos
sudo reboot
```

备份与检查：

```bash
sudo lsinitcpio /boot/initramfs-linux-cachyos.img | grep -i dsdt
```

- 当前文件：`/etc/initcpio/acpi_override/dsdt.aml`。
- 当前配置：`/etc/mkinitcpio.conf` 的 HOOKS 末尾有 `acpi_override`。
- 原始备份：`/etc/mkinitcpio.conf.bak.honor-dsdt`、`/boot/initramfs-linux-cachyos.img.bak.honor-dsdt`。

## 验证

```bash
journalctl -k -b | grep -i "Table Upgrade"      # [DSDT- HONOR- ARL]
journalctl -k -b | grep -i "AE_AML_INTERNAL"    # 应为空
ls /sys/class/power_supply/                     # BAT0 / ADP1
upower -e                                       # battery_BAT0
grep -i -A5 -E "touchpad|GTP|BLTP" /proc/bus/input/devices
```

当前状态（2026-11-17 复核）：

- `BAT0` / `ADP1` 存在，`upower -e` 有 `battery_BAT0`。
- 触控板为 `BLTP7853:00 347D:7853 Touchpad`，`PROP=5`（clickpad）。
- DSDT 覆盖已生效，`AE_AML_INTERNAL` 为 0。

## 边界与风险

- **LTS 未打补丁**：`linux-cachyos-lts` 的 initramfs 仍是旧的；启动 LTS 时电池/触控板会再次消失。它是“无补丁救援入口”，不是完整可用环境。
- **BIOS 更新风险**：覆盖只在补丁表 OEM revision **严格大于**固件表时生效。若新 BIOS 的 DSDT revision ≥ 3，覆盖会被静默忽略；升级前先确认 revision。
- **Secure Boot**：当前关闭，lockdown 为 `[none]`。开启 Secure Boot 可能禁止 ACPI 覆盖；这台机型还有切换 Secure Boot 清自签 key 的已知问题，不建议动。
- **snapper/grub-btrfs 回滚**：回滚到打补丁前的快照可能把 `/etc` 和 `/boot` 一起回滚；回滚后检查 `Table Upgrade` 是否还在。
- **不要只删 AML 保留 hook**：下次 `mkinitcpio` 会报 “No ACPI table override files found!” 并失败；要删就两个一起删。
- **触控板型号**：是 BetterLife `BLTP7853`，不是 Goodix `GXT7863`；网上针对 `GXT7863` 的 hwdb 规则不适用。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-15](../日志/2026-11-15.md)
- [风扇与散热](风扇与散热.md)
- [亮度与续航](亮度与续航.md)
- [Hyprland Lua 配置](../桌面/Hyprland%20Lua%20配置.md)
- session：`ses_e203beb89ffedUW1THQUJf4w9E`（2026-11-15 23:12–11-16 00:48）
