---
date: 2026-11-23
updated: 2026-11-23 21:24
tags: [cachyos, 软件, Firefox, Bilibili]
status: 已解决
session: ses_df781e321ffefcIPaZuTMUTYt3
---

# Firefox 打开 B 站视频默认静音

> [!success] 结论
> Firefox 默认只阻止“带声音的自动播放”，但允许静音自动播放；B 站播放器为了自动开播会以静音方式播放。关闭 B 站的“自动开播”后，视频停在暂停状态，手动点播放属于用户手势，声音正常。2026-11-23 实测已解决。

## 现象

- Firefox 打开 B 站任意视频，播放器显示“已静音开播”，每次都要手动点音量图标取消静音。
- 手动取消后当前视频有声；新开一个视频又回到静音。
- 同一台机器上 PipeWire/系统音量正常，其他网站不一定复现。

## 根因与证据

- Firefox 的自动播放默认值是“阻止音频”（`media.autoplay.default=1`，本机未改）：带声音的 `play()` 会被拒绝，但静音自动播放仍然允许（Mozilla 的 autoplay 策略）。
- B 站播放器默认开启“自动开播”；自动播放被拒后，它退化成 `muted=true` 再播放，于是表现为“已静音开播”。
- B 站没有把 muted 持久化到播放器 profile；每次新视频页都是新文档，所以每次都会重新被压成静音。

取证（2026-11-23，均为只读）：

```bash
# 1) Firefox 没有改过 autoplay 默认值 → 走默认“阻止音频”
grep -nE 'media\.autoplay' ~/.config/mozilla/firefox/*/prefs.js
# 无输出

# 2) permissions.sqlite 里没有 bilibili 的 autoplay 例外
cp ~/.config/mozilla/firefox/*/permissions.sqlite /tmp/opencode/perms.sqlite
sqlite3 /tmp/opencode/perms.sqlite \
  "select type,origin,permission from moz_perms where type like '%autoplay%';"
# 无输出

# 3) 系统层没有静音 Firefox 的音频流
wpctl status | grep -A2 Firefox
wpctl get-volume 96   # 96 是本次的流 ID；实际以 wpctl status 为准
# Volume: 1.00（未静音）；WirePlumber 也没有保存 Firefox 的 mute
```

- B 站 localStorage（`storage/default/https+++www.bilibili.com/ls/data.sqlite` 的 `bpx_player_profile`，Snappy 压缩）：
  - 修复前：`"autoplay":true`、`"volume":0.58`，没有持久化的 muted。
  - 修复后：`"autoplay":false`、`"volume":0.58`。
- 本机 Firefox 160.0.1，profile 在 `~/.config/mozilla/firefox/5a3k7odj.default-release/`（XDG 布局，不是 `~/.mozilla`）；没有装 B 站增强类扩展。

## 操作

> 由用户在 B 站网页内执行，界面操作，无 sudo。

1. 打开 B 站任意视频页。
2. 在播放器右下角齿轮菜单里关闭“自动开播”（部分界面版本叫“自动播放”）。
3. 刷新页面或新开一个视频。

效果：视频不再自动播放，停在暂停状态；点击播放按钮时是用户手势，Firefox 不再把声音压掉。

可选方案（未实测）：如果希望“打开就带声自动播放”，可在 Firefox 里只给 `https://www.bilibili.com` 放行自动播放：
`Ctrl+I` → 权限 → 自动播放 → 取消“使用默认设置” → 允许音频和视频。
本机没有采用这条路线；本次实际采用的是关闭 B 站自动开播。

## 验证

- 打开一个新的 B 站视频：
  - 预期：不再显示“已静音开播”，视频处于暂停状态；点击播放后有声音。
  - 最近实测（2026-11-23 21:19）：用户确认关闭 B 站自动播放后问题消失；`bpx_player_profile` 中 `"autoplay":false`。
- 系统层复核：

```bash
wpctl status | grep -A2 Firefox
wpctl get-volume 96   # 换成实际流 ID
```

  - 预期：`Volume: 1.00`，无 mute。

## 风险与坑

- 关闭自动开播后，每个视频要多点一次播放；好处是不会突然外放。
- 该设置存在 B 站站点数据（localStorage）里，按 Firefox profile 保存；清理站点数据、换 profile、隐私窗口会重置，问题可能回来，重新关一次即可。
- 不要用“调高系统音量/改 PipeWire”来修：本机 Firefox 流一直是 1.00、未静音，方向不对。
- 如果以后重新打开 B 站自动开播，Firefox 默认策略会再次让它静音开播；要么保持自动开播关闭，要么在 Firefox 里给 B 站加 autoplay 例外。
- 只影响 `www.bilibili.com` 桌面页；`m.bilibili.com` 或站外嵌入播放器（`player.bilibili.com`）需单独处理。
- Firefox 的 profile 路径在本机是 `~/.config/mozilla/firefox/...`，排查时不要去 `~/.mozilla` 找。

## 相关

- [00 索引](../00%20索引.md)
- [2026-11-23](../日志/2026-11-23.md)
- session: `ses_df781e321ffefcIPaZuTMUTYt3`
