# 在《缺氧》里播放 Bad Apple!!

**48×36 单像素无缝屏 · 432 块像素屏 · 5 颗星球 · 600 帧**

[存档分享页与版本记录](https://github.com/ChenHH1232/bad-apple/releases/tag/rom48-v1.0) · [**下载 BadApple-ROM48-48x36.sav（8.24 MB）**](https://github.com/ChenHH1232/bad-apple/releases/download/rom48-v1.0/BadApple-ROM48-48x36.sav)

这台播放器已经写好前 60 秒的画面数据。载入存档、拨动开关就能播放，不用编译 Java，也不用连接 AI。视频中的音乐是后期添加的，存档只播放画面。

[电路原理与播放排查](ROM48.md) · [存档 SHA-256](SHA256SUMS.txt) · [另一个实机作品 · 缺氧 6502](https://github.com/ChenHH1232/ONI-6502)

### 怎么打开

1. 用 Windows 版《缺氧》，启用「眼冒金星！」DLC。只需下载上面的 **.sav** 文件，保留文件后缀。
2. 在系统的「文档」中打开 \`Klei\OxygenNotIncluded\save_files\`，新建一个 \`ROM48\` 文件夹。若已有同名文件夹，可以另取新名，避免覆盖旧档。
3. 把下载的文件放进新文件夹，然后在游戏的「载入游戏」里找 \`BadApple-ROM48-48x36\`。游戏里显示的殖民地名称可能是 \`formal video display in oni\`。
4. 这个沙盒存档没有复制人。如果弹出「失去殖民地」，关闭提示，回到主星。

### 怎么播放

- 在大屏幕右下方找到两盏指示灯，**播放开关就在灯的右边**。保持游戏一倍速运行，等两盏灯都熄灭，把开关从关拨到开。
- 播放中让电路自行走完。画面回黑、两盏灯都灭了以后，把开关关掉再打开，就可以重播。
- 我录制时用了 [AutomationSpeedControl](https://steamcommunity.com/sharedfiles/filedetails/?id=3822877821)，设置为独立调速 **4×**，开启增量模式。要只跑电路，可以在开播后勾选「暂停世界模拟，保留自动化逻辑运算」。如果电脑负载太高，先调低倍率试试。
- 600 帧按每秒 10 帧算是 60 秒内容。实际播放速度和电脑负载、调速设置有关。

### 设计和鸣谢

把原版像素屏组合起来，突破旧版单像素无缝屏的尺寸限制，拼成这块 **48×36** 的屏幕，是我自己的设计思路。屏幕、存储器和播放电路都用原版建筑搭成。

- **线组原理**参考了 [ashaka9 的《【缺氧】信号线组原理详解》](https://www.bilibili.com/video/BV14FGy6NEej/)。
- **部分静态存储与解码结构**受冥宇一直在的思路启发。
- [LIghtJUNction](https://github.com/LIghtJUNction/ONIMods) 的 [JLib](https://steamcommunity.com/sharedfiles/filedetails/?id=3835083839) 和 [OniMCP](https://steamcommunity.com/sharedfiles/filedetails/?id=3807166922) 用于自动建造和写入数据。
- 感谢 [今天真是元气满满喵](https://space.bilibili.com/235678040)（创意工坊名「喵呜」）制作自动化独立调速 Mod。

## 旧版项目

2024 年做的 16×12 版还在这里。旧版按像素记录黑白持续时间，再手动把数据填进游戏里的计时门。新版把视频数据写入存储阵列，由游戏内的电路读取、解码和显示。

| 文件 | 用途 |
| --- | --- |
| [Read.java](src/java/main/Read.java) | 读取图片序列，分析像素变化与持续时间 |
| [PixelImagePlayer.java](src/java/main/PixelImagePlayer.java) | 旧版播放实验，使用 VLCJ |

旧代码保留当时的开发环境配置和路径。新版发布的是可直接载入的游戏存档，旧 Java 程序不能直接生成这个存档。

[查看旧版视频](https://www.bilibili.com/video/BV13m6WY8EP2/) · [更新记录](CHANGELOG.md)
