---
title: "蚂蚁百灵开源LingSante-3.1-air-VL与LingSante-3.1-flash医疗推理模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 80
published: "2026-11-23T18:41:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504165&idx=1&sn=5489cda0a57241f4563b39e2da69d2f9"
tags: ["LingSante", "医疗推理", "MIT开源"]
---

# 蚂蚁百灵开源LingSante-3.1-air-VL与LingSante-3.1-flash医疗推理模型

蚂蚁百灵开源医疗图文模型LingSante-3.1-air-VL（124B总参、256K上下文）与医疗文本推理模型LingSante-3.1-flash（560B总参、1M上下文），均MIT许可。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504165&idx=1&sn=5489cda0a57241f4563b39e2da69d2f9)

## 内容

原创 每日发现最新 2026-11-23 18:41 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3739678c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUibyxhuYSuFbLIRPK7syeaFU56wDsH4lgnByhJweRhJwc6Tz6BVfpicGP58bthkJib7jyZYFIc6R1LJ0sgmnHbQpYwOHqrvrhqgiaucibUMZ01eM%2F0%3Fwx_fmt%3Djpeg)

医疗图文理解模型LingSante-3.1-air-VL，医疗文本推理模型LingSante-3.1-flash，图文理解模型Inkling 2 Mini，结构化决策模型Karpo Decision 31B，本地推理模型Edge0-145B，视觉编码器dNaViT。

> 11 月 23 日，今天值得关注的近期项目覆盖医疗推理、多模态理解、结构化决策与本地推理：LingSante 开放医疗文本及图文模型，Inkling 2 Mini 支持百万 token 图文上下文，Edge0 探索通过显存与内存协同运行大型 MoE。

**🩺 医疗理解与推理**

**★ LingSante-3.1-air-VL**

理解医疗图像与文字，辅助报告生成和研究分析，支持 256K 上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2325959f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFb61fic5lWhJibfgmC4Gz3clrmVTSGBOEicODdwWudj8lJx4ic0icl4xibrx3EMG9x7ISfMV9RGveTJLneJsbLVXwCOPEdhkZLN4Tp8M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

LingSante-3.1-air-VL 基于 Ling-3.0-flash-VL 构建，面向医疗图文任务。官方公布模型总参数为 **124B、激活参数为 5.5B**，支持 256K 上下文，可结合医疗图像与文字材料进行分析。

模型权重已按 **MIT 许可证开放**，适合医疗图像理解、报告生成及研究辅助。输出仍需专业人员核验，不应替代临床判断；部署时也需按总权重评估资源，不能只看激活参数。

**上手门槛**

**自行部署**：🔴 极高｜124B 总权重｜需多卡运行

模型权重：<https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

**★ LingSante-3.1-flash**

处理医疗文本推理、循证检索与长任务，支持百万 token 上下文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0996839&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZiar5aibFAbe8xyc3uaFbW4EWlY6icOPebXwDUGHf6pudtI23Lg5HvQiapIhyiaYJsebAYMSlYNk9qaBoeHXO0m3nurTc97aeHKaMk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

LingSante-3.1-flash 是面向医疗文本的 MoE 模型。官方公布其总参数为 **560B、激活参数为 25B**，上下文长度达到 1M token，支持围绕大量医疗材料开展推理和长任务处理。

项目侧重医疗推理、循证检索等场景，权重按 **MIT 许可证开放**。它为团队搭建医疗研究辅助流程提供模型基础，但生成结论仍需核验；大规模权重和长上下文也使部署更适合具备多卡及运维能力的团队。

**上手门槛**

**自行部署**：🔴 极高｜560B 总权重｜需多卡与专业运维

模型权重：<https://huggingface.co/inclusionAI/LingSante-3.1-flash>

**👁️ 图文理解**

**★ Inkling 2 Mini**

接收文字和图像并输出文字，以循环计算支持百万 token 上下文处理。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a6b38f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYRkHtMdAZrokDzLKxs76icicKa3aK0CLmqlNjhSXRjcUNhN8oTdvL4GszKttL6lCkXbH6w2eovmubZmiakxib8wIMBX4WIWic372Gg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Thinking Machines 于 11 月 20 日发布 Inkling 2 Mini，支持文字、图像输入和文字输出，提供 **1M token 上下文**。模型总参数为 26.4B，激活参数为 3.4B，可用于长文档及图文材料处理。

