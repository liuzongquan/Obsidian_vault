---
title: "亚马逊发布开放权重模型 Amazon Ergo：1.1 万亿 MoE、每 token 激活 55B，面向软件工程和企业智能体，Bedrock 全球跨区标价输入 1 美元、输出 3 美元\n\n# 架构、价..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 82
published: "2026-12-02T09:48:24+08:00"
link: "https://x.com/shao__meng/status/2127942932103942285"
tags: ["Amazon Ergo", "1.1万亿MoE", "Trainium3"]
---

# 亚马逊发布开放权重模型 Amazon Ergo：1.1 万亿 MoE、每 token 激活 55B，面向软件工程和企业智能体，Bedrock 全球跨区标价输入 1 美元、输出 3 美元

# 架构、价...

亚马逊开放权重模型 Ergo 细节：1.1 万亿 MoE、激活 55B，Turbo 每秒 2200 token。

[阅读原文](https://x.com/shao__meng/status/2127942932103942285)

## 内容

亚马逊发布开放权重模型 Amazon Ergo：1.1 万亿 MoE、每 token 激活 55B，面向软件工程和企业智能体，Bedrock 全球跨区标价输入 1 美元、输出 3 美元  
  
# 架构、价格和能跑在哪里  
  
Ergo 是 MoE Transformer：总参数 1.1 万亿，每个 token 只激活 550 亿。每一层有 256 个路由专家（每个 token 激活 8 个），外加 1 个共享专家。上下文窗口为 1M token，最大输出 128K token，只接受文本。官方称，训练基础设施在 11 个月内从零搭建，预训练在 AWS 大型 GPU 集群上完成，后训练使用包括 Trainium 在内的混合加速器，有效产出率达到 96%。  
  
在 Bedrock 上，官方标价是每百万 token 输入 1 美元、缓存输入 0.03 美元、输出 3 美元。这组数字是全球跨区推理的按需价，缓存写入 1.25 美元（TTL 30 分钟）；美国跨区推理则是输入 1.10 美元、缓存读取 0.033 美元、输出 3.30 美元、缓存写入 1.375 美元。标准模式由 Trainium3 提供服务，官方称输出速度超过每秒 400 个 token。Turbo 模式跑在 Trainium3SR 上，也就是把 Trainium3 和一枚专做解码的 SRAM 芯片搭配使用，输出速度可达每秒 2200 个 token，大约是标准速度的近 5 倍；该模式目前仅限有限预览，定价尚未公布。Bezos 还提到，Trainium4 正按计划推进，目标是达到 Trainium3 约 10 倍的算力、5 倍的内存带宽和 2 倍的内存容量，目前仍是路线图。  
  
Bedrock 上的 Ergo 只提供跨区推理，不支持单区域推理。官方称实行零数据留存，并运行在 AWS Nitro 之上、号称零操作员访问；新功能说明补了一句，这些保护须受自动滥用检测约束。权重可从 Hugging Face 下载，SGLang 与 vLLM 从首日起提供支持，也可在 SageMaker AI 上微调，并配合 Claude Code、Codex、OpenCode 和 Kiro 使用。  
  
# 基准要分开看独立榜和官方自测  
  
官方的核心判断是：在他们报告的七项编程基准上，Ergo 在美国开放权重模型中全部第一；在所比较的全部开放权重模型中，七项里有四项第一，其余三项第二。带 † 的分数来自独立运行的公开榜，未标注的是官方自己的评测。七项分别是公开的 DeepSWE、FrontierSWE v2、Terminal-Bench 4.0、ProgramBench，以及内部 FMR-Bench 的 AI SWE、Ultra Long Horizon 和 Code Quality。  
  
在内部保留集 AI SWE 上，Ergo 得到 65.4，高于 Kimi K3.1 Pro 的 58.6，也超过上一代闭源模型 GPT-5.5 的 55.3 和 Opus 4.8 的 40.8，但明显落后于当前闭源的 Opus 5.5（85.3）和 GPT-6 Astra（80.8）。官方还给出这项任务的耗时和费用：Ergo 平均每项任务 14.3 分钟、1.41 美元，相比 Kimi 的 21.7 分钟、1.58 美元，大约快一半、费用低约一成。FrontierSWE v2 上，Ergo 的 31.5 是所比较开放权重模型中的最高分。短板同样清楚：DeepSWE 上 Ergo 为 74.2，低于 Kimi 的 77.9；Terminal-Bench 4.0 上为 46.2，与 Kimi 的 63.3 差距更大。  
  
科学与专业工作上，差距更明显。Terminal-Bench Science 0.1 中，Ergo 为 21.3，开放权重里低于 Kimi 的 35.7，和 GPT-6 Astra 的 67.9、Opus 5.5 的 61.2 相差更远。独立榜 AutomationBench-AA 上，Ergo 为 70.0，次于 Kimi 的 73.3。GDPval-AA 1.0 上，Ergo 为 86.2，在所比较的开放权重模型中并不靠前，Kimi 为 89.0，Inkling 2 Small 为 88.4。模型卡也写明：首次尝试的准确率仍落后最强闭源模型，长程智能体工作建议让它自行测试并校验改动；这一版更聚焦编程与智能体，通用知识和科学推理上的相对成绩会更低。  
  
# 可以商用，但不是无条件开放  
  
权重按 Amazon Ergo Open-Weights License 提供，免费。只要遵守随附的可接受使用政策（AUP），并在副本中保留许可文本，就可以运行、微调、修改、再分发，也可以做进商业产品。有两条更实际的限制。  
  
1. 如果把模型作为「模型即服务」向第三方提供推理或微调，且许可方及其关联公司在任意连续 12 个月内总收入超过 2,000 万美元，须先与亚马逊另行签订书面协议。内部使用、研究，或把模型作为自有产品功能的组成部分，不受这一条约束。  
  
2. 不得利用 Ergo 反向工程或还原其训练数据。AUP 还禁止违法欺诈、蓄意虚假信息、侵害隐私、网络攻击等用途，并写明该模型不面向 18 岁以下用户，也不是为欧盟《人工智能法案》第 6 条所定义的高风险用途而设计或验证的。自托管时，运行时防护由使用者自行负责。

![Tweet Image](https://pbs.twimg.com/media/HYf4zjdakAIhgCu.jpg)

![Jeff Bezos](https://pbs.twimg.com/profile_images/1591558315254890500/ETIHb4Nl_normal.jpg)

Jeff Bezos@JeffBezos

Ergo is a new open model from Amazon. 1.1 trillion parameter mixture-of-experts model, 55 billion active parameters per token.  
  
Fine-tune it, modify it, and build it into your commercial products. Run it on your hardware or on Bedrock. (1 of 4)

[🔗 View Quoted Tweet](https://x.com/JeffBezos/status/2127828099622695164)

💬10🔄0❤️7👀1265📊9
