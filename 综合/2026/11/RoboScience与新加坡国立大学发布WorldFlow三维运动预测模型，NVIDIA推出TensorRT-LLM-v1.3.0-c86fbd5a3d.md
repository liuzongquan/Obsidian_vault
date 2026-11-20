---
title: "RoboScience与新加坡国立大学发布WorldFlow三维运动预测模型，NVIDIA推出TensorRT-LLM v1.3.0"
source: "机器之心SOTA模型"
category: "综合"
score: 78
published: "2026-11-20T18:35:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504155&idx=1&sn=b81ce41e3dc9b96e06a27da3f6cffc68"
tags: ["WorldFlow", "TensorRT-LLM", "Hermes Agent"]
---

# RoboScience与新加坡国立大学发布WorldFlow三维运动预测模型，NVIDIA推出TensorRT-LLM v1.3.0

机器之心汇总：WorldFlow三维运动预测模型、TensorRT-LLM v1.3.0、Hermes Agent v0.23.3等更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504155&idx=1&sn=b81ce41e3dc9b96e06a27da3f6cffc68)

## 内容

原创 每日发现最新 2026-11-20 18:35 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ff94cfb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFZiaoDkOumRo6jK26D2hbhMgPuZ3FOE8ibb0TMnKhajqyXEyaxNECzFDE6gPGznZrAlau3jB63g0OBv4wLJmGvS0BZyrqG0gCRgU%2F0%3Fwx_fmt%3Djpeg)

三维运动预测模型WorldFlow，模型部署框架TensorRT-LLM v1.3.0，多机模型服务工具Superfluid，Agent执行框架Hermes Agent v0.23.3，轻量稀疏语言模型Aurora2-400M-A20M。

> 11 月 20 日，今天关注的近期项目覆盖三维运动预测、模型部署、Agent 工具调用和轻量语言模型：WorldFlow 联合预测视频与物体三维运动，TensorRT-LLM v1.3.0 扩展模型与服务接口支持，Hermes Agent v0.23.3 改善长工具调用中的缓存与上下文管理。

**🤖 三维运动预测**

**★ WorldFlow**

结合单张图像、文本与三维查询点，预测未来视频和物体三维运动，为机器人规划提供参考。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c847063a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFY6N101ZOVk9saic41YTkqEwwxb7GyNeaTyVlL9hN3aP6k2M3nKxxibLvNg7cveqMEWttAthswia5ia1NYSN1CMDd4rwJaBun6aDGQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

RoboScience 与新加坡国立大学的 WorldFlow 于 10 月 29 日公开研究。它接收单张 RGB 图像、文本指令和三维查询点，联合预测视频与三维运动，让视觉变化和空间轨迹在同一任务中对应起来。输出的物体轨迹可供后续规划与控制模块使用，仍需另行转换为机器人可执行的动作。

官方介绍的训练集包含 144 万个物体样本，WorldFlowBench 包含 1,678 个样本。在 SpatialCog 上，官方报告平均位移误差（ADE）为 0.060 米，比最佳外部学习基线低 54.2%。目前项目页和仓库仅提供研究介绍与视觉素材，模型实现、权重及训练数据尚未发布，许可证也待公布。

**上手门槛**

研究主页：<https://worldflow-rbs.github.io/>

项目仓库：<https://github.com/roboscience-ai/worldflow>

**🛠️ 模型部署**

**★ TensorRT-LLM v1.3.0**

在 NVIDIA GPU 上部署大模型，新增模型、图像视频服务与 Anthropic Messages API 支持。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cf6239d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbl0eqaGwh995SBHFZwibRepxZv6vf860DDmlBclSOfT70gib0lJDkxhS7RibWVhv8IJjRIG8zxwanc2WuJyUJCju3DOPQhMNIJNk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NVIDIA TensorRT-LLM v1.3.0 新增 Rubin 预览支持，并扩展至 DeepSeek-V4、Kimi K3 等模型。服务侧加入 VisualGen 图像与视频服务，以及 Anthropic Messages API，为使用不同模型和客户端的部署团队提供更多接入方式。

这一版本同时移除了旧 TensorRT 后端，PyTorch 成为唯一后端。已有服务升级前需要检查后端配置与迁移要求，不能直接沿用旧后端方案。实际部署所需 GPU 和资源仍随模型规模及服务配置变化，新增硬件支持也不代表所有模型具有相同的运行条件。