其循环计算设计会重复使用部分权重，官方另给出 5.4B 的循环计算激活量口径，不能将它等同于独立参数规模。权重按 **Apache 2.0 开放**，开发者也可通过 Tinker 接口调用。

**上手门槛**

**开发接入**：🟢 较低｜可通过 Tinker 接口调用

**自行部署**：🟢 较低｜支持 32GB 及以上统一内存的 Apple Silicon 设备

模型权重：<https://huggingface.co/thinkingmachines/Inkling-2-Mini>

发布说明：<https://thinkingmachines.ai/news/inkling-2-mini/>

接口文档：<https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/>

**🎯 结构化决策**

**★ Karpo Decision 31B**

对文字、JSON 和图片状态直接输出候选概率，在一次前向计算中回答多个决策问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6850a0cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZpcqkicMDtuH4aFADmToWfpTS4FmYqHQzbDzOaAJFPmelX6KVHaAib9loYQ4WPWbhI3O2HibIsGpRouKwbt4aw25svRrJjqm8rgk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MachinePulseAI 的 Karpo Decision 31B 基于 Gemma 4 微调，提供 31.3B 参数的 BF16 权重。它接收文字、JSON 或图片状态，**直接输出候选概率，不生成回答文本**，适合需要明确选项的决策流程。

一次前向计算可处理多个问题，支持最多 255 个候选项的选择、真假判断和评分，上下文为 32768 token。项目提供 Python API 与 HTTP 服务，但需配套**专用决策推理实现**，不能直接按普通聊天模型接入。

**上手门槛**

**自行部署**：🔴 高｜31.3B BF16 权重｜需专用决策推理实现

模型权重：<https://huggingface.co/MachinePulseAI/karpo-decision-31B>

**🛠️ 本地模型推理**

**★ Edge0-145B**

通过显存与系统内存协同调度，在本地运行 145B 参数的量化 MoE 模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=235dbcb6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaLzolc8sxnoM9nMicXQWDGVWg9xvGQnOe2eX6qJGYBOJ9B9QBXmoNpnHv3bgUgqP5hJicdBjHdOQNEChmjqyxPicLicATR2NowRr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Edge0-145B 是基于 Qwen3.8-Flash-Next 衍生的 MoE 模型，总参数 145B，激活参数 10.12B。项目提供 Q3\_K 与 NVFP4 版本，权重体积分别约为 **40.81 GiB 和 47.79 GiB**。

配套的 edge0-strata 在 GPU 显存与系统内存间调度权重，因此不能把运行方式理解为全部权重驻留显卡。项目面向 Linux、Windows 和 NVIDIA GPU，需编译定制引擎；评估设备时应同时考虑**显存与系统内存**。

**上手门槛**

**自行部署**：🔴 高｜需编译定制推理引擎｜依赖 NVIDIA GPU 与系统内存协同

项目地址：<https://github.com/Edge0-AI/Edge0>

模型说明：<https://github.com/Edge0-AI/Edge0/blob/main/docs/models/edge0-145b.md>

**🧩 视觉编码**

**★ dNaViT**

将原生分辨率图像转为统一离散编码，为重建、理解、生成和编辑提供视觉表示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ee96816&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYlSNicsNyMNPxVu2dnqYQJf66R3rordk69QxxI09DLK7libicGETJYT9m6Q9NqMd6DZYkdjQlr5l7HHWunzBfzyRQ0GstooXsNLI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

美团 dNaViT 是视觉 tokenizer，相关代码位于 LongCat-Next 仓库。它面向原生分辨率图像，尝试用**统一离散编码**连接重建、理解、生成和编辑任务，本身不是可直接对话的独立模型。

方案冻结视觉编码器，以轻量 ResMod 补充细节，并通过分组量化在**不增加空间序列长度**的情况下编码信息。三阶段训练兼顾语义表达与像素还原，为多种视觉任务共享表示提供基础，仓库代码采用 MIT 许可证。

代码仓库：<https://github.com/meituan-longcat/LongCat-Next/tree/main/dNaViT>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b6adc336&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504165%26idx%3D1%26sn%3D5489cda0a57241f4563b39e2da69d2f9)
