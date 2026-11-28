---
title: "蚂蚁灵波开源LingBot-Navi导航模型，inclusionAI发布Ming-Image-0.2-Design设计图像模型，Tripo推出H3.5 Preview 3D生成模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 72
published: "2026-11-28T09:38:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504212&idx=1&sn=74aac3d79fb3db600f6289062cda25cb"
tags: ["LingBot-Navi", "Tripo H3.5", "DFly2"]
---

# 蚂蚁灵波开源LingBot-Navi导航模型，inclusionAI发布Ming-Image-0.2-Design设计图像模型，Tripo推出H3.5 Preview 3D生成模型

机器之心汇总多款新模型：蚂蚁灵波开源机器人导航模型 LingBot-Navi 及511个场景数据，Tripo 上线 H3.5 Preview 3D生成，腾讯开放 DFly2 推理加速草稿模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504212&idx=1&sn=74aac3d79fb3db600f6289062cda25cb)

## 内容

原创 每日发现最新 2026-11-28 09:38 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdab28a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFap68QqCUNLBAqQufSjaqpaibCjzEj1hhSWfxALo3jWWvHCsQFXrFwibJe0AD7icovTzicsyxQlnWJTRt5Ws2kHWibHUm5jwYh60JtY%2F0%3Fwx_fmt%3Djpeg)

机器人导航模型LingBot-Navi，机器人触觉表征研究WiTac，视觉设计生成模型Ming-Image-0.2-Design，3D生成模型Tripo H3.5 Preview，通用推理模型Sber GigaChat 4，推理加速草稿模型腾讯DFly2，音频编辑模型SteerSound。

> 11 月 27 日，今日关注的项目覆盖机器人、视觉创作、通用推理、推理加速与音频编辑：LingBot-Navi 开放导航代码、权重及场景数据，Tripo H3.5 Preview 在 Studio 提供高精度 3D 生成预览，DFly2 开放用于大模型推理加速的草稿模型与训练代码。

**🤖 机器人**

**★ LingBot-Map 2.0 / LingBot-Navi**

把历史观察存入三维空间记忆，让机器人定位目标、跨任务记路并完成导航。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=43a68c23&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYtSnibvIz7XZl0PrQib4nqxbPsAYL7RatvA0lBAfexDax3mOfmjSI3yj0VbxW2Cjd8b2iaTy9ueKnBpkIoOZsc3SeCiaicicJickuAAg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

蚂蚁灵波于 11 月 26 日开放 LingBot-Navi 的代码、权重及 511 个场景数据。模型基于 Qwen3.5-4B，将历史观察锚定到三维表面，支持按物体、图片和坐标寻找目标，并在不同任务之间保留路线经验，减少每次导航都从头理解环境的重复工作。

同系列 LingBot-Map 2.0 研究通过内部几何记忆修正重建偏差，但当前发布的 Base Streaming 仅支持纯因果流式重建，**不包含带 GCR 纠偏的混合模式权重**。两者分别对应空间建图与导航决策，接入机器人时仍需完成传感器和控制接口适配。

Navi 采用 Apache 2.0 许可；Map Base Streaming 模型卡采用 CC BY-NC 4.0，下载文档仍要求具备访问权限的账号。

**上手门槛**

**自行部署**：🔴 高｜机器人闭环需接入传感器与控制接口｜Navi 需配合空间记忆与局部规划组件

导航模型：<https://huggingface.co/robbyant/lingbot-navi>

导航代码：<https://github.com/Robbyant/lingbot-navi>

建图模型：<https://huggingface.co/robbyant/lingbot-map-v2-base-streaming>

**★ WiTac**

融合腕部视觉、手部运动与触觉信息，帮助机器人处理依赖接触反馈的操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f96cc8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaIBAFZHkRTyvmHGTIjibI03OoRRQTPwh99em5UovuRRtN5dafGqlb1bSbx7p2K34Mm41mS09mtSAl8wC3YGRab5d7JHIz6JQsY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

