---
title: "最近又刷到 4 个黑科技 GitHub 项目，第 3 个重点看看。"
source: "逛逛GitHub"
category: "技术工程"
score: 72
published: "2026-10-24T11:14:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537991&idx=1&sn=69fafc227ed7436bf409e5cd3dd1a43d"
tags: ["ESP32", "iPhone Agent", "geo-sleuth"]
---

# 最近又刷到 4 个黑科技 GitHub 项目，第 3 个重点看看。

推荐四个GitHub项目，含用ESP32开发板驱动视觉大模型操作iPhone、照片定位Skill等。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537991&idx=1&sn=69fafc227ed7436bf409e5cd3dd1a43d)

## 内容

原创 逛逛 2026-10-24 11:14 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=24149a84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM2ibDBMdECU2wEyWOdB3Js7NCxl4cH0KicicTicqibjLcj0bcXsHsQ6NHVCuChlPeRZuXSFVr5OuJY8O1icp1kp9JOhlsnuRBc99uYeBcQicxQLtb8%2F0%3Fwx_fmt%3Djpeg)

**01

**用一块开发板，让 AI 帮你操作 iPhone****

ESP32 iPhone Agent 把视觉大模型接到了 iPhone 手机上。

给它一句任务，它会看着屏幕一步步点击、滑动。

比如让 AI 设置一个早上八点响、每周一和周二重复的闹钟。AI 会打开时钟，调整时间，选好重复日期，再保存。

操作过程中，它会不断重新观察画面，检查之前的动作有没有生效。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd8cbc7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0IxvmYUl1MLEATewibjKm035picqSsYGjpvic5CNLLwBK23Gyzib6l6zVqITk1SKZwicx9lEIUCKsHL0icE4WSBBnialWQibcgHFMDG8o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

中间负责连接模型和手机的，是一块 ESP32-S3 开发板。

开发板接收 iPhone 的屏幕镜像，把画面送回同一台手机上的 Agent App。

同时，它会被 iPhone 识别成 USB 鼠标和键盘，配合系统的辅助触控，把指令变成实际操作。

手机 App 则负责调用能看图的模型，安排步骤，并根据新画面决定接下来点哪里。

首次安装仍要用到一台装有 Xcode 的 Mac，给开发板刷固件，再把 App 构建安装到手机上。

开发板价格大概是 7 美元。

![An iPhone with a XIAO ESP32S3 plugged in, setting an alarm](https://wechat2rss.bestblogs.dev/img-proxy/?k=4fc6cdd3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1NLPVG3NEPvdzofBAw2nhKNibEZ7yp1L1pDGE6sNSIRtkiaFsMcFDtOoiaGXAS9SbdwGVY1gibsLagVWnnZnoE9Yfibfwg2DB4KSkE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537991&idx=1&sn=69fafc227ed7436bf409e5cd3dd1a43d)

装好后，先按 App 引导完成蓝牙配对，连接开发板热点并开启屏幕镜像。

然后打开辅助触控，填入模型地址和密钥，就可以输入任务开始执行。

```
开源地址：https://github.com/onehumanbeing/esp32-iphone-agent
```

**02

**从一张照片找到拍摄地点，还能拿出证据****

geo-sleuth 能根据照片里的线索寻找拍摄地点。

除了坐标，它还会给出拍摄朝向、误差范围和卫星证据图，让你看看这个结果是怎么找出来的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f18c241d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2UCsYzTiahUhZIOAhux1n7QL5w7ZC8n3ibc2tUs00WuYlLlGdkOiaTT4ZMMwckzouh0T7twVPd4YlxXx9RBoicbYRbz2S5FLicjVJA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

装好这个 Skill ，把照片交给 Agent 让它查找拍摄位置。

如果照片中有路牌店名或者地标，Agent 会从文字识别和图片搜索入手。

如果是风景照。

即使没有文字，这个 Skill 也会教 Agent 去看山脊轮廓、道路走向、桥梁结构和阴影。

通过这些线索去推断这是哪里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0515d75f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FM2ibDBMdECU0M9QibTibCbxeUAE6oOWMJTyonicWo8xIO47ZDyrfxIY8StTddTQ6Ncp5jJiaYztYlGdlLYibK8Picqqib8Ikoy5n6k9d3W0nFFWH7ibk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

```
开源地址：https://github.com/Oldcircle/geo-sleuth
```

**03

**防止你的 Claude 被封****

CCBaga 是一个开源的 Claude 本地身份管理和环境检查工具。

如果你想管理自己 Claude 身份就用这个。

它能管理 Claude Code 和 Claude Desktop 的本地状态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=457acb4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3jF1LBxMNYmYvV7QySomGdewcJc82mb3bZTFzjhQdgMn4jXrIuBb2Ltic9gag16QFFfZZsib9K4coeaHQAy5OaiaibtxYKnZykS4Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

主要帮你做这些事：

**① 保存和切换账号资料：把不同 Clade 账号在电脑上的登录资料分别收好，需要时再切换回来。**

**② 清理浏览器：清掉使用过程中积累的缓存，也可以按需重新整理浏览器里的资料。**

**③ 统一语言和时间设置：比如选择某个地区后，帮你调整相应的语言、时区等设置。**

**④ 检查有没有设置好：替你看看浏览器和网络显示的信息是否对得上，省去自己逐项检查的麻烦。**

**因为它能一键清理+指纹轮换+环境验证，很多人就用它当做 Claude 防封的神器了。**

```
开源地址：https://github.com/liseami/CCBaga
```

**04

**在 Mac 上运行 iOS 应用****

PlayCover 能在 Mac 上运行 iOS 应用和游戏，并支持鼠标、键盘和手柄。

它还可以把屏幕上的触控操作映射成按键，让手机应用有更适合电脑的操作方式。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9b2de8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU07ptMokTNribGNWYdiaFFA8ib4Z6AAbicKa8ekENonAibJNYe79uasK6An5u6axib35TJlxHDibrEO8r6UIOCGVG3gydJFeVyNCoMtM8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

比如一款兼容的动作手游，原本需要按住屏幕摇杆移动角色。

在 PlayCover 里，可以把移动绑定到 WASD，把技能按钮分配给其他按键，再用鼠标控制视角。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fb0998a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3V2Dz72gFEaFibecNnhjW5Y2CX6IsCib8C5ev1erVSlryJ7lBicY5jViap7ZVwibv1v5Ws8kG3tmo8e4PAStQ5ZgbsVtMXicxb75eib4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537991&idx=1&sn=69fafc227ed7436bf409e5cd3dd1a43d)

对想用大屏幕和键鼠玩手机游戏的人，这个功能很实用。

应用能否运行、操作是否正常，仍要看具体游戏和版本的兼容情况。

PlayCover 最初其实为了想在 Mac 上运行《原神》开发，后来才不断扩展的。

![Fancy logo](https://wechat2rss.bestblogs.dev/img-proxy/?k=d411ea31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2jIHfuYGOSKRCbafjhBuuKYVoQwtMVZBGgqRdTym5VCibX7pwOkkaEJcrlpL1a2YTib6Hv3oBK1iaTbiaS9OGAJBDeiaPiaswFzmuNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537991&idx=1&sn=69fafc227ed7436bf409e5cd3dd1a43d)

```
开源地址：https://github.com/PlayCover/PlayCover
```

05

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3b604739&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247537991%26idx%3D1%26sn%3D69fafc227ed7436bf409e5cd3dd1a43d)
