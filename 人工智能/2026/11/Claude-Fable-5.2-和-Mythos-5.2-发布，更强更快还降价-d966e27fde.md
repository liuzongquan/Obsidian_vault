---
title: "Claude Fable 5.2 和 Mythos 5.2 发布，更强更快还降价"
source: "AINLP"
category: "人工智能"
score: 86
published: "2026-11-10T11:24:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456708&idx=1&sn=a839835b9fbf7c3b9f8a3b008e2b3de2"
tags: ["Claude Fable 5.2", "Mythos 5.2", "降价20%"]
---

# Claude Fable 5.2 和 Mythos 5.2 发布，更强更快还降价

Anthropic发布Claude Fable 5.2与Mythos 5.2，API降价20%、出词速度最高提升30%，AA评测65分居榜首。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456708&idx=1&sn=a839835b9fbf7c3b9f8a3b008e2b3de2)

## 内容

原创 NLPer 2026-11-10 11:24 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ebeb625&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvkx1MFich8GQxiae50Jw5efO2JAhcRCgfhibziazQiceB5lMJlwUk7DulSMd9IsK2AicgDpSDzGMusSd7xVGibD6nwkR3wEIobeJM7qsc%2F0%3Fwx_fmt%3Djpeg)

用得上才行

Anthropic 正式发布 Claude Fable 5.2 和 Claude Mythos 5.2。

 

**标准 API 单价降了 20%，出词速度最高提升 30%。** 编程、推理、视觉都有进步，已经有人拿它做游戏、拍 3D 短片，官方则让它连续八天写出了一个原型操作系统。

两个名字共用同一个底层模型。Fable 面向常规用户，保留网络安全和生物领域的防误用保护；Mythos 则通过审核项目，向开展相关研究的机构开放。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=646f4199&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkhV71zK9fgrWZWHnyYKoUrib3KLG6EwHX0HV6iawYptT2Q1AHwHJ8q0coibl9HXDC2w8XN4Qzp6hBd3Z70x4JrlR4EJPOibf3iaIicE%2F640%3Ffrom%3Dappmsg)

## 性能又往上走了一档

独立评测机构 Artificial Analysis 给 Fable 5.2 max 打出了 **65 分，排在其 Intelligence Index 榜首**。

![Artificial Analysis 的 Fable 5.2 max 档分享图](https://wechat2rss.bestblogs.dev/img-proxy/?k=8309988b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlxUD9WvDoev3uSavk4UDVwETke4ib7Gfbfm4eldtjKC2RPwsEFEytsDq8QwxRdzjZ7Ps5oj6XoJKDpqgQdddQ8QoKBVStibnzc0%2F640%3Ffrom%3Dappmsg)

Artificial Analysis 的 Fable 5.2 max 档分享图

编码测试 FrontierCode 2.0 上，Fable 5.2 在 xhigh 档达到 49.1%，上一代为 32.4%；Opus 5.5 和 GPT-6 Astra 的最好成绩分别是 45.5% 和 42.8%。这项测试直接交给 Agent 真实仓库和 issue，检查交出的修改能否达到合并要求。

还有一组挺适合准备换模型的人看：Fable 5.2 high 得分 45.3%，每题平均花 6.72 美元；Opus 5.5 max 得分 45.5%，每题 12.82 美元。**接近的成绩，任务成本约一半。**

![系统卡图8.4.A 不同推理档位的成绩与任务成本](https://wechat2rss.bestblogs.dev/img-proxy/?k=4bf5d662&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvn3vqtAkXVoK5UnAQiaxrvTEj5ET4VJ6pePvicVY5Vl5EUKicrx37IQ6RvhHbrZhH3YpiaU1Mjes12mtvj3HpV6qwh612HOYiaZeTSo%2F640%3Ffrom%3Dappmsg)

系统卡图8.4.A 不同推理档位的成绩与任务成本

这组测试由 Cognition 运行，Claude、GPT 和 Gemini 分别使用 Claude Code、Codex CLI 和 Antigravity CLI。Fable 5.2 的最好成绩出现在 xhigh，继续升到 max，花费更高，得分反而回落。

## 游戏和3D先热闹起来了

Anthropic 工程师 Felix Rieseberg 在 X 上分享了几款游戏，特意留下了模型交出的第一稿。他最喜欢的是下面这个第一人称射击示例。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1bb9808c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmUia9gaSCQbGyYqm0uE7icfYblHmsFdeOSoCufOEEbAqwvWEdcSuicY7ic6Y5LUXs8w4seGA4Hq9CaiarOZWFmsddoEwjZdg3dTGbI%2F640%3Ffrom%3Dappmsg)

码头、集装箱、雨中的路面反光，还有左上角的任务目标，已经很有游戏关卡的样子。他也公开了可试玩版本。

网友 Kevin Ngo 则做了一段可以在浏览器里玩的梦境船旅。小船穿过八个不同世界，他发布的演示里能看到樱花水面，也有落雨时泛着光的水纹。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d60fb905&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnvibsGjBRMWDqFvePPDnohicnfciaSGEyhkj4jp9t4WoLIwhqiaxAm8DhcCh17Z47ft4nkzFunOfZJ6mIGJyThMXdUZ0ibq8kEgjnE%2F640%3Ffrom%3Dappmsg)

