# CachyOS 使用与排障手册

本目录记录 HONOR FMB-P（MagicBook 14 Pro）/ CachyOS / Hyprland 的安装、硬件与排障，目标是让遇到同样问题的人少走弯路。电脑参数与系统版本公开；凭据、校名、校园网地址未收录。

- [完整目录](00%20索引.md)

## 重点内容

- **硬件**：DSDT 覆盖（电池/触控板/Fn 亮度）、U 盘无法识别、亮度与续航、风扇与散热。
- **桌面**：Hyprland Lua 配置、Noctalia 与快捷键、内屏刷新率与功耗。
- **网络**：关闭 Clash 后终端断网、TUN 模式、Git/SSH、代理与镜像。
- **软件**：Nvim、VS Code、Obsidian、Chrome、ClamAV、滚动截图。
- **包管理**：CachyOS 镜像新鲜度、升级后 Noctalia 桌面消失、缓存策略。

> 命令中的设备名、UUID、分区号请按自己的机器替换；不要直接照抄 `grub-install`、分区、DSDT 覆盖等高风险命令。
