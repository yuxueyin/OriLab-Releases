[简体中文](README.md) · [English](README.en.md)

![OriLab · 把橘子系统，改造成更顺手的样子。](images/cover.png)

# OriLab · OriginOS 个性化模块

**[下载 v1.0.3 正式版 APK · 9.36 MiB](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.3/OriLab-1.0.3-release.apk)**　[更新日志](CHANGELOG.md)　[宣传文案与原图](PROMO.md)　[反馈问题](https://github.com/yuxueyin/OriLab-Releases/issues)

把常用开关收进一块磁贴，把电池温度放在时间下面，让 2×1 磁贴整块填色、滑块遮罩贴合同心圆角，再让下一句歌词和动态进度条跟着你从锁屏走到原子岛。OriLab 是为 vivo OriginOS 设计的 LSPosed 模块，七个区域都可以按需设置。

| 想改哪里 | 可以这样用 |
| --- | --- |
| [控制中心](images/01-control-center.png) | 七合一与分页组合收纳开关，自由调整磁贴与媒体卡尺寸，支持 2×1 磁贴铺满、滑块白色进度遮罩内缩、磁贴圆角、多色渐变遮罩颜色、滑条百分比与页眉图片。 |
| [状态栏](images/02-status-bar.png) | 时间下方显示温度和功耗。通知排成两行，网速、Wi-Fi 与信号图标按习惯排序，也可单独隐藏。 |
| [通知中心](images/03-notifications.png) | 给玻璃大时钟配上照片、动图或视频，把所在城市、天气和温度写进标题，并同步媒体进度条样式。 |
| [锁屏](images/04-lock-screen.png) | 黑胶唱片、唱片封套、滑出碟片和水面播放器任选。时钟玻璃覆盖时间与日期，锁屏歌词支持多套预设、光晕封面取色与实时预览，搭配耳机电量、天气和闹钟小组件。 |
| 桌面 | 自定义桌面布局行列档位，长按拖动调整图标与文件夹大小；自定义最近任务卡片圆角、隐藏顶栏元素或清理按钮，支持长按卡片直达应用信息。 |
| [原子岛](images/05-atomic-island.png) | 胶囊双行歌词、网易云普通歌词升级逐字与逐行扫光进度；展开卡片顶部显示实时歌词与右上角同步音谱；内置 7 款动态取色媒体进度条样式；支持独立显示。 |
| 系统设置 | 支持更换「关于手机」顶部 OTA 卡片（视频、实况照片、图片、GIF）以及隐藏横竖屏切换时悬浮出现的旋转建议按钮。 |

## 安装与启用

面向 **vivo OriginOS 7**。最低安装要求为 Android 16（API 36），需要支持 **libxposed API 102** 的 LSPosed 环境。不同系统构建、机型及播放器版本会影响实际效果。

> **升级说明**　1.0.3 与 1.0.1 正式版使用同一发布签名，可直接覆盖升级并保留配置。若从早期不同签名测试版升级遇到签名冲突，请先记录配置再处理。

1. [下载正式版](https://github.com/yuxueyin/OriLab-Releases/releases/download/v1.0.3/OriLab-1.0.3-release.apk)，安装后进入 LSPosed 启用 OriLab。
2. 在作用域中选择需要生效的系统组件与播放器，返回 OriLab 首页可在「作用域」中检查状态。[查看播放器列表](CHANGELOG.md#players)
3. 在「功能」中按需开启项目，页面右上角支持按作用域细粒度重启（系统界面、系统界面与互联中心、系统桌面、系统设置或全部作用域）。
4. 使用锁屏歌词时，开启「锁屏音乐封面」和「锁屏歌词」后轻点大封面控制卡左上角即可切换。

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

包名 `com.orilab` · 版本 `1.0.3 (103)` · [仓库内 APK](OriLab-1.0.3-release.apk) · [发布记录](https://github.com/yuxueyin/OriLab-Releases/releases/tag/v1.0.3)

- APK SHA-256　`d9a88d5a559e00e4acd6af03d48121f1c1d8bd2168a3f5c630a6068086427715`
- 签名证书 SHA-256　`b00cdff0eede51147f5e9c136026896b7c291b10b4422abf56239d24a4824663`

## 联系与反馈

作者 **钰雪莹** · [GitHub](https://github.com/yuxueyin) · [酷安](https://www.coolapk.com/u/23341323) · QQ `1410484168`

反馈时请附上机型、系统版本、LSPosed 版本、受影响功能和复现步骤。歌词问题请注明播放器及其版本。公开截图前请遮住通知、账号等个人信息。

[开源致谢与第三方说明](CREDITS.md)