Riley Brown 把任务交给了 Blender：搭出整个房间，再拍成一支短片。

桌子、MacBook、灯具和 Clawd 都在场景里。连笔记本屏幕也不是贴一张静态图，而是模型另外写的网页，再放进这台 3D 笔记本里。

![Riley Brown展示的Blender房间](https://wechat2rss.bestblogs.dev/img-proxy/?k=2d279cf7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvnSvZS6G8Uq8x0qVdSIZv1RdjLdNYlSuhl3UGmibicHicUPsibpuNqB8rLcvh0WTYt3ZbSVrhGGXDKiccxumdTwhIu2GEATe6ic5AvoA%2F640%3Ffrom%3Dappmsg)

Riley Brown展示的Blender房间

按 Riley 的介绍，影片包含 13 个镜头、按键动作和光线变化，流程还接入了 RunPod 渲染，以及 ElevenLabs 的音乐和音效。他报告 4K 渲染用了 52 分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f6b0f58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmOnmha7kIdjZLicX7OGDHxsvKfxYGAqoiccHHEDY5FlKzXgwaL1iasJAmCHmeClKZwFLQpndKVibJ9S77BKwgGBQU76icA1mhH9u2E%2F640%3Ffrom%3Dappmsg)

## 八天写出一个操作系统

Anthropic 还让早期版本 Fable 5.2 从空文件夹开始，设计一个原型操作系统。模型协调了超过一千个子 Agent，连续八天编写、测试和审查代码。

八天后，这个系统能在笔记本上启动，有自己的内核、磁盘和键盘等驱动、文件存储、窗口、登录界面和安装器，还内置了 Claude。

![官方原型操作系统演示静帧](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6db00ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvm2ibu3ibVznWnmyAU3FwoDmqRElDI6GWUSSBjZ3C1MAlYTuic366niciaicHlG8otuEOjykbfbaCgl2vKgPuxnlEfzuHhsqJNhpboD0%2F640%3Ffrom%3Dappmsg)

官方原型操作系统演示

官方演示里，文件窗口旁就是 Claude。选中销售数据，把分析任务交给它，它还会同时制作一个 CSV 查看器。

另一项内部实践，是把一项关键生产服务从 Python 迁到 Rust。由早期 Fable 5.2 运行的 Agent 团队完成迁移后，服务启动速度达到原来的约 26 倍。

## 一千个Agent把证明做完

费马大定理的证明形式化，是这次另一项很大的工程。

研究者给一名主 Agent 和 999 名辅助 Agent 提供了 60 个待证明陈述、相关定义和 47 条已证引理。每个 Agent 有独立沙箱，用 Git 共享代码、Postgres 协调任务，没有网络访问。

最初，许多辅助 Agent 觉得大部分任务在预算内做不完。主 Agent 先集中处理较容易的部分，约 70 分钟完成最初挑出的 10 项，再把辅助 Agent 转向剩下的难题。

最后卡住的 Langlands–Tunnell 定理，又被拆成最多十层、包含 2,418 项任务的树。**约第 28.7 小时，最终证明通过 Lean 检查。**

![系统卡图8.12.3.B 同为1000个Agent的形式化进度 每个模型各运行一次](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ae73096&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkEf8ux0WsDFHDCkBM97mymTLIsNZSZJBqffaLAoicaFiaFibOklJ7T9P396ich4cyTjJSe5y8NyibEeWibr2mOIDabwIaUZYDZ5AiaBE%2F640%3Ffrom%3Dappmsg)

系统卡图8.12.3.B 同为1000个Agent的形式化进度 每个模型各运行一次

