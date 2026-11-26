---
title: "Lucebox发布Inkling 2 Mini Fast量化版本，CompilerKV开源长上下文KV缓存压缩方案"
source: "机器之心SOTA模型"
category: "综合"
score: 80
published: "2026-11-26T19:14:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504201&idx=1&sn=e41de2641a10e2a462cd37f522165e0d"
tags: ["Inkling 2 Mini", "CompilerKV", "KV缓存压缩"]
---

# Lucebox发布Inkling 2 Mini Fast量化版本，CompilerKV开源长上下文KV缓存压缩方案

Lucebox发布Inkling 2 Mini 26.4B MoE的量化优化版；CompilerKV用离线校准一次性压缩KV缓存，论文报告在32k输入下该部分KV减少98.44%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504201&idx=1&sn=e41de2641a10e2a462cd37f522165e0d)

## 内容

原创 每日发现最新 2026-11-26 19:14 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54450442&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFbxic0ibaJCaHAwqCjZs4kB2CfhPONyxn9BnbvSicPjk9HBuZawq3qqNfibTAmFN3z1Gg78pshJOJ5EPfVsf6dys3E3icz5rkQC4M00%2F0%3Fwx_fmt%3Djpeg)

模型推理优化版Lucebox Inkling 2 Mini Fast，长上下文缓存优化方法CompilerKV，电商多模态模型腾讯WeMM-Ecom，多模态检索模型腾讯OmniEVIE-4B，物理交互视频生成框架Coda-DaVinci，有声视频生成模型Sand.ai MAGI-2正式版

> 11 月 26 日，今天值得关注的项目覆盖模型推理、电商理解、多模态检索和视觉生成：Lucebox 为循环式 MoE 模型提供优化量化版本，腾讯开放面向电商与证据定位的模型，MAGI-2 正式版将原生有声视频扩展到最长 30 秒。

**⚡ 模型推理**

**★ Lucebox Inkling 2 Mini Fast**

优化 26.4B 循环式 MoE 的本地推理，提供面向 16GB 设备的量化版本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ed75c56d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZPXyYJkwEpvqPVRwaNQ6GQZHq94ic8FcBpSy36m9icktIKrpFRfiaGX3sJcjaXZFwN09ZlIL6WuCgeUnJCqic7Ibb1Jtvw1YNHmWU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Lucebox 于 11 月 23 日发布第三方优化版，基于 Thinking Machines 的 Inkling 2 Mini 26.4B 循环式 MoE，采用 Apache 2.0 许可，提供 Q8 与 IQ4 GGUF 量化。它面向希望在本地运行这一模型的开发者。

项目方在单张 AMD Radeon AI PRO R9700 上启用 DSpark，以相同设置测试 MATH-500、HumanEval 与 MMLU-Pro 的 130 道子集题目：耗时从 667.7 秒降至 332.8 秒，答对数从 109 增至 114。**这不是完整榜单，也不代表所有任务都能提速两倍。**面向 16GB 显卡的版本文件约 14GiB，实际运行还需为缓存等开销预留空间。

**上手门槛**

**自行部署**：🟢 较低｜提供 16GB 设备量化版本｜长上下文仍需额外内存

模型地址：<https://huggingface.co/Lucebox/Inkling-2-Mini-Fast-GGUF>

评测说明：<https://www.lucebox.com/blog/inkling2-mini-lucebox>

**★ CompilerKV**

通过离线校准与一次性 KV 压缩，降低长上下文解码阶段的缓存负担。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c76f6778&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbLKZpFn67kux2kd7gX9kJv263AJstqmCwXQAa1RUhrEOuiatvHRfxgotbctgaIVUShzicr3jOrE0U07poVB2u3AUBsq9n8k19qw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

CompilerKV 先用校准数据编译注意力头权重与风险阈值，再在预填充结束后一次性压缩 KV 缓存。解码时不反复挑选已有缓存子集，新产生的 KV 正常追加，适合探索长上下文推理优化的开发者。

论文在单张 A100 80GB、32k 输入下保留 512 个预填充条目，该部分 KV 减少 98.44%，解码吞吐提升至 2.45 倍；**这些数字不等于总显存节省或端到端加速。**仓库已提供张量压缩 API、编译器与适配器，但未附预编译表，SGLang 和 Qwen3 适配尚未发布，仍需目标模型与真实校准数据。

**上手门槛**

**开发接入**：🟡 中｜需离线生成校准表｜需适配目标模型

接入说明：<https://github.com/Chengzhi-W/CompilerKV#quick-start>

项目地址：<https://github.com/Chengzhi-W/CompilerKV>

**🔎 多模态理解与检索**

**★ 腾讯 WeMM-Ecom**

理解中英文商品内容，为电商搜索、审核和直播场景提供多尺寸视觉语言模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b60af8b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFakcB9S4RWQ6RmkQmkYpaPIvSJCKicd9eiaH01uPl7orPfgG0r4icduwtzibzLDFOLZuDF7vUhe0FakPgBNbHFAy9NwzgGOuj336qA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

微信视觉团队推出 WeMM-Ecom，覆盖商品理解、搜索、内容审核与直播等电商任务。系列包含 0.8B、2B、4B、9B 稠密模型及 35B-A3B MoE，让开发者按任务复杂度与资源条件选择规模。

同一检查点支持思考与非思考模式，可按任务选择回答方式。项目提供 BF16、FP8、GPTQ、GGUF 等格式及通用框架支持，轻量型号适合先验证业务效果，再评估是否切换更大模型。代码与 2B 权重采用 Apache 2.0；**各模型权重的许可仍应以对应文件为准。**35B 版本也不能按其激活参数量估算全部加载内存。

