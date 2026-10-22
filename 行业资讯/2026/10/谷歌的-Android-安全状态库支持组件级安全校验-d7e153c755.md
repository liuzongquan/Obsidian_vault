---
title: "谷歌的 Android 安全状态库支持组件级安全校验"
source: "InfoQ 中文"
category: "行业资讯"
score: 70
published: "2026-10-21T19:54:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295590&idx=4&sn=d0dabd6e8e7af88d554133d89edd88dd"
tags: ["AndroidX安全库", "组件级补丁", "安全校验"]
---

# 谷歌的 Android 安全状态库支持组件级安全校验

谷歌推出AndroidX Security State库，支持应用按系统、模块与内核组件校验安全补丁状态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295590&idx=4&sn=d0dabd6e8e7af88d554133d89edd88dd)

## 内容

InfoQ 2026-10-21 19:54 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd5bc461&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNiaeibsDVUEoEToffg669vyk63LXDpBDlerXOs1TzrIat8TczAjXuQibUTAX5yHVYC5nHP82ITVQ52OHT8wiaAI2IocpQ38ibKzFg2Y%2F0%3Fwx_fmt%3Djpeg)

AndroidX Security State 库支持应用按组件校验安全补丁，不再只依靠整机安全补丁日期。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Sergio De Simone

译者 | 明知山

谷歌的 AndroidX Security State 库 让应用程序能够在单个组件级别验证安全补丁状态，而不是依赖单一的、面向整个设备的安全补丁日期。

随着 AndroidX Security State 和 Security State Provider 库的推出，谷歌提供了一种评估 Android 设备安全性的集中化机制，支持更细粒度的校验，灵活性也更高。

> 无论你开发的是安全关键型、面向消费者的应用（如银行、金融科技或医疗保健），还是移动设备管理（MDM）解决方案，这些库都能让你以编程方式按组件验证设备的安全状态。

安全补丁级别（SPL）是一个整体性补丁编号，涵盖 Android 设备上运行的整套系统软件栈。新机制支持组件级安全校验，可以更精准地查看可用修复项。

Security State 库定义了三种不同的补丁级别：设备 SPL、已发布 SPL 和可用 SPL。设备 SPL 直接从运行中的系统查询，无需网络访问，表示当前已安装的安全补丁级别。已发布 SPL 表示谷歌针对给定组件官方发布的最新补丁级别。可用 SPL 表示可在特定设备上下载和安装的补丁级别。

在组件层面，Security State 库可区分核心 Android 操作系统（系统）、通过谷歌 Play 更新的操作系统子系统（系统模块）以及内核。

> 通过在组件层面展示这三种不同补丁级别，开发者和企业现在可以准确掌握设备的安全状况，识别缺失补丁，并主动采取修复措施。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2454b954&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgI4f4Qgv4jAClFcK2TCmjAxnuFYNWzWJianpeOtJq2fBCr46kicm9gth484YrWJNWSP8Te06skaAYbYoRNEkBAclVvNS21TElwk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

例如，银行和企业应用可以使用设备 SPL 和可用 SPL，在允许执行敏感操作前确认设备安全。应用不再只是简单拒绝请求，而是可以要求用户先安装特定操作系统组件更新。开发者还可以在执行安全敏感操作前 检查特定 CVE 的补丁状态（使用某些硬件或软件组件，例如 NFC 或蓝牙）。

该库提供了 和 函数，聚合从当前设备获取的数据，发现各系统组件待处理的安全更新。

函数用于检查设备上特定 CVE 是否已打补丁，而 用于判断设备是否已安装所有可用安全补丁。

最后， 可生成安全公告与 CVE 详情的标准链接。

Security State Provider 库是一个专为 OEM 设计的配套库，它标准化了更新客户端向 Android 应用通知更新可用的方式。这意味着应用无需知道更新是来自谷歌 Play、谷歌的 OTA 客户端还是 OEM 的专有 OEM 客户端。

了解设备安全状态 文档为开发者提供全部所需信息，可基于实时、组件级补丁信息更好地保护用户。

查看英文原文：

<https://www.infoq.com/news/2026/10/android-security-state-libs/>

今日好文推荐

[PostgreSQL 19 发不出来？AI“找茬”太快，人类修Bug的速度跟不上了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295578&idx=1&sn=b05f2a7c8a544e9293c746d9c3788e89&scene=21#wechat_redirect)

[PingCAP 遭大规模数据泄露！黑客声称窃取 10.6TB 数据，涉及 18 万条组织记录](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295551&idx=1&sn=64b4e33bd21b374f8a213b5e11cdad6e&scene=21#wechat_redirect)

[代码迁移准确率从 5.4% 飙至 97.9%！OpenAI 挑战 COBOL，几十年的老系统真能交给 AI 了？](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295538&idx=1&sn=7ce55394b23b1500735fb3f5934812e7&scene=21#wechat_redirect)

[刚刚，DeepSeek开源最新推理框架：单集群日吞吐155万亿Token，KVCache可保存7天](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651295475&idx=1&sn=1c32017994ba12f1e340cabbe3cf1933&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=066840d3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651295590%26idx%3D4%26sn%3Dd0dabd6e8e7af88d554133d89edd88dd)
