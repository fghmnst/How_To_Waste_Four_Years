---
date: 2026-11-17
updated: 2026-11-17 14:47
tags: [cachyos, 软件, obsidian, wayland, fcitx5]
status: 已安装待验证
session: ses_e17ffbcfaffe4V5KQ1A21hEpQ9
---

# Obsidian

> [!success] 结论
> 用仓库版 `extra/obsidian`，不要从官网下 deb/AppImage。当前已装 `obsidian 1.15.0-1`（依赖 `electron43 43.8.9-1`）。
>
> 但还差一步：**`~/.config/obsidian/user-flags.conf` 尚未创建**。不配这个文件，在你的 2x 缩放 + fcitx5 环境下，Obsidian 很可能仍走 XWayland，字会糊、中文输入可能不可用。

## 选型

| 选项 | 是否适合 | 原因 |
|---|---|---|
| `extra/obsidian` | ✅ 首选 | 有签名、依赖自动处理、跟系统更新、`pacman -Rns` 能干净卸载 |
| 官方 AppImage x86_64 | ✅ 备选 | 自带 Electron，输入法兼容性通常最接近上游；手动更新 |
| AppImage AArch64 | ❌ | ARM，架构不对 |
| Flatpak | ⚠️ | 社区维护、要装 runtime、沙盒对插件/文件访问更保守 |
| deb / rpm | ❌ | Arch 没有 dpkg/rpm 数据库 |
| Snap | ❌ | snapd 在 Arch 上集成差 |

- 本机是 x86_64 + glibc，仓库包正好匹配；不需要 v3 专用版。
- 截至 2026-11-17：仓库 `1.15.0-1`，上游 `1.15.1`，差一个小版本，等 `pacman -Syu` 即可，不值得为此换 deb。
- 滚动版先 `sudo pacman -Syu` 再装，避免部分升级；不要只 `pacman -Sy`。

## 当前状态

- 已安装：`obsidian 1.15.0-1`、`electron43 43.8.9-1`。
- `~/.config/obsidian/` 已生成（2026-11-17 14:28 首次启动）。
- `~/.config/obsidian/user-flags.conf` **不存在**。
- 应用当前已关闭，无法用 `hyprctl clients` 判断运行时是否 XWayland。

## 必做：Wayland + 输入法

> 由我执行。改完必须**完全退出 Obsidian 再启动**，不是 reload。

```bash
mkdir -p ~/.config/obsidian
cat > ~/.config/obsidian/user-flags.conf <<'EOF'
--ozone-platform=wayland
--enable-wayland-ime
EOF
```

### 验证

```bash
pacman -Q obsidian electron43

hyprctl clients -j | jq -r '.[] | select(.class|test("obsidian";"i")) | "\(.class) xwayland=\(.xwayland)"'
```

- 预期 `xwayland=false`；若为 `true`，检查 flags 文件路径、是否完全退出后重启。
- 在笔记里打一段中文，看候选框是否跟着光标；看 2x 下字是否清晰。
- 如果候选框位置不对，在 `user-flags.conf` 追加一行再测：

```text
--wayland-text-input-version=3
```

Hyprland 0.57 支持 text-input-v3；更糟就删掉这行回退。

## 备选：官方 AppImage

只有试过上面的 Wayland flags 后仍有输入法/渲染问题才换：

- 只选 **Linux x86_64 AppImage**；不要 AArch64/ARM64、不要 deb、不要 Snap。
- `fuse2` 在 `extra` 里；不想装就加 `--appimage-extract-and-run`。
- 桌面项自己建，`Exec=` 加同样的两个参数。

```bash
sudo pacman -S fuse2
chmod +x Obsidian-*.AppImage
mkdir -p ~/Applications && mv Obsidian-*.AppImage ~/Applications/
```

```ini
Exec=/home/fghmnst/Applications/Obsidian-1.15.1.AppImage --ozone-platform=wayland --enable-wayland-ime %U
```

## 坑

- **不要同时装 pacman 版和 AppImage 版**：它们共用 `~/.config/obsidian`，版本容易混；二选一。
- **不要手动换 `electron43` 版本**；Arch 包按 43 打包。
- **不要动全局 Electron 配置**（如 `/etc/electron-flags.conf`），会影响所有 Electron 应用；用 Obsidian 自己的 `user-flags.conf`。
- Obsidian 1.12+ 有自更新 asar 的机制；界面版本和 `pacman -Q obsidian` 对不上时，先看 `~/.config/obsidian/` 下的 asar，别急着混装。
- 授权：个人使用免费，商业使用需购买；Arch 包标记为 `LicenseRef-Obsidian`，是专有软件。
- 卸载：`sudo pacman -Rns obsidian`（`-s` 会顺带清掉没人用的 `electron43`）。

## 包管理补充

- 对 `obsidian` 这个仓库包，`sudo pacman -S obsidian` 与 `paru -S obsidian` 没有实质区别；paru 最终也是调用 pacman。
- 少一层包装、输出干净，排查问题变量更少。详见 [更新策略与缓存](../包管理/更新策略与缓存.md)。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-17](../日志/2026-11-17.md)
- [QQ 与微信](QQ%20与微信.md)
- session：`ses_e17ffbcfaffe4V5KQ1A21hEpQ9`（2026-11-17 13:34–14:16）