**上手门槛**

**自行部署**：🟢 低｜轻量型号可选 0.8B、2B、4B，提供 GGUF｜该等级针对轻量型号，35B 需另行评估内存

2B 模型地址：<https://huggingface.co/tencent/WeMM-Ecom-2B>

项目地址：<https://github.com/Tencent/WeMM-Ecom>

**★ 腾讯 OmniEVIE-4B**

统一检索文本、图片、文档和视频，并定位答案对应的页面区域或视频片段。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4c32aec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYSs4274noXyiaxLVHkMznZx3joDia6P4G3S8LTtLpEESu2Z4lJKna9LEmeSgYdZefkicjSsJtWia0bLEfeaKs1kEnj15uHZ1iajNA0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯 IMA 与优图团队推出 OmniEVIE-4B，以 4.5B 多模态多向量模型处理文本、图片、文档和视频。它不仅返回相关内容，还可将证据定位到文档页面中的区域或视频片段，便于用户回到原始材料核对。

模型无需外接 OCR 或图片描述生成模块，可把不同类型的资料纳入同一检索流程。它更适合为知识库问答、文档查证和视频搜索寻找依据，而不是直接生成回答。**代码和权重采用 Apache 2.0 许可**，开发者可使用官方实现或 Sentence Transformers 接入；处理批量视频和高分辨率页面时，仍需按资料规模安排资源。

**上手门槛**

**自行部署**：🟢 低｜采用 4.5B 单模型｜批量视频与高分辨率文档需更多资源

模型地址：<https://huggingface.co/tencent/OmniEVIE-4B>

项目地址：<https://github.com/Tencent/OmniEVIE>

**🎬 视频生成**

**★ Coda-DaVinci**

结合三维场景代码、物理模拟与视频生成，探索多镜头状态一致的物理交互视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=119f4e15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZCyvNXjIaoK1bGEtAt6KqG7nlPwBCsKUtEL2N4twpTfIHLzJgpR4XicibWkMiaMeC1tCKwolOc9GmKhD6mSVRbGCfVfMG4ZicaqGQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可灵与南京大学、北京大学等提出 Coda-DaVinci，采用 Code2Video 框架，让 Agent 按任务直接生成视频，或先写三维代理场景代码。框架将物体与环境结构化，对人物粗建模，再结合物理模拟与视频生成。

场景资产持续保存，并通过视觉反馈修正，使后续镜头沿用已有状态，适合多镜头衔接与物体交互。

框架代码已按 Apache 2.0 公开，底层编程、图像和视频模型通过外部 API 接入；**这不是可完全离线运行的视频模型。**本地需在 Linux、NVIDIA GPU 上用 Blender 渲染，视频服务还需符合项目网关协议并支持参考图像和视频。

**上手门槛**

**开发接入**：🟡 中｜需组合编程、图像和视频服务｜本地 NVIDIA GPU 用于 Blender 渲染

项目仓库：<https://github.com/FrankYang-17/Coda/tree/main/Coda-DaVinci>

项目主页：<https://coda-davinci.github.io/>

**★ Sand.ai MAGI-2 正式版**

生成最长 30 秒的 1080p 原生有声视频，并通过媒体参考与时间线控制编辑。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=056c6da5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFaSh5icLN5A91qRicFYsALploV1lxmBwBykZB5qNRsZKaaK4UgMZ5AhIQCHnO03FGltN3rxiaqIUcByKru2SWBSb8djuoYZuCfhUw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Sand.ai 于 11 月 24 日发布 MAGI-2 正式版，总参数量从 Preview 的 114B 扩展至 480B，激活参数量为 28B。模型支持最长 30 秒、1080p、25fps 的原生有声视频生成，为需要较长连续内容的创作者提供新的生成能力。

正式版支持最多 20 个图像、视频和音频参考，并提供时间线控制与视频编辑，可围绕已有角色、场景和声音组织新片段。**模型权重尚未开放**，官方表示后续将发布开源内容与详细技术报告。平台已列出 API 定价，但目前暂不支持充值，使用前需确认账户余额及服务可用状态。

**上手门槛**

模型定价：<https://platform.sand.ai/docs/model-pricing/>

发布说明：<https://sand.ai/blog/magi-2>

**🎨 图像生成**

**★ NVIDIA Nemotron-Labs-Image-30B-A3B**

以自回归方式生成视觉 token，再解码为图像，开放模型权重与推理组件供研究评估。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3dd3f73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZkYSwExjXkLibeFYJrXEeUU71We96ib5iaD5mYYuibVLKcPQDzf1AicmGgxxSeToOiaQRtzCMrfye7acuibWh0B0d0apJL8oudIEBCjs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NVIDIA 发布 Nemotron-Labs-Image-30B-A3B，采用总参数 30B、激活参数 3B 的自回归架构，先生成视觉 token，再通过解码器得到图像，支持 1024×1024 等分辨率。图像模型权重、tokenizer 与推理代码已公开，可用于研究这一路线的生成能力。

开放范围不包括完整 VisualCreation 工具框架与 VisionCode，**使用仅限非商业研究与评估。**部署时需要加载总权重与解码器，不能把 3B 激活参数当作整套模型的资源需求。官方示例采用四卡张量并行，但这只是示例配置，不是已确认的最低硬件要求。

**上手门槛**

**自行部署**：🔴 高｜需加载 30B 总权重及解码器｜官方示例采用四卡张量并行｜仅限非商业研究与评估

模型地址：<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=67d9610f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504201%26idx%3D1%26sn%3De41de2641a10e2a462cd37f522165e0d)
