---
title: "Pinky：让 Agent 更安全地操控手机"
source: "少数派"
category: "综合"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247641027&idx=1&sn=1bed316f42e8298c08b9761e46070b06"
tags: ["Pinky", "移动端Agent", "人在回路"]
---

# Pinky：让 Agent 更安全地操控手机

DIYgod 开源移动端 Agent 工具 Pinky，把付款、删除、验证码等敏感操作硬编码进网关并在触发时要求人工批准。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247641027&idx=1&sn=1bed316f42e8298c08b9761e46070b06)

## 内容

少数派 2026-11-27 13:00 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9af5dd59&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11mvTSDEe4Ie8K3IYU8E04aRhTjw3SvJpodUYZicz6teM79MDhkJqKl23YC9ksrym79HzpPC6lKp5SCCjS2q5UKL8QHpLyGSnzjDI%2F0%3Fwx_fmt%3Djpeg)

@大大大K：从只能对话到可以操控设备，AI 的发展速度几乎一天一个样，各种 Agent 工具也早已层出不穷。不过在手机场景里，Agent 似乎还无法大展拳脚，一方面是由于手机厂商都有自己的蛋糕要分，另一方面也是因为手机中敏感信息较多，我们把手机的控制权交给 AI，难免会担心它会不会因为模型能力问题而直接替我们付款、误删了重要的聊天记录。而就在最近，RSSHub 的开发者 DIYgod 上线了一款名为 Pinky 的移动端 Agent，它能够在硬编码层面隔离掉高危操作，让掌控权回到用户手中。

Pinky 的核心定位是能操控手机的 Agent，不过 Pinky 有两种使用方式。第一种方式是在手机的 Pinky 客户端里填写模型 API 信息，然后在对话框发送指令即可让 AI 帮助你操作手机屏幕完成任务，这种方式更适合进行简单的任务；另一种则是跨端操作，也就是在桌面端安装 Pinky 客户端并连接好手机，之后通过 MCP 服务连接你的 DSH、Claude、Codex 等服务，让它们来操控你的手机。

比较有趣的是，使用第二种方式操控手机时，Pinky 可以创建一个虚拟的副屏用于执行你的任务，你在此时可以继续使用手机聊天、刷短视频，偶尔去电脑上看一下副屏情况就行，如果发现 AI 走了歪路，点一下投屏就能暂停任务，手动处理完成后也能交还给 AI 继续。

要说为什么 Pinky 更安全，是因为绝大部分手机端 Harness 还是采用了桌面那一套，也就是重点管控文件操作、网址访问等等，套用在手机上时，只能寄希望于系统提示词让 AI 自己找出可能需要人类确认的操作。一旦模型能力不足或上下文出现问题，就有可能执行错误。

而 Pinky 则在执行层面引入了「人在回路」机制，所有例如付款、删除、安装应用等敏感操作都硬编码进了操作网关中，触发判断条件后会请求批准，甚至对于银行客户端、密码管理器、短信验证码等更敏感的内容，网关能够把 AI 隔离在外面，所有的一切对 AI 都不可见。

Pinky 全平台覆盖，支持操作 Android 和 iOS 移动设备，桌面端则支持 Windows、macOS 和 Linux。连接方式包括 USB 有线连接和 Wi-Fi 无线连接。如果你也需要让 AI 在手机上替你完成任务，但对 AI 的可靠性还有疑虑，不妨试一下这个更安全的 Agent。你可以在 GitHub 免费下载 Pinky。

🤖 平台：Android / iOS / Windows / macOS / Linux

📚 关键词：AI、Agent

🔗 https://github.com/DIYgod/pinky

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=23eccd76&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU4Mjg3MDAyMQ%3D%3D%26mid%3D2247641027%26idx%3D1%26sn%3D1bed316f42e8298c08b9761e46070b06)
