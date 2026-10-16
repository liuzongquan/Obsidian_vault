---
title: "Meta开源Muse Spark Open多模态Agent模型，NVIDIA发布Nemotron 3.5 Super VL与Bolt，Kling 4.0上线"
source: "机器之心SOTA模型"
category: "综合"
score: 85
published: "2026-10-16T18:43:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503881&idx=1&sn=42ee8f86f3aadecee80ca2e1ec8c2c6b"
tags: ["Muse Spark", "Nemotron 3.5", "Kling 4.0"]
---

# Meta开源Muse Spark Open多模态Agent模型，NVIDIA发布Nemotron 3.5 Super VL与Bolt，Kling 4.0上线

机器之心汇总：Meta 开源 816B/42B 多模态 Agent 模型 Muse Spark Open，NVIDIA 发布 Nemotron 3.5 Super VL 与 Bolt，Kling 4.0 上线。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503881&idx=1&sn=42ee8f86f3aadecee80ca2e1ec8c2c6b)

## 内容

原创 每日发现最新 2026-10-16 18:43 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1119ff0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFZDG9AI1XOkS01sj9icz2L1cSqwrxpNov2wQkjBYtFCerTeJAQmiamt5QsGict0YaGRoI9RjYuu4qAr58gG8uicEKfdl3vRF9FaMDM%2F0%3Fwx_fmt%3Djpeg)

多模态Agent模型Meta Muse Spark Open，多模态理解模型NVIDIA Nemotron 3.5 Super VL / Bolt 74B-A9B，视频生成模型Kling 4.0，图像生成与编辑模型FLUX 3 Image Klein，图像生成与编辑模型Krea 3，决策与任务分流模型IBM Granite Switch 4.1

> 10 月 16 日，今天关注的项目覆盖多模态 Agent、视频与图像生成、决策和时序预测：Meta 开放 Muse Spark Open 权重，Kling 4.0 扩大视频创作能力的可用范围，Mistral 发布可在 CPU 上运行的 Timestral。

**🤖 多模态 Agent**

**★ Meta Muse Spark Open**

理解文本、图像、视频和音频，在百万 Token 上下文中处理编程与长程工具任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1f55980&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFY8foALJpFOIm7ewNaxRN0OAiaIXiajhqrLiaraFiak174xxMp7zEn5aypHf4r9M0CxtBBOnBTMg9U1L86s1MYqJfotBXLFWZ5owtM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Meta 近日开放 Muse Spark Open 权重。这是一款拥有 **816B 总参数、42B 激活参数**的混合专家模型，支持 1M 上下文，接收文本、图像、视频和音频输入，并以文本输出结果。它面向编程和需要连续调用工具的 Agent 工作流，可把多种素材纳入同一任务进行理解与推理。

本次提供 BF16 与 NVFP4 权重。下载需填写身份及机构信息并接受自定义 Muse Model License，使用时须按条款署名；提供模型服务且与关联方合计连续 12 个月营收超过 2000 万美元的业务，须与 Meta 另签协议。816B 总权重仍意味着多卡或高内存部署需求。

**上手门槛**

**自行部署**：🔴 极高｜816B 总权重规模｜需要多卡与高内存部署环境｜下载需提交身份及机构信息并接受许可证

模型权重：<https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>

量化权重：<https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B-NVFP4>

**★ NVIDIA Nemotron 3.5 Super VL / Bolt 74B-A9B**

理解图像、文档和视频并调用工具，提供百万上下文与压缩部署两类选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a5aef7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFY3EgcJjg3DBsk1eINXW2G1ZIxJEGm98rAbKPw5iaYATSsYUl7hz5dOXMmoQ4LOuicSItT4DLODwgib0aL4VL0raytCFB1k7pLOo0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NVIDIA 近日发布 Nemotron 3.5 Super VL 与 Bolt。Super VL 拥有 120B 总参数、12B 激活参数，支持 1M 上下文，可处理文本、图像、文档和视频，完成理解、推理与工具调用，并输出文本。它适合需要综合长文档和视觉材料的 Agent 任务。

Bolt 提供 74B 总参数、9B 激活参数的配置，并推出 **2bit 压缩的 24GB 版本**，为资源较有限的部署环境提供选择。其最高上下文为 256K，实际可用长度取决于显存和运行配置；24GB 对应特定压缩版本，不能直接视为 BF16 权重的部署需求。

两款模型均采用 OpenMDW 1.1 许可证，支持商业与非商业使用。选型时需要同时考虑上下文长度、精度和推理后端：Super VL 面向多卡环境，Bolt 的压缩版本也需要使用适配的后端。

