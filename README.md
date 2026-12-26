[简体中文](README.md) · [English](README.en.md)

![OriLab · 把橘子系统，改造成更顺手的样子。](images/cover.png)

# OriLab · OriginOS 个性化模块

**[下载 v1.0.1 正式版 APK · 8.83 MiB](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.1/OriLab-1.0.1-release.apk)**　[更新日志](CHANGELOG.md)　[宣传文案与原图](PROMO.md)　[反馈问题](https://github.com/yuxueyin/OriLab-Releases/issues)

把常用开关收进一块磁贴，把电池温度放在时间下面，再让下一句歌词跟着你从锁屏走到原子岛。OriLab 是为 vivo OriginOS 设计的 LSPosed 模块，五个区域都可以按需设置。

| 想改哪里 | 可以这样用 |
| --- | --- |
| [控制中心](images/01-control-center.png) | 七合一收纳开关，左右翻页切换组合。把媒体卡缩成 2×1 或拉成 4×1，在亮度和音量滑条里直接看百分比。 |
| [状态栏](images/02-status-bar.png) | 时间下方显示温度和功耗。通知排成两行，网速、Wi-Fi 与信号图标按习惯排序，也可单独隐藏。 |
| [通知中心](images/03-notifications.png) | 给玻璃大时钟配上照片、动图或视频，把所在城市、天气和温度写进标题。 |
| [锁屏](images/04-lock-screen.png) | 在黑胶唱片、唱片封套、滑出碟片和水面播放器之间挑一款。轻点切换滚动歌词，搭配耳机电量、天气和闹钟。 |
| [原子岛](images/05-atomic-island.png) | 两行同时显示当前歌词和下一句。开启独立显示后，进入多任务等隐藏状态栏的场景时，活动中的原子岛仍可显示。 |

## 安装与启用

面向 **vivo OriginOS 7**。最低安装要求为 Android 16（API 36），需要支持 **libxposed API 102** 的 LSPosed 环境。不同系统构建、机型及播放器版本会影响实际效果。

> **从测试版升级**　1.0.1 启用新的正式签名。如果系统提示签名冲突，请先保留原安装并记录配置。卸载会清除应用本地数据。

1. [下载正式版](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.1/OriLab-1.0.1-release.apk)，安装后进入 LSPosed，在「模块」中启用 OriLab。
2. 勾选 **系统界面**（`com.android.systemui`）和 **系统界面组件**（`com.vivo.systemuiplugin`）。返回 OriLab 首页，点「作用域」检查已选应用。
3. 需要歌词时，额外勾选「系统框架」和正在使用的音乐播放器。需要读取耳机信息时，勾选「互联中心」。[查看播放器列表](CHANGELOG.md#players)
4. 在「功能」中开启所需项目。按页面提示重启作用域。此操作需要 Root，状态栏和导航栏会短暂消失。涉及系统框架的变更请按 LSPosed 提示重启设备。
5. 打开音乐播放器重新播放。使用锁屏歌词时，先打开「锁屏音乐封面」和「锁屏歌词」，再点大封面控制卡左上角。

## 效果预览

点击图片查看原图。

<p align="center">
<a href="images/01-control-center.png"><img src="images/01-control-center.png" width="31%" alt="控制中心"></a>
<a href="images/02-status-bar.png"><img src="images/02-status-bar.png" width="31%" alt="状态栏"></a>
<a href="images/03-notifications.png"><img src="images/03-notifications.png" width="31%" alt="通知中心"></a>
<a href="images/04-lock-screen.png"><img src="images/04-lock-screen.png" width="31%" alt="锁屏"></a>
<a href="images/05-atomic-island.png"><img src="images/05-atomic-island.png" width="31%" alt="原子岛"></a>
</p>

## 文件校验

包名 `com.orilab` · 版本 `1.0.1 (101)` · [仓库内 APK](OriLab-1.0.1-release.apk) · [发布记录](https://github.com/yuxueyin/OriLab-Releases/releases/tag/v1.0.1)

- APK SHA-256　`2d9eb0a2965abe2d9cf5ce8d6a0d2281b5f285da2e47948cc24060ad9e568b9e`
- 签名证书 SHA-256　`b00cdff0eede51147f5e9c136026896b7c291b10b4422abf56239d24a4824663`

## 联系与反馈

作者 **钰雪莹** · [GitHub](https://github.com/yuxueyin) · [酷安](https://www.coolapk.com/u/23341323) · QQ `1410484168`

反馈时请附上机型、系统版本、LSPosed 版本、受影响功能和复现步骤。歌词问题请注明播放器及其版本。公开截图前请遮住通知、账号等个人信息。

[开源致谢与第三方说明](CREDITS.md)
