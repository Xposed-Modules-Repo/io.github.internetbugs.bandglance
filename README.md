# BandGlance（手环速览）

解锁手机，下拉控制中心，在融合设备中心点开手环卡片，就能看到今天的步数、卡路里、活动时长、活动次数和昨晚的睡眠时长。点一下任意指标，即可打开小米运动健康的对应详情页。

<img src="https://raw.githubusercontent.com/InternetBugs/BandGlance/v0.3.1/docs/preview.png" width="300" alt="融合设备中心的手环卡片显示五项健康数据" />

## 使用条件

- 手机运行小米澎湃 OS（Android 14 或更高版本），融合设备中心已能显示手环卡片。
- LSPosed 框架支持 libxposed API 102。
- 已安装小米运动健康和系统自带的设备互联服务。

已在澎湃 OS 4.0.4.0（Android 17）、小米运动健康 3.62.0、设备互联 18.2.5.0 和小米手环 10 NFC 版（竖屏卡片）上验证。其他版本的界面和数据格式可能有差异。

## 安装与启用

1. [下载并安装 APK](https://github.com/Xposed-Modules-Repo/io.github.internetbugs.bandglance/releases/latest)。安装后，在 LSPosed 管理器的模块列表中找到 **BandGlance**。
2. 启用模块，勾选 **小米运动健康**（`com.mi.health`）和 **设备互联**（`com.milink.service`）两个作用域。
3. 重启这两个应用，打开一次小米运动健康，等待手环同步完成。
4. 回到融合设备中心，点开手环卡片。若某项显示 `—`，请先确认小米运动健康里已有对应的同步记录。

## 数据与隐私

模块只读访问小米运动健康已同步到手机的本地记录。锁屏时自动隐藏健康数据。睡眠按醒来日期统计，只显示至少 3 小时的主睡眠。

[项目源码](https://github.com/InternetBugs/BandGlance) · [反馈问题](https://github.com/InternetBugs/BandGlance/issues) · [MIT 许可证](https://github.com/InternetBugs/BandGlance/blob/v0.3.1/LICENSE)
