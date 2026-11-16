---
title: "阿里正式发布Qwen4-Max万亿参数模型，Thinking Machines开放Inkling 2 Small模型权重"
source: "机器之心SOTA模型"
category: "综合"
score: 85
published: "2026-11-16T18:47:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504114&idx=1&sn=b2627a09130e4d85be031bae1bae8929"
tags: ["Qwen4-Max", "Inkling 2 Small", "Apache 2.0", "Haru-4B"]
---

# 阿里正式发布Qwen4-Max万亿参数模型，Thinking Machines开放Inkling 2 Small模型权重

阿里发布Qwen4-Max万亿参数模型，Thinking Machines追加开放Inkling 2 Small权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504114&idx=1&sn=b2627a09130e4d85be031bae1bae8929)

## 内容

原创 每日发现最新 2026-11-16 18:47 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2d29d7ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFb1DFKl4oQbDjyVjsmaibwX3icjUekCQFadL7BAuJdmIV57wATzkS9xMWq6ztMzIl4fJibjeZ4ricMbuJ38CGuPpibD3ajKYRCibSh2w%2F0%3Fwx_fmt%3Djpeg)

通用模型Qwen4-Max，多模态混合专家模型Inkling 2 Small，Agent安全文献资源库Awesome-Agent-Security-Papers，全双工语音交互模型Haru-4B，视觉语言动作模型NEO-VLA。

> 11 月 16 日，今天值得关注的项目覆盖通用模型、Agent 安全、语音交互与具身智能：Qwen4-Max 正式发布，Inkling 2 Small 追加开放权重，Haru-4B 将同时听说的语音交互带到本地设备。

**🧠 通用模型**

**★ Qwen4-Max**

结合原生视觉与百万 Token 上下文，处理编码、工具调用和复杂工作任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4907edc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbFyHqPC9Jh5gL3LPTsguIa2JxTTVXmvbGAlaKcNwTib79EpLCibAbmm2GbCK9MaImHEV45zPCvDfyCwQ32cYTIkWZRIIqy7GfPI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

阿里巴巴于 11 月 16 日正式发布 Qwen4-Max。官方公布模型总参数量为 2.4 万亿、激活参数量为 710 亿，支持原生视觉与 100 万 Token 上下文，面向编码、工具任务及复杂工作场景，将图像信息与长篇材料纳入任务处理。

正式版已通过 QwenCloud 的 Token Plan 和 API 开放，也可在 QwenWork、QwenStudio 中使用。个人用户可以从工作产品进入，开发者则可通过云端接口接入自己的应用；此次尚未开放 Max 模型权重。

**上手门槛**

官方发布：<https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783>

**★ Inkling 2 Small**

以混合专家架构处理图像理解、推理、编码与 Agent 任务，并开放模型权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1ef62cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbkMKWkZHIJjvzFsSqLPQBmL2VNjiaAicduKDyBNCiapV9NZReHRd5xHKwL86YFY7on8XIovicpyO2ElTLRNthfkveoSDg7nqiaLQico%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Thinking Machines 于 11 月 5 日发布 Inkling 2 Small，并在 11 月 12 日追加开放 Apache 2.0 许可的模型权重。模型采用混合专家架构，总参数量为 5940 亿、激活参数量为 170 亿，覆盖图像理解、推理、编码和 Agent 任务。

项目已获得 vLLM、SGLang 等推理框架支持，为开发者提供自行部署路径。不过，激活参数描述的是单次计算参与的规模，不能据此估算完整模型的存储需求。部署仍须围绕 5940 亿总参数规划硬件，更适合具备大型计算资源的团队。

**上手门槛**

**自行部署**：🔴 极高｜需按 5940 亿总参数配置内存与显存资源

模型权重：<https://huggingface.co/thinkingmachines/Inkling-2-Small>

官方介绍：<https://thinkingmachines.ai/news/inkling-2-small/>

