---
title: "Anthropic发布Claude Fable 5.2与Mythos 5.2，字节跳动推出Seedream 5.5图像生成模型，美团开源LongCat-2.5模型权重，"
source: "机器之心SOTA模型"
category: "人工智能"
score: 83
published: "2026-11-10T18:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504074&idx=1&sn=6d61bdd5955b350904d3e77ce3759fbf"
tags: ["Fable 5.2", "LongCat-2.5", "Seedream 5.5"]
---

# Anthropic发布Claude Fable 5.2与Mythos 5.2，字节跳动推出Seedream 5.5图像生成模型，美团开源LongCat-2.5模型权重，

汇总当日模型更新：Anthropic发布Claude Fable 5.2/Mythos 5.2，美团以MIT许可开放LongCat-2.5权重，字节发布Seedream 5.5。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504074&idx=1&sn=6d61bdd5955b350904d3e77ce3759fbf)

## 内容

原创 每日发现最新 2026-11-10 18:23 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e5b8fd2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFbcVohMQkb8GGicTXdcZ2LYLnAicyEv7nbd9tRzrA11kP4DgTlj5W09awlylfkH9uNgSXicOedxOVribx21biaRkGCuCLuZjLdZOaHg%2F0%3Fwx_fmt%3Djpeg)

通用推理与Agent模型Claude Fable 5.2 / Mythos 5.2，多模态Agent模型LongCat-2.5，轻量多模态推理模型Meta Muse Ember，工作流Agent API LG K-EXAONE 2.5，图像生成与编辑模型Seedream 5.5，实时语音交互系统Shizuku-Duplex。

> 11 月 10 日，今天值得关注的项目覆盖通用推理、Agent、图像编辑与实时语音：LongCat-2.5 正式开放权重，Claude Fable 5.2 升级代码、推理和视觉能力，Seedream 5.5 支持更稳定的多轮编辑与透明图层。

**🧠 通用推理与 Agent**

**★ Claude Fable 5.2 / Mythos 5.2**

处理复杂代码、推理与视觉任务，提供公开接入和机构验证两种使用范围。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60707fb9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFatANFt4Ga2JgJ6F1NTgj229Wz6HVibOxiauVEoFsxRjXXJLeD8VynicSgiaZphQ8fOWebwpdxLk0ZqgWOibVjg8DGDpUAhrCKHDJlY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Anthropic 发布 Claude Fable 5.2 与 Mythos 5.2，更新代码、推理和视觉能力，面向复杂软件迁移、科学研究等长时间技术任务。两者使用**同一底层模型**，主要区别在于安全措施和开放范围。

Fable 5.2 已通过公开 API 提供，开发者可将其接入自己的应用与工作流。Mythos 5.2 则只向通过验证的网络安全或生命科学机构开放。对于一般开发者，当前可选择的公开接入版本是 Fable，不能将 Mythos 的发布理解为面向所有用户开放。

**上手门槛**

**开发接入**：🟢 低｜Fable 提供公开 API

开发平台：<https://platform.claude.com/>

发布说明：<https://www.anthropic.com/claude-fable-and-mythos-5-2>

**★ LongCat-2.5**

结合视觉理解与长程 Agent 编程，支持整项目构建、设计和 3D 任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c87d05b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYibL0X9xaDoDCrrSokwD5fXKRbBCEPpuMDWADrHyG2Wibl8XeTUPPUz77icghic3l33TPr6fSERMJs1xd249jrPqXzR4rOpZYLRicE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

美团 LongCat-2.5 本次正式开放模型权重，并采用 **MIT 许可证**。模型使用原生多模态 MoE 架构，将视觉理解与长程 Agent 编程放在同一能力框架中，覆盖整项目构建、设计及 3D 等任务，面向需要连续完成多步工作的开发场景。

开放权重提供了自行部署的路径，但部署规模仍是关键条件：BF16 权重仓库约为 3.56 TB，另有 W4A4 版本可选。量化版本不能直接等同于普通设备可运行；自行部署仍需大规模多卡资源，适合有相应计算基础设施的团队评估。

**上手门槛**

**在线使用**：🟢 低｜官方聊天网站可用

**自行部署**：🔴 极高｜需大规模多卡资源｜提供 BF16 与 W4A4 权重

在线体验：<https://longcat.ai/>

模型权重：<https://huggingface.co/meituan-longcat/LongCat-2.5>

量化权重：<https://huggingface.co/meituan-longcat/LongCat-2.5-W4A4>

**★ Meta Muse Ember**