WiTac 是本期补收的机器人触觉研究，论文于 11 月 16 日公开。它把腕部相机看到的局部画面、手部运动和触觉信号共同编码，再将融合表示送入视觉语言动作模型。这样，策略不仅能观察目标外观，也能结合手与物体的接触状态决定下一步动作。

项目使用近 300 小时 SharpaDex 数据预训练，并在四类接触操作任务上评估接入 GR00T N1.7 与 π0.5 后的表现。项目方报告，两种策略均获得改善，显示该表示有望用于加强现有操作模型的接触反馈。本条为研究介绍，完整 WiTac 策略权重尚未核实。

相关资源中，已提供将单通道形变图转为 512 维触觉特征的独立编码器，采用 Apache 2.0；SharpaDex-v1.0 数据集采用 CC BY-NC 4.0。这些资源不等于完整 WiTac 策略已开放。

**上手门槛**

触觉编码器：<https://huggingface.co/Sharpa-Robotics/sharpawave-deform-encoder>

数据集：<https://huggingface.co/datasets/Sharpa-Robotics/SharpaDex-v1.0>

研究主页：<https://wrist-informed-tactile-representations.github.io/>

论文地址：<https://arxiv.org/abs/2611.21057>

**🎨 视觉创作**

**★ Ming-Image-0.2-Design**

生成包含复杂构图、光照和文字的设计图，面向电商主图、界面与空间设计。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=315de928&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZLghMgLn3MPrbQZ7uqw8GkUdOynd0ic9hC2El3ZhX6KI7ibUECE4P25LLkicQle9sheqyITrZGUMt4DIMqz0MA0icc3PB5Ya9lOWo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

inclusionAI 发布 Ming-Image-0.2-Design 权重，采用 **MIT 许可**。模型围绕设计类图像生成强化复杂构图、光照表现和文字呈现，覆盖电商主图、UI 与空间设计等场景，适合需要在同一画面中安排主体、布局和文字信息的创作任务。

这一版本的使用判断需要看完整生成链路：官方标注的 **6B 仅指 DiT 主干**，不代表全部模型参数。官方已在单张 80 GiB 显存的 CUDA 显卡上验证运行，这是一项已验证配置，不能直接视为最低显存要求。评估本地部署时，应同时考虑其他常驻组件的资源占用。

**上手门槛**

**自行部署**：🔴 高｜官方验证配置为单卡 80 GiB 显存，并非最低要求｜6B 仅指 DiT 主干

模型权重：<https://huggingface.co/inclusionAI/Ming-Image-0.2-Design>

项目代码：<https://github.com/inclusionAI/Ming-Image>

**★ Tripo H3.5 Preview**

从图片或文字生成最多 500 万三角面的 3D 模型，并提供可打印性检测与修复。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84a379dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbicyjnXmCHhFqQXS9oAgA5vUE9Xt8Y0Pqxmzn9oz5zfmP5w652ibYibMXCLjgp66WrantxCCoc6uAKZ8Lr7VicEelaQFTHmwhTsjU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Tripo H3.5 已在官方 Studio 提供预览，支持图片和文字生成 3D 模型，**最多输出 500 万三角面**。此次增强着重于几何结构本身的细节，而不只是通过贴图制造精细观感，可用于探索需要更丰富形体细节的打印模型与游戏高精度资产。

Studio 同时提供可打印性检测和自动修复，帮助处理生成结果到打印准备之间的部分步骤。不过，三角面数量不代表模型已完成绑定或适合直接投入动画制作。普通注册账号可以生成 H3.5 模型，但**下载该版本生成的模型需要付费权益**，使用前应按最终交付需求判断。

**上手门槛**

**在线使用**：🟢 低｜注册可生成｜下载 H3.5 生成模型需付费权益

在线体验：<https://studio.tripo3d.ai/>

官方介绍：<https://www.tripo3d.ai/blog/tripo-h3-5>

**🧠 通用推理**

**★ Sber GigaChat 4：708B-A41B / 37B-A4B**