**上手门槛**

**自行部署**：🔴 极高｜Super VL BF16：官方配置为 4 张 H100 或 2 张 GB200

**自行部署**：🟡 中｜Bolt：可选 24GB 压缩版本｜需适配量化推理后端｜长上下文需要额外内存

Super VL 权重：<https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16>

Bolt 压缩权重：<https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB>

发布说明：<https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/>

**🎬 视频生成**

**★ Kling 4.0**

结合多种参考素材与关键帧，原生生成 3—30 秒的短片和广告视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73fcc41c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZ8lBRUreQfp8lNkv4N9ycl1J30ZHAhNTCGsU2Dlgp3AiaicxNNJVqmDE5nNuiayKD47pooZDy6ricNySOzQrKSLTHcLuW8S4W1YoU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Kling 4.0 现已上线创作界面，并支持通过 MCP 和 CLI 使用，本次更新扩大了模型的可用范围。它支持 3—30 秒原生视频生成，可设置 10 个关键帧，最多使用 15 项参考素材，并结合文本、图像、视频、主体和声音参考组织创作，适合对镜头衔接与叙事连续性有要求的短片和广告。

创作者可以在网页中使用，也可以通过 MCP 或 CLI 将生成流程接入自己的工作流，相关调用需要账号授权并消耗创作额度。Kling 4.0 仍是闭源云服务，**4K、1080p 10bit HDR 及企业开发者 API 尚未开放**，这些能力不属于目前可直接使用的范围。

**上手门槛**

**在线使用**：🟢 低｜登录后使用创作界面｜按创作额度消耗

**开发接入**：🟡 中｜支持 MCP 与 CLI｜需要账号授权｜调用消耗创作额度

在线体验：<https://kling.ai/>

使用指南：<https://kling.ai/quickstart/kling-4-model-user-guide>

MCP 接入文档：<https://kling.ai/app/mcp/guide>

**🎨 图像生成与编辑**

**★ Black Forest Labs FLUX 3 Image Klein**

结合最多 10 张参考图生成和编辑图像，通过边界框引导对象位置。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cb98d8d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFa0v8EuC0Z8Xz8Lx3SMZdjytAIsAu8QYRSpfVWOHTqSReld3NW2rSYgVWYbtPia2DYx6LeLwGBLCbTIdjGDjdWNqGYic3VuB3BjU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Black Forest Labs 近日发布 FLUX 3 Image Klein，支持文生图、图像编辑与最多 10 张参考图输入。边界框可以引导对象的位置，但不等同于硬掩码约束。其图像 Transformer 为 5.6B 参数，完整管线还包含 Qwen3-VL 4B 文本编码器和图像自编码器；Base 版本以 50 步配置面向微调，蒸馏版本以 16 步配置面向生成。

模型已提供在线体验、API 和开放权重。权重采用 **FLUX Kommunity License**，合并关联企业年化营收低于 500 万美元的合资格用户，可按条款商用输出，这不等于任意商业训练授权。自行部署需要考虑整套管线的资源占用，即使量化图像模型，仍需加载其他组件。

**上手门槛**

**在线使用**：🟢 低｜可通过官方网站使用

**开发接入**：🟢 较低｜提供 API｜按图计费

**自行部署**：🟡 中｜需加载图像主干、文本编码器和自编码器｜官方参考管线在 1K 分辨率下峰值显存约 26—31GB（随精度变化）

在线控制台：<https://dashboard.bfl.ai/>

API 文档：<https://docs.bfl.ai/>

蒸馏版模型：<https://huggingface.co/black-forest-labs/flux-3-image-klein>

**★ Krea 3**

使用最多 6 张参考图进行 2K 图像编辑，保持产品、文字和人脸的一致性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8522c52f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaqaFG3u8KianKib4J7Ra1ibEeAogiciaibk4cb2GBicEF1bXtSWLjIucFoQOsAiahoGQIqkxzibyIXBp8llic1ojiagBR0QmBl0p1FBSN6Vc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Krea 近日上线 Krea 3，提供原生 2K 图像编辑和最多 6 张参考图输入。模型侧重在改动场景、风格或构图时保留产品、文字和人脸的一致性，可用于商品素材和人物视觉内容的连续编辑。官方称多数生成可在 8 秒内完成，实际耗时仍会随任务变化。

Krea 3 可通过官网和 API 使用，**模型权重尚未公开**。官方公布的图像价格为 1K 每张 0.03 美元、2K 每张 0.06 美元，便于团队按出图数量估算批量编辑成本。

**上手门槛**

