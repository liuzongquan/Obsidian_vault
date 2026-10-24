---
title: "Kimi K3.1 Pro 发布，多项跑分直追顶级闭源模型"
source: "AINLP"
category: "人工智能"
score: 86
published: "2026-10-24T09:04:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455673&idx=1&sn=7131d82982a14342e102368e9b5409b1"
tags: ["K3.1 Pro", "Terminal-Bench", "100万上下文"]
---

# Kimi K3.1 Pro 发布，多项跑分直追顶级闭源模型

月之暗面发布Kimi K3.1 Pro，3万亿参数、100万上下文，编程与Agent跑分接近Opus 5.5。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455673&idx=1&sn=7131d82982a14342e102368e9b5409b1)

## 内容

原创 NLPer 2026-10-24 09:04 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ff6af99&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvmE7tj8sXs3pAEibbYV7sceP4Iw4XMK9fXo1DO0QQypg3ic2LHaAeibhubBzN9bY3uGJEAxXjEFa4Wn3rQ9glw8VPHziauicPJGQWdU%2F0%3Fwx_fmt%3Djpeg)

1024 程序员节，Kimi 送来了一次挺有分量的更新。

月之暗面今天凌晨发布 **Kimi K3.1 Pro**，这是 K3.1 系列的第一个模型，也是 Kimi 目前最强的 3 万亿级参数模型，支持 100 万 token 上下文。

这次提升集中在编程、长程 Agent、3D 创作和金融研究。公开成绩里，编程已经紧贴 Claude Opus 5.5，多项任务超过了表中的 GPT-6 Astra。标准版 API 的输入、输出单价，还比上一代 K3 降了三分之一。

![Kimi K3.1 Pro](https://wechat2rss.bestblogs.dev/img-proxy/?k=02a2ccbe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvlNMVHuqevYP6uEklJ8xLPtEJOflDKzCdcU7OqMsXwuS8DvudFkmLo3kFHZm9AtazI3K9Gpia4olmiak03NR10T6HS0jWuib33JGg%2F640%3Ffrom%3Dappmsg)

Kimi K3.1 Pro

模型今天就能用，Kimi 网页、App、Kimi Work、Kimi Code 和 API 已经上线。**完整权重计划在 11 月 4 日前公开**。

## 先看公开成绩

Kimi 在技术博客里放出了完整跑分表。下面这张是其中 14 项成绩的总览，涵盖编程、Agent、金融、文档和视觉任务。

![Kimi 发布的 14 项成绩总览 可点开放大](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c42f5ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmKT888mPicO9KYtfJ8b4kg0Dggib6owpN8e7rTYuOHcqJEN23BMm55A3T3hhq1ZEH1NHqap3FricmFrmiavSm1wuNUNh1JUTY2kdI%2F640%3Ffrom%3Dappmsg)

Kimi 发布的 14 项成绩总览 可点开放大

几项成绩很醒目：

* **Terminal-Bench 4.0：65.7**

  这项测试让 Agent 在真实终端里完成编程任务。Opus 5.5 为 66.4，GPT-6 Astra 为 58.2，K3.1 Pro 距离前者只差 0.7 分。
* **SWE Marathon v1.1：51.7**

  长程软件工程任务里，K3.1 Pro 高于表中的 Opus 5.5（46.3）和 GPT-6 Astra（42.5）。
* **Agents’ Last Exam：43.2**

  这组综合 Agent 任务中，Opus 5.5 为 42.6，GPT-6 Astra 为 32.8。
* **OfficeQA Pro v2：64.4**

  从真实财务文档中检索、跨文档核对并做多步计算，K3.1 Pro 高于 Opus 5.5 的 62.2 和 GPT-6 Astra 的 54.4。

当然，差距也还在。科学计算类的 **Terminal-Bench Science 0.1**，K3.1 Pro 是 38.1，GPT-6 Astra 和 Opus 5.5 分别是 68.1、63.3。

Kimi 自家的长程编码测试也有提升：Kimi Code Bench 3.0 Long-horizon 从 K3 的 55.95 升到 61.2。

## 从写代码到做出东西

K3.1 Pro 基于 K3 继续做后训练。Kimi 增加了后训练算力，在数百个下游领域开展联合强化学习，同时调整了 RL 框架、长上下文推理、沙箱和调度系统。

发布材料里的作品，比单看分数更直观。

比如，它用 Godot 搭了一款 3D 动作冒险游戏，有五个可探索区域、第三人称战斗、两阶段 Boss 战、昼夜循环和篝火快速传送。另一个浏览器里的机械臂展示页，可以看分解视图、透明外壳和剖面，2317 个零件与 268 条动态走线由代码生成。

3D 建模也不只停在网页效果上。K3.1 Pro 可以直接编写、运行 Blender 和 CAD 脚本，调整部件、几何形状、材质和场景，无需先接一个 MCP 连接器。

**3D Make** 也已上线 Kimi 网页和 App：可以在线预览、编辑模型，下载用于 3D 打印，或者导出视频和实况照片。

![3D Make 入口](https://wechat2rss.bestblogs.dev/img-proxy/?k=b48ac122&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlAiaHuIz7n76A2zYFU5h1IvF8gYtbPNHqx1RAVO6e5gZcxK8ibpJcAyEuEvoklMCwsBZsGNmpPk5kKOxbWw0ib64CVxjpekOKKbo%2F640%3Ffrom%3Dappmsg)

3D Make 入口

还有一个颇有意思的内部测试：Kimi 让它围绕开源人体解剖模型搭建行走仿真器。虚拟人体一开始走几步就倒，模型持续分析结果、修改控制器，最终做到连续行走 11.2 秒。

中间手臂运动一直不对，改奖励也没解决。它转头检查仿真器的动力学，修正了肩部肌肉力臂计算中的 36 处错误，再重新训练控制器。

金融方向则给出了另一类交付物：英伟达财务模型、宁德时代投委会报告、量子计算行业研究。财务模型里，公式、假设和敏感性分析需要连到估值，不能只交一段看起来像分析的文字。

## 价格还降了

按 Kimi API 国际平台的美元标价，标准版每百万 token 的输入价为 **2 美元**、输出价为 **10 美元**；K3 对应为 3 美元和 15 美元，两项都降了约 33%。缓存命中输入为每百万 token 0.20 美元。

同时上线的 **K3.1 Pro Highspeed**，按 Kimi 的说明保持同等智能，输出速度约为标准版的 2—3 倍。它的输入、输出单价分别为每百万 token 4 美元、20 美元，适合更在意响应速度的场景。

想直接上手，去 Kimi 网页或更新 App 即可。Kimi Work 需要升级到 3.1.0 或之后版本，Kimi Code 里用 `/model` 选择新模型；API 模型名是 `kimi-k3.1-pro` 和 `kimi-k3.1-pro-highspeed`。

## 参考链接

* Kimi K3.1 Pro 技术博客与完整成绩表：<https://www.kimi.com/en/blog/kimi-k3-1-pro>
* Kimi API 模型与价格：<https://platform.kimi.ai/>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=37e70bc6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650455673%26idx%3D1%26sn%3D7131d82982a14342e102368e9b5409b1)
