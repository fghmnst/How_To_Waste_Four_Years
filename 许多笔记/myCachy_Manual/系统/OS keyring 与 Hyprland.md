---
date: 2026-11-19
updated: 2026-11-19 01:13
tags: [cachyos, 系统]
status: 已安装待验证
session: ses_e1063bad7ffe0h4J2gHxmqPVmV
---

# OS keyring 与 Hyprland

> [!success] 结论
> VS Code 的「无法识别用于存储加密相关数据的 OS keyring」弹窗不是缺组件，而是 Chromium/Electron 的 `--password-store=detect` 不认 `XDG_CURRENT_DESKTOP=Hyprland`，退回弱加密后端。给 `~/.config/code-flags.conf` 加一行 `--password-store=gnome-libsecret` 后已解决（2026-11-19 01:12 密钥环出现 VS Code 的 key）。待观察：重启后密钥环是否解锁、弹窗是否复发。

## 现象

- VS Code 启动时弹窗：
  - 标题：Visual Studio Code
  - 正文：“无法识别用于在当前桌面环境中存储加密相关数据的 OS keyring。”
  - 按钮：“打开疑难解答指南” / “使用较弱的加密”
- 本机 `gnome-keyring`、`libsecret` 都在，`org.freedesktop.secrets` 有持有者，说明不是服务没起。

## 根因与证据

1. **桌面探测失败**：Chromium/Electron 在 `--password-store=detect` 下只识别 GNOME、KDE 等桌面；`XDG_CURRENT_DESKTOP=Hyprland` 落到“其它”，直接退回 `basic_text`，于是弹窗提示可以用“较弱加密”。
2. **服务本身正常**：`org.freedesktop.secrets` 由 `gnome-keyring-daemon` 持有，默认密钥环 `Locked=false`，且已有条目（Noctalia、Chrome）。
3. **Chrome 的旁证**：`~/.config/google-chrome/Local State` 里 `os_crypt = {'portal': {'prev_desktop': 'Hyprland', 'prev_init_success': False}}`，portal 的 Secret 后端在 Hyprland 下也没初始化成功；但密钥环里已有 Chrome 条目，证明 libsecret 链路可用。
4. **噪音**：同时有两个 `gnome-keyring-daemon`（PID 1124 由 D-Bus 激活、1127 由 systemd user unit 启动，都在 23:43:05 起，抢 `org.freedesktop.secrets`）。当前不影响使用，先不动。

证据命令：

```bash
pacman -Q gnome-keyring libsecret
echo "$XDG_CURRENT_DESKTOP"
pgrep -a gnome-keyring
busctl --user list | grep org.freedesktop.secrets

# 取默认密钥环的对象路径（不要手抄路径，label 决定路径）
busctl --user call org.freedesktop.secrets /org/freedesktop/secrets \
  org.freedesktop.Secret.Service ReadAlias s default
# 再查 Locked（把 <path> 换成上一步的返回值）
busctl --user get-property org.freedesktop.secrets <path> \
  org.freedesktop.Secret.Collection Locked
```

关键输出（2026-11-19 01:00 左右）：

```text
gnome-keyring 1:51.1-1.1
libsecret 0.21.8.2-1.1
XDG_CURRENT_DESKTOP=Hyprland
Locked: b false
Items: ao 4 …（Noctalia ×1、Chrome ×2、VS Code ×1）
```

## 操作

> 无需 sudo，只建一个用户级 flags 文件。

```bash
printf '%s\n' '--password-store=gnome-libsecret' > ~/.config/code-flags.conf
```

- `/usr/bin/code`（AUR 包装脚本）会读取 `$XDG_CONFIG_HOME/code-flags.conf`，把内容追加给 Electron；已用 `head -40 /usr/bin/code` 确认。
- 改完必须**完全退出** VS Code 再启动，托盘/窗口关掉不算。
- 只在 Hyprland 需要这一步；换成 GNOME/KDE 后这行也无害。

## 验证

```bash
# 1) 启动参数里能看到 flag
pgrep -a -f '/usr/share/code/code' | head -1

# 2) 密钥环里应有 VS Code 的条目
C=$(busctl --user call org.freedesktop.secrets /org/freedesktop/secrets \
      org.freedesktop.Secret.Service ReadAlias s default | awk -F'"' '{print $2}')
busctl --user get-property org.freedesktop.secrets "$C" \
  org.freedesktop.Secret.Collection Items
# 再逐个看 Label/Attributes，找 "Chromium Safe Storage" + application=Code
```

- 预期：弹窗消失；进程命令行带 `--password-store=gnome-libsecret`；密钥环多一条 `Chromium Safe Storage`，属性 `application=Code`、`xdg:schema=chrome_libsecret_os_crypt_password_v2`。
- 最近实测（2026-11-19 01:13）：进程参数正确；条目从 2 条变 4 条（新增 `Chrome Safe Storage Control` dummy 与 `Chromium Safe Storage`/`application=Code`）；密钥环文件从 1034 字节变 1804 字节；弹窗未再出现。

## 风险与坑

- **不要点“使用较弱的加密”**：`basic_text` 后端等同于把密钥以近乎明文的形式落盘，比空密码密钥环更差；已经避开，不必清理残留。
- **别用 `XDG_CURRENT_DESKTOP=gnome` 之类的全局 hack**：会影响所有应用和后续排错。
- **`~/.config/Code/Local State` 的 `os_crypt` 可能在运行期间仍是 `None`**：Chromium 在退出/保存 prefs 时才落盘，当场查它会误判失败；以密钥环条目为准。
- **重启后可能弹 gcr 解锁框**：本机没有 PAM 自动解锁，密钥环若带密码，登录后第一次用会弹框（`gcr-prompter` 工作正常，2026-11-18 23:43 的 journal 有成功解锁记录）。输一次即可；想免输再评估 PAM 或空密码密钥环，两者都有安全代价，未做。
- **Chrome 同理**：需要 Chrome 存密码时，在 `~/.config/chrome-flags.conf` 加同一行（当前文件为空，未实施）。Chrome 的 portal 后端在 Hyprland 下已确认失败。
- **双 daemon 是已知噪音**：出现“密钥环时锁时开/条目看不到”再清理成一个，目前不改。
- 回滚：删掉 `~/.config/code-flags.conf`，VS Code 恢复自动探测（会继续弹窗）。

## 相关

- [VS Code 与 LazyVim](../软件/VS%20Code%20与%20LazyVim.md)
- [Chrome 与 Wayland](../软件/Chrome%20与%20Wayland.md)
- [安全与账户](安全与账户.md)
- session：`ses_e1063bad7ffe0h4J2gHxmqPVmV`