**在线使用**：🟢 低｜登录官网使用｜按额度或付费方案使用

**开发接入**：🟢 较低｜提供 API｜按图计费

在线体验：<https://www.krea.ai/>

API 文档：<https://www.krea.ai/docs/developers/introduction>

**🧭 决策与任务分流**

**★ IBM Granite Switch 4.1**

在同一服务入口组合聊天、决策、安全和语音能力，按需激活任务适配器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=33464c1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZcW1xfvrw2L0VrYEriaiaEee4nlqTO5QRHpb3FDcrLibUFT2KSmEvkmDgBT7uniaHwFAJPDyMMtKVmqroVW70bjOGnTxsY0CR2J7w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

IBM 在春季预览之后，近日公布 Granite Switch 4.1 正式组合，提供 8B 和 30B 两种规模。它让聊天、Decision、Guardian 和语音能力共享底座与缓存，按任务激活相应适配器，便于团队通过同一服务入口处理不同请求。

其中，**Decision 输出选项概率**，可用于请求分流和候选筛选；Guardian 承担安全判断，语音组件支持英语语音识别。底座支持 128K 上下文，权重与代码采用 Apache 2.0 许可证。官方已提供组合好的检查点，也支持按业务需求扩展适配器。

**上手门槛**

**自行部署**：🟡 中｜提供 8B 与 30B 组合检查点｜资源需求需计入底座、适配器与语音编码器

8B 模型：<https://huggingface.co/ibm-granite/granite-switch-4.1-8b>

30B 模型：<https://huggingface.co/ibm-granite/granite-switch-4.1-30b>

发布说明：<https://huggingface.co/blog/ibm-granite/granite-switch-4-1>

**📈 时序预测**

**★ Mistral Timestral**

在 CPU 或 GPU 上进行零样本多变量概率预测，一次预测最多 1024 个时间步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=965c89e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaED5CWiaSicZjLsj6dm6rHY4L9Rv0JAbjL64uDYoXmpdvHhxyUtVPz8WtBAnTN3paN42TsVS6YFuMib8SLTEwx728jL0iawK2Y6c4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Mistral 近日发布 Timestral，提供 5M、28M、123M 和 209M 四种参数规模。模型支持零样本多变量时序预测，可接收最多 32768 个历史时间步，一次预测最多 1024 个未来时间步，并输出 21 个分位数，用于表达预测结果的不确定性。

Timestral 支持过去协变量和已知未来协变量，适合将相关条件纳入需求、传感器或负荷预测。四种规模均可在 CPU 或 GPU 上运行，使用者可以按资源和任务需求选择。项目代码采用 Apache 2.0 许可证，模型权重采用 Modified MIT 许可证。

**上手门槛**

**自行部署**：🟢 低｜可在 CPU 上运行｜提供 5M 至 209M 四种规模

模型权重：<https://huggingface.co/mistralai/Timestral-209M>

项目代码：<https://github.com/mistralai/timestral>

发布说明：<https://mistral.ai/news/timestral/>

**🧪 轻量模型**

**★ PrismML Ternary Bonsai 2：2B / 4B / 9B**

以三值权重压缩推理、视觉和工具模型，新增 2B、4B、9B 本地部署选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69c495cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFa2C8u31mibdQLQqo4LRAdHO2va7AXKw0YLuXtDbqKpibFpB3zHXsI7JWf2grsykIVtaLpSgfsIaeDgbXxEErUibGefCuXBbnq5Ww%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PrismML 近日为 Bonsai 2 家族新增 2B、4B 和 9B 模型，延续此前 27B 版本的三元化路线。这组模型基于 Qwen3.5，将语言模型权重表示为 −1、0、1 三种取值，保留推理、视觉和工具使用能力，为端侧应用提供不同体量的选择。

官方公布三种新增模型的语言权重文件分别为 0.43GB、0.95GB 和 2.00GB，**这些数字并非整机运行内存需求**，不含视觉投影组件和运行缓存。项目提供预编译运行时，部署时仍需选择适配的三元推理版本。权重采用 Apache 2.0 许可证，可下载到本地；CPU、GPU 或手机上的可用性取决于具体版本和运行时支持。

**上手门槛**

**自行部署**：🟢 较低｜支持 CPU、GPU 与 Apple Silicon 路径｜须选用支持 Bonsai 2 的运行时和对应权重格式

模型合集：<https://huggingface.co/collections/prism-ml/bonsai-2-small>

部署文档：<https://docs.prismml.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f888dec9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503881%26idx%3D1%26sn%3D42ee8f86f3aadecee80ca2e1ec8c2c6b)