**🛡️ Agent 安全**

**★ Awesome-Agent-Security-Papers**

按 Agent 生命周期梳理攻击、评测与防御文献，帮助定位不同环节的安全风险。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32a74f82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZib67UWUvTRj5r8GGU8x5jSG4Ac09CMdWPf2gYNgeicruKLdyBt1e3WzLkj1BIOztuon7WWauOd8tRmhBZAFe59tE2ZNjp6Bydc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这是一份围绕通用 Agent 安全的论文与文献资源库，对应综述 Pandora&#x27;s Toolbox: A Survey of Generalist Agent Security from the Lifecycle Perspective。仓库提供中英文 README，按来源准入、编排、执行及持久状态反馈组织风险、攻击、评测和防御研究。

整理范围包含技能文件投毒、工具输出注入和跨会话记忆污染等问题，将外部内容进入系统后的影响放回完整生命周期中观察。开发者可据此查找相关论文、梳理安全设计中的薄弱环节；该项目本身不提供可直接运行的安全扫描或防护工具。

**上手门槛**

文献仓库：<https://github.com/MurrayTom/Awesome-Agent-Security-Papers>

**🎙️ 语音交互**

**★ Haru-4B**

支持同时听说的全双工语音交互，并通过文字角色设定和短音频参考调整角色与音色。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bad2c6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYF1mqRTTLtKh89dgIiavFOsVHNrK8aDdEXNPdias5b5kic5y29YHsjhd6tUxs7o7hJWBn76PYg1ZlPibfCRILNA3ZYGyvw4HP3S5M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

higurashi-ai 发布的 Haru-4B 支持全双工语音交互，可以在说话的同时接收声音，覆盖中、英、日等九种主要语言。使用者可提供文字角色设定和一段简短的音色参考，探索不同角色下的语音交互。

模型以 Qwen3.5-4B 为骨干，完整模型在 Hugging Face 标注约 50 亿参数，采用 Apache 2.0 许可。它是面向研究的预训练模型，尚非经过指令微调的助手。项目提供约 12GB NVIDIA 显存的运行路径，以及基于 MLX 的 Apple Silicon 本地应用。

**上手门槛**

**自行部署**：🟢 较低｜约 12GB 显存的 NVIDIA 显卡，或 Apple Silicon 本地应用路径

模型权重：<https://huggingface.co/higurashi-ai/Haru-4B>

项目地址：<https://github.com/higurashi-ai/Haru>

**🤖 具身智能**

**★ NEO-VLA**

将图像、语言和动作纳入原生架构，用约 20 亿参数模型完成机器人抓取、放置等任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=673e5eeb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFboh2vaZl2YibT4GibJwJRjUPWRSsCicECC94ic4axh8f7Qe3EdUpFDX9NoiazVB6zecb1na9SxNjbgCSFsqvoMdp4c39bgkFicQcQWs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

南洋理工大学 S-Lab、商汤与 Ropedia 推出的 NEO-VLA，是约 20 亿参数的原生视觉语言动作模型。它通过轻量卷积将图像切分为图像块，并与语言一起送入同一主干，无需独立的预训练视觉编码器。

模型再将多层特征送入基于流匹配的动作专家，生成机器人动作。项目在模拟环境和真实机器人上测试了抓取、放置等任务，已公开论文、代码、模型权重及动作预训练数据，供具身智能开发者继续研究；用于实机时还需准备机器人硬件并完成控制适配。

**上手门槛**

**自行部署**：🔴 高｜实机运行需机器人硬件及控制适配

项目主页：<https://weichenfan.github.io/NEO-VLA-Page/>

代码仓库：<https://github.com/EvolvingLMMs-Lab/NEO>

模型权重：<https://huggingface.co/weepiess2383/NEO-VLA>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1bbe41d3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504114%26idx%3D1%26sn%3Db2627a09130e4d85be031bae1bae8929)