在同一模型中切换即时回答与推理，支持百万上下文和多步工具任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8607795&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaw1J0HXy308RWSmDsiawAV0wXOoFpnC8Vc2aIbdiaWwzPewNp7j5ibtWZCsdESNOo5jYOIAgWVk7w2wwyLaHkKgrDzLnJFCP9HqU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GigaChat 4 开放两个混合专家版本：708B 总参数、41B 激活参数，以及 37B 总参数、4B 激活参数。模型支持 100 万上下文，在同一检查点中提供即时回答与推理模式，并面向需要多步调用工具的任务，减少为两类回答方式分别维护模型的需要。

此次提供 FP8、BF16、GGUF 和基础模型，但部署资源仍应按实际加载的总权重计算，不能只看激活参数。708B 版本需要多卡承载，37B 官方 FP8 示例使用单张 H100 80GB；长上下文还会增加运行时缓存开销，选型时需把模型规模与实际输入长度一起评估。

许可证需分开看：708B 采用 MIT；**37B 采用个人非商业许可，不允许组织使用**，不能将两个版本都视为可自由商用。

**上手门槛**

**自行部署**：🔴 极高｜708B 版本需多卡承载

**自行部署**：🔴 高｜37B 官方 FP8 示例为单张 H100 80GB｜仅限个人非商业使用

708B 模型：<https://huggingface.co/ai-sage/GigaChat4-708B-A41B>

37B 模型：<https://huggingface.co/ai-sage/GigaChat4-37B-A4B>

**⚡ 推理加速**

**★ 腾讯 DFly2**

复用目标模型的稀疏缓存与候选信息，加速草稿生成和大模型推理。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0e45fc3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbL6AhsOlnmDY44jfmrPXbyjCW8VbdOdu7OlrRl0voiaryPnbfbcVU9OiaDnIeA9bb2CVWtmUH4ibwG6XoTRcia0gG3I8oxGVaeEjI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯 AngelSpec 于 11 月 26 日完整开放 DFly2 权重、训练代码和技术报告。它用于投机解码的草稿生成，复用目标模型的稀疏 KV 缓存与 top-k 信息，减少草稿计算开销，再由目标模型验证候选内容，为大模型服务提供推理加速路径。

当前适配 Hy4 flash、DeepSeek-V4.1-Flash 和 GLM-5.3-Flash。DFly2 不能独立承担问答，运行时必须同时部署目标模型与草稿组件，并适配推理引擎。代码采用 Apache 2.0，第三方组件及目标模型的许可条件仍需分别遵守。

**上手门槛**

**自行部署**：🔴 极高｜需同时部署目标大模型与草稿组件｜需匹配支持的推理引擎

模型集合：<https://huggingface.co/collections/AngelSlim/angelspec>

项目代码：<https://github.com/Tencent/AngelSpec>

**🎧 音频编辑**

**★ SteerSound**

按文字指令生成、增删和替换声音，并调整音量或音调，尽量保留其余背景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df7eaee2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZDFQYicvqRuTZZMk2xRHhRibV9EsGn692hia1O2YBseBl9rQV4b0AFKlGV6uSmWU8ibM7djUj3PYgmiaxsicK2Y7H4k1GESZWWzjA34%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

中国人民大学、腾讯、香港大学等团队推出 SteerSound，覆盖声音生成、添加、删除、替换、音量调整和音调调整六类任务。其 STEER 两阶段方法着重减少编辑时选错声源的问题，在修改指定声音的同时保留其他背景，适合围绕短音频片段开展定向编辑。

官方代码提供命令行、Python 调用及训练流程，并给出权重与数据入口。模型主干约 6.73 亿参数，加上文本编码器、音频编解码等组件，总计约 13.48 亿参数。当前处理范围为 **10 秒、16 kHz 单声道音频**，一次执行一种操作，使用时需按片段和编辑目标组织输入。

**上手门槛**

**自行部署**：🟡 中｜需组合多个音频与文本组件｜处理 10 秒、16 kHz 单声道音频，一次一种操作

模型入口：<https://huggingface.co/GeWu-Lab/SteerSound>

项目代码：<https://github.com/GeWu-Lab/SteerSound>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b0b8270f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504212%26idx%3D1%26sn%3D74aac3d79fb3db600f6289062cda25cb)
