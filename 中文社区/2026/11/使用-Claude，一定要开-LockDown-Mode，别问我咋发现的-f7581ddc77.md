---
title: "使用 Claude，一定要开 LockDown Mode，别问我咋发现的"
source: "V2EX · Claude"
category: "中文社区"
score: 60
published: "2026-11-17T11:39:15+08:00"
link: "https://www.v2ex.com/t/1257646#reply18"
tags: ["Claude", "WebRTC泄漏", "LockDown Mode"]
---

# 使用 Claude，一定要开 LockDown Mode，别问我咋发现的

用户称 Claude iOS 客户端会探测 WebRTC，建议开启锁定模式以防真实位置泄漏。

[阅读原文](https://www.v2ex.com/t/1257646#reply18)

## 内容

大家一定要注意，如果在 iOS 上使用 Claude，一定要开 LockDown Mode，否则会泄漏 WebRTC，我们刚刚冒着牺牲一个号的风险，验证实锤 Claude 一定会探测 WebRTC，如果 WebRTC 有泄漏，基本上就可以定位实际位置，怎么防护都没用。

macOS 下面，如果用他们的客户端或者 CLI，目前唯一安全的方法，就是全程开 TUN（Surge 叫 Enhanced Mode），如果用网页访问的方式，用我们的橡果浏览器，默认已经帮用户做了这一层防护。

用之前，一定要检测一下有没有 WebRTC 泄漏。没想到他们真搞 WebRTC 探测。
