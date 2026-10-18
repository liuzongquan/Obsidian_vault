---
title: "DroidDeck：把 SteamOS 和 PC 游戏装进安卓"
source: "少数派"
category: "综合"
score: 70
published: "2026-10-18T13:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247636961&idx=1&sn=2804f8bb864cd4eadbb4cb03aa26c26d"
tags: ["DroidDeck", "SteamOS", "安卓模拟"]
---

# DroidDeck：把 SteamOS 和 PC 游戏装进安卓

开源项目DroidDeck在Android上搭建Linux环境运行Steam大屏模式与Proton转译Windows游戏。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247636961&idx=1&sn=2804f8bb864cd4eadbb4cb03aa26c26d)

## 内容

少数派 2026-10-18 13:00 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35ee8ed8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11msHmGbzic4ib6u1x4CF4ibceicOcbHjguX4IzOR4MSibIqIMAzDa4eBVQJmaMFczWYjvIdko3w3cX0Hyj3reueicAJ6ClnCOVZXJ3Qd0%2F0%3Fwx_fmt%3Djpeg)

@大大大K：最近在 Steam 里买了新游戏玩到上头，上班摸鱼、吃饭等上菜时都想随时随地搓两把。

虽然搭建一个串流很简单，但家里的电脑也不能 24 小时开机，我甚至为此萌生了买一个 Steam Deck 的念头——但就在这个时候，GitHub 推送给我一个开源项目 DroidDeck，它解了我的燃眉之急。

DroidDeck 的运行原理是在 Android 系统中搭建一套 Linux 环境，在这个环境中以大屏模式运行 Steam Linux 客户端，并激活专为 Steam Deck 准备的「Jupiter UI」界面。同时它也能够加载 Proton 转译环境运行 Windows 游戏。

从原理上可以看出，DroidDeck 所需要占用的空间应该不小，根据项目介绍，Linux 环境大概需要 3 GB，Steam 客户端和 Proton 环境所需空间 1.1 GB 左右，这些环境还需要解压安装。

经过实测，在安装了一个 1.5 GB 左右的游戏之后，整个 DroidDeck 所占用的存储空间已经来到了近 12 GB，赶得上一个「小而美」了。另外，因为涉及到图形计算相关的功能，DroidDeck 要求设备支持高通 Adreno 730 或更高规格 GPU 并且运行 Android 9 以上版本，也就是说最早支持到第一代骁龙 8，2021 年或者 2022 年初之后的旗舰、次旗舰设备基本上都能运行。

虽然原理听起来比较复杂，DroidDeck 的易用性还是非常出色的。初次打开 app 会引导你下载并配置好运行环境，然后去开发者选项中关闭子进程限制。点击运行后，DroidDeck 还需要一点时间安装 Steam 客户端和依赖，在屏幕中看到原汁原味的 Steam 大屏模式，你就能登录 Steam 了。期间我们完全不需要去调整各种参数，只需要闭眼点击下一步就可以。

进入 Steam 界面后，我们可以通过触摸进行各种操作，DroidDeck 也会叠加一层虚拟按键模拟 Steam Deck 的物理按键，操作手机返回键时则会触发 DroidDeck 的侧边栏。对小屏设备来说，这层虚拟按键反而会让触摸操作不太方便，我们可以点击左下角按钮隐藏。当然了，如果你有 Android 平板设备或者折叠屏手机，使用 DroidDeck 的体验会更棒。

🤖 平台：Android

📚 关键词：模拟器、Steam、PC、掌机

🔗 https://github.com/Droid-Deck/DroidDeck

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=84b06c0a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU4Mjg3MDAyMQ%3D%3D%26mid%3D2247636961%26idx%3D1%26sn%3D2804f8bb864cd4eadbb4cb03aa26c26d)