**上手门槛**

**自行部署**：🔴 高｜需 NVIDIA GPU｜硬件需求随模型与服务配置变化

项目仓库：<https://github.com/NVIDIA/TensorRT-LLM>

版本说明：<https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0>

**★ Superfluid**

统一多台机器上的模型运行时，通过兼容接口对外提供模型服务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2ceea4da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbicnuOoV13aPibaENOicficlXp2J9Z1N2MbbBb9o6qEYwNfy2FTYsYggwn4BzFEk93xFRR21pczper4vyoMQ68yPo8YluIjuRNciaA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Superfluid 将多台机器上的 llama.cpp、MLX 和 baseRT 运行时纳入统一服务，并提供 OpenAI、Anthropic 和 Ollama 兼容接口。11 月 20 日的官方文章介绍了这种多机器部署方式，适合需要把已有设备接入统一模型服务的开发者。

这里的多机器能力侧重统一管理与服务入口，不应直接理解为把任意单个模型自动切分到多台设备。部署时仍需配置各机器的运行时，并按实际模型选择硬件。主仓库采用 Apache 2.0 许可证，baseRT 则使用独立许可，采用该运行时时需要单独查看其条款。

**上手门槛**

**自行部署**：🟡 中｜需配置多台机器的模型运行时｜硬件需求由所选模型决定

项目仓库：<https://github.com/basecompute/superfluid>

部署介绍：<https://huggingface.co/blog/basecompute/superfluid-fleet>

**🧠 Agent 执行**

**★ Hermes Agent v0.23.3**

改善长工具调用时的提示缓存与上下文裁减，并简化首次配置流程。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88a87904&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbbaKurIqic696ov77mxWs3aXbj8tbRVZdMtSTcG2nMe7bicbModibBBToia2x1fWDUx6QzGoIJ6s9xaZHMldas4vpKRtXia0icWwGFE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

NousResearch 于 11 月 19 日发布 Hermes Agent v0.23.3，重点调整长工具调用过程中的提示缓存维护和上下文管理。版本支持压缩归档被丢弃的工具结果，并默认启用主动裁减，帮助持续执行任务的 Agent 管理不断积累的工具输出。

首次配置流程也被简化为一次提问。现有用户可通过 CLI 或 Docker 路径升级，通过安装包安装的桌面端需等待下一次打包，Microsoft Store 版本则通过商店更新。Hermes Agent 支持接入云端及本地模型，使用时可根据任务需求选择模型来源。

**上手门槛**

**开发接入**：🟢 较低｜通过官方 CLI 使用｜支持接入云端及本地模型

项目仓库：<https://github.com/NousResearch/hermes-agent>

版本说明：<https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.3>

**🧪 轻量语言模型**

**★ Aurora2-400M-A20M**

以约 4 亿总参数、约 1,900 万激活参数运行稀疏语言模型，面向预训练与模型研究。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=67883136&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFapDueChdytODnhQ9rmZicmzCZ8hdm4icGtRgJXOCyB1jibGf1oicGicibLODOfiahMyrhs0VLoIcjjPODgTIVk8gWyJrEw3TJ9ic5PVia8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AuroraAI Research 的 Aurora2-400M-A20M 采用混合专家结构，包含 32 个路由专家和 1 个共享专家，总参数约 4 亿，每次计算激活约 1,900 万参数。项目方报告，该模型在单张 GPU 上完成了 1,000 亿 token 的预训练，为研究小型稀疏模型提供了一个可加载的基础模型。

项目提供 FP32、BF16、FP16 权重及自定义 Transformers 实现。模型以英语为主，上下文长度为 2,048 token，未经过监督微调或人类反馈强化学习，因此更适合预训练评估与后续训练实验，不能直接按成熟聊天助手的表现来期待。官方加载代码推荐使用支持 BF16 的 CUDA GPU。

**上手门槛**

**自行部署**：🟢 较低｜提供小型模型权重和官方加载代码｜推荐支持 BF16 的 CUDA GPU

模型地址：<https://huggingface.co/AuroraAI-Research/Aurora2-400M-A20M>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4d1bd5c1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504155%26idx%3D1%26sn%3Db81ce41e3dc9b96e06a27da3f6cffc68)
