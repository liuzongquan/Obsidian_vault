---
title: "Meta 发布开放权重模型 Muse Spark Open：免费下载能商用，本地跑要两台 512GB 内存的 Mac Studio\n\nMeta 10 月 15 日发布 Muse Spark Open，..."
source: "宝玉(@dotey)"
category: "综合"
score: 82
published: "2026-10-16T01:39:10+08:00"
link: "https://x.com/dotey/status/2110787582808441277"
tags: ["Muse Spark Open", "Muse 许可证", "本地部署"]
---

# Meta 发布开放权重模型 Muse Spark Open：免费下载能商用，本地跑要两台 512GB 内存的 Mac Studio

Meta 10 月 15 日发布 Muse Spark Open，...

宝玉长文详解 Muse Spark Open 的 816B MoE 规格、免费商用许可条款、本地运行硬件门槛及与 GLM 5.3、Kimi K3 的基准对比。

[阅读原文](https://x.com/dotey/status/2110787582808441277)

## 内容

Meta 发布开放权重模型 Muse Spark Open：免费下载能商用，本地跑要两台 512GB 内存的 Mac Studio  
  
Meta 10 月 15 日发布 Muse Spark Open，模型权重可以直接下载，按 Muse Model License 免费使用，商用也行。Meta 称它是“迄今最强的美国开放权重模型”。  
  
Muse 系列推出以来，主力模型 Muse Spark 和三天前发布的 Muse Wonder 都只能通过 Meta 的产品和 API 用，开放权重的只有小模型 Muse Glimmer。这是 Meta 第一次放出大尺寸 Muse 模型的权重。  
  
模型总共 8160 亿参数，处理每个 Token 只动用其中 420 亿，这种结构叫混合专家（MoE），算得快，但整个模型还是要全部装进内存。上下文 100 万 Token，能读文字、图片、视频和音频，输出文字，主打写代码和让 AI 长时间自己干活。  
  
【能不能下载，能不能商用】  
  
能下载。Hugging Face、亚马逊 SageMaker、Google Cloud Model Garden 和微软 Foundry 都提供权重。Hugging Face 上要先登录填申请表，写真实姓名、出生日期和完整机构名称，提交后不能改。  
  
能商用。许可证允许使用、修改、微调、蒸馏（用它的输出训练别的模型）、再分发和出售，不收费。条件有三条。  
  
第一，用了它的产品要在界面、文档、网站或设置菜单里显著标出“Built with Muse Spark Open”。  
  
第二，遵守附带的使用政策：不能用于军事、武器、关键基础设施等高风险用途，不能在没有执业资格时提供金融、法律、医疗专业服务，也不面向 18 岁以下用户。  
  
第三，卖模型接口的大公司要单独签协议。具体是：你把它或基于它改的模型通过 API 之类的方式卖给别人调用，而你的公司连同关联公司过去 12 个月总营收超过 2000 万美元，就要先通知 Meta、另签协议。算的是公司总营收，不只是这项业务的收入。  
  
把它嵌进自己的 App 做功能、公司内部用、做研究，都不受第三条限制，公司多大都一样。Llama 当年的许可证门槛是月活 7 亿用户，这次换成了针对模型接口生意的营收门槛。  
  
【普通电脑能不能跑】  
  
跑不了。模型卡写的要求是：压缩到英伟达 4 位精度格式 NVFP4 的版本至少要 700GB 显存，原始 BF16 版本要 2TB。  
  
Meta 说它针对两台 M5 Ultra Mac Studio 做了优化：每台最多 512GB 统一内存，两台连起来凑出 1TB，用苹果的 MLX 框架运行。官方没写在 Mac 上跑的是哪个压缩版本，也没给速度。  
  
有服务器的开发者，SGLang、vLLM、TensorRT-LLM、llama.cpp 等主流推理框架都能跑，也可以用 PyTorch 和 TorchTitan 微调。  
  
没有这种硬件，就调 API：Baseten、Fireworks AI、Groq、Modal、Nebius、OpenRouter、Together AI 提供接口，价格由各平台定，Meta 没公布。  
  
【和其他模型比怎么样】  
  
Meta 只拿它和开放权重模型比：美国的 Inkling（前 OpenAI CTO Mira Murati 创办的 Thinking Machines 出品）和英伟达 Nemotron 3 Ultra，法国的 Mistral Large 4，中国的通义千问 Qwen3.8、智谱 GLM 5.3、月之暗面 Kimi K3。以下成绩都来自 Meta 的模型卡。  
  
第三方机构 Artificial Analysis 的综合智能指数，Muse Spark Open 39 分，Inkling 26，Nemotron 3 Ultra 23，“美国最强”说的是这一层。放到全部开放权重模型里，它低于 GLM 5.3 的 45 和 Kimi K3 的 44，和 Qwen3.8 的 40 接近。Artificial Analysis 开源榜目前排第一的是小米 MiMo-V2.6-Pro，46 分，Meta 的对比表里没有它。  
  
单项领先的是调用工具和难题推理：测模型通过 MCP 协议调外部工具完成任务的 MCP-Atlas，89.2 分，对手最高 84.5；不借助工具做“人类最后的考试”（HLE，一套极难的跨学科考题），26.1 分，对手最高 22.2。  
  
写代码偏弱：命令行任务 Terminal-Bench 76.4 分，Kimi K3 85.0、GLM 5.3 83.9；软件工程任务 DeepSWE 60 分，Kimi K3 68、GLM 5.3 67。  
  
最突出的是防越狱。StrongREJECT 测的是模型被人诱导时会不会输出有害内容，分数越低越安全，它是 0.5 分，其他模型都在 60 分以上。Meta 说开放权重版额外做了安全训练。  
  
和自家闭源模型比，Meta 三天前引用的 Artificial Analysis 数据里，Muse Wonder 52 分，Muse Wonder Full 56 分，Muse Spark Open 低一截。  
  
原文：[x.com/AIatMeta/statu…](https://x.com/AIatMeta/status/2110779754274292212)  
官方博客：[research.meta.ai/blog/muse-spar…](https://research.meta.ai/blog/muse-spark-open)  
模型卡：[huggingface.co/meta-models/Mu…](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B)

![AI at Meta](https://pbs.twimg.com/profile_images/2102933421458665472/o_KTIjw3_normal.png)

AI at Meta@AIatMeta

Today we’re releasing Muse Spark Open, the most capable US open-weight model to date.  
  
Built for coding and agentic work, it excels at long-horizon tasks, complex software engineering, and multi-step reasoning.  
  
Key Model Specs:  
→ 816B total / 42B active parameters  
→ 1M token context window  
→ Natively multimodal across text, image, video, audio

![Tweet Image](https://pbs.twimg.com/media/HUr8TsmbIAAT-m3.jpg)![Tweet Image](https://pbs.twimg.com/media/HUr8VZAbcAAF9yn.jpg)

[🔗 View Quoted Tweet](https://x.com/AIatMeta/status/2110779754274292212)

💬9🔄1❤️5👀2044📊7