接收文本、图像和音视频输入，处理代码子任务、工具调用与长文档。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7744494&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYxBMfibMFfA46Bxn0icF6ed2sJlGdexcwSthpqDFYEX1h6wje13JpJJEsqAh3w5fVGFCBC5aJ1VCOzV4p6UdYrLD3evqQiamhpXQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Meta 本次发布 Muse Ember，定位轻量多模态推理模型，可接收文本、图像、音频和视频输入。其任务范围包括代码子任务、工具调用、路由、信息提取与长文档处理，适合在较大的工作流中承担明确的分工。

对开发者而言，模型既能处理多种输入，也可用于决定任务流向或提取后续步骤需要的信息。当前官方提供 Muse Code 与 Meta API 两条使用入口，开发接入采用标准 API 方式。模型**尚未公开权重**，因此现阶段应按托管服务评估接入，而非规划本地部署。

**上手门槛**

**开发接入**：🟢 低｜通过 Meta API 接入

模型介绍：<https://dev.meta.ai/models/muse-ember>

接入文档：<https://dev.meta.ai/docs/choose-a-model>

**★ LG K-EXAONE 2.5**

通过免费 API 提供代码、推理和工作流 Agent 能力，仅限非商业使用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1e12a1a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFY7ZDm7Afl1s9reE0E7NSJckiaXxOSiakNgdMSia1icSkMiaX5KaHQLibtfFDVPUDRiaPJ6k65l5j3XsTrJTP95XrkNktZLboXlhdFflA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

LG 免费开放 K-EXAONE 2.5 API。该版本在 8 月版本基础上追加训练，重点面向复杂推理、代码开发与工作流自动化，开发者可用于代码生成、调试、重构和测试等任务。本次值得关注的变化是 API 开放，而非模型首次发布。

免费开放同时附带明确的使用边界：服务**严格限于非商业用途**，并禁止集成到产品中供第三方调用。因此，开发者可以按官方规则开展非商业试用与评估，但不能将免费 API 直接作为对外产品的模型服务。当前未提供模型权重，开放范围是 API 接入。

**上手门槛**

**开发接入**：🟢 低｜免费 API，仅限非商业用途｜禁止集成产品供第三方调用

API 文档：<https://docs.exaone.ai/en/docs/overview>

服务条款：<https://docs.exaone.ai/en/terms/terms-of-service>

**🎨 图像生成与编辑**

**★ Seedream 5.5**

在多轮编辑中保留未修改区域，并生成可提取的透明与半透明 RGBA 图层。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=534382eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaiaYd1rppfERghbniaIm2jv1s21jBLzTpBymk1V2TjrswoOKFNJ2c0PicFgxuB8j4EdIu0QQKDwx6EQibVo2KO9BxUvnRnFdolCo0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

字节跳动本次发布 Seedream 5.5，更新重点包括多轮编辑的稳定性与图像真实感。连续修改图片时，模型强调保留未编辑区域，让用户围绕选定内容逐步调整，减少每轮修改对其余画面造成的变化。

另一项变化是**原生支持透明与半透明 RGBA 图层**，并可从图像中提取素材。这让输出不只是一张完整画面，也能用于需要独立素材的后续编辑。官方页面提供 Dola 与 BytePlus Playground 入口，可通过网页体验；当前未开放权重，不能据此推定已有自行部署版本。

**上手门槛**

**在线使用**：🟢 低｜通过 Dola 或 BytePlus Playground 网页使用

在线体验：<https://www.dola.com>

在线工作台：<https://ai.byteplus.com>

发布说明：<https://seed.bytedance.com/en/seedream5_5>

**🎙️ 实时语音交互**

**★ Shizuku-Duplex**

在日语对话中边听边说、响应插话，并异步检索信息而不打断谈话。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7c78130&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZXKkbVxb2oBocbNlaMdX3SXM5CZWK8ZTN0WLIPDooGdeQyuibZZHRZsFQKQsVVClpMWMd3ju7ImiaGOd5IzgzSKXE6NuyvKXEXA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Shizuku 于 11 月 8 日展示 Shizuku-Duplex，探索日语全双工语音交互。系统能够边听边说，并允许用户在对话中插话；交互过程不必始终按照一方说完、另一方再回答的固定顺序展开，重点是让连续语音交流更自然。

系统将实时对话与后台任务分开处理：后台异步检索信息时，前台仍可继续交流。当前官方提供技术介绍与演示，尚未确认公开代码、模型权重或 API 入口，本次按**技术预览**收录。

技术演示：<https://shizuku.ai/blog/1/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=50b8d834&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504074%26idx%3D1%26sn%3D6d61bdd5955b350904d3e77ce3759fbf)