这是把已有数学证明转成计算机可逐步核查的形式。相同的一千 Agent 设置下，Opus 5.5 在 18 小时完成约 26%，续跑到 30 小时也只小幅前进。上图每个模型各运行一次，Fable 使用的是早期快照。

## 让电路板真的工作

Fable 5.2 还设计了三款电子设备：家庭语音助手中枢、USB 免提通话设备，以及掌上电子宠物。

![按Claude设计制作的三款原型 左下为电子宠物 中间为语音助手中枢 右下为USB免提设备](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d232961&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvmW64ld5G0HootUmlibiaCFJAa2ibaFjPrCSonmTwYTaZLW0AhT0RgwTcYicte93Wufe8Acib2mMYtoXiasGnRoN1FhEDx4HJ5iaTdgME%2F640%3Ffrom%3Dappmsg)

按Claude设计制作的三款原型 左下为电子宠物 中间为语音助手中枢 右下为USB免提设备

以 USB 设备为例，最初要求只有一小段：通过 USB-C 连接电脑，有麦克风和扬声器，支持蓝牙，并使用 PCB 天线。

模型写规格、选元件、画电路、布四层板、设计外壳，再写固件。为了让触控区域下的走线不跨层，它重新分配了芯片引脚；麦克风附近的走线不理想，就拆掉重排。

![语音助手中枢的麦克风区域布线调整前后](https://wechat2rss.bestblogs.dev/img-proxy/?k=29791410&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnF7oNC1liaxV2uXP32xnicMCu1af4PkVcYx1Wa8kbsaDicEQA5HibcHYjxARKH7Mwf8nZXAzAbfzOYoEZsq655cMb5hbSwaPvrEdY%2F640%3Ffrom%3Dappmsg)

语音助手中枢的麦克风区域布线调整前后

它还发现，语音助手中枢原来 25mm 长的拾音孔会在语音频段附近共振，于是把外壳改成楔形，缩短通道。

Diode 的工程师负责实际制造、测试和装配。三块板都不需要电气改板就能工作，目前仍是未完成商业认证的原型。

## Mythos继续深入专业研究

Mythos 5.2 的网络安全成绩也提高了。Anthropic 的 CVE Rediscovery 测试给模型提供漏洞修复前的项目快照，让它重新寻找已公开记录的漏洞。在这组 1,829 个 CVE 上，Mythos 5.2 达到 89.6%，Mythos 5.1 为 78.3%，关闭相关防护的 Opus 5.5 为 81.3%。

在生物研究中，它基于两个开源蛋白模型预测 AAV 病毒衣壳：先计算相互重叠的蛋白链组，再利用已知对称性拼接整体结构。34 次尝试中，28 次达到团队设定的结构准确度标准。

常规 Fable 的防护也做了调整。官方早期测试中，不必要的拦截比 5.1 少了约 55%。

## 最后

标准 API 现在是每百万输入 token 8 美元、输出 token 40 美元，上一代为 10 和 50 美元。可选 fast mode 的单价翻倍，出词速度最高达到普通模式的 2.5 倍。

Addy Osmani 提醒了一点：他们的测试里，5.2 使用了更多 token，单项任务成本与 5.1 大致相同。日常工作怎么选，Anthropic 仍推荐先从 Opus 5.5 medium 开始，更难的工程和研究再交给 Fable。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ba5e6c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlteBvE7Qa8kNHh98hW8VOR0v4RckDsylO0KsMrDnEmEZk3N2Cf90jrfpDibDUGgR3K09E4dlq8vorPPOevXO10zRy74uN2cHeA%2F640%3Ffrom%3Dappmsg)

Fable 5.2 已在 Claude、Claude Code、API 和主要云平台上线，API 默认 high，Claude 应用和 Claude Code 默认 medium。符合条件的付费套餐本周有额外使用额度或重置，Pro 也能临时试用；Mythos 继续通过安全与生命科学审核项目申请。

## 参考链接

* Anthropic 官方发布：<https://www.anthropic.com/claude-fable-and-mythos-5-2>
* 模型系统卡：<https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card>
* Artificial Analysis：<https://artificialanalysis.ai/models/claude-fable-5-2>
* 千Agent形式化实验：<https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/>
* 硬件设计实验：<https://www.anthropic.com/research/claude-electronics-design>
* 模型选型指南：<https://claude.dev/blog/which-claude-model-should-you-build-with/>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1c37d31a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650456708%26idx%3D1%26sn%3Da839835b9fbf7c3b9f8a3b008e2b3de2)
