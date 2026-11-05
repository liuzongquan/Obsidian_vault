---
title: "Kimi K3.1 Pro 正式开源，2.8万亿旗舰用上 DeepSeek Sparse Attention"
source: "AINLP"
category: "人工智能"
score: 85
published: "2026-11-05T11:21:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456418&idx=1&sn=852a78c85e98da09e9c910f447f42226"
tags: ["Kimi K3.1 Pro", "2.8万亿参数", "稀疏注意力"]
---

# Kimi K3.1 Pro 正式开源，2.8万亿旗舰用上 DeepSeek Sparse Attention

月之暗面开源Kimi K3.1 Pro完整权重，激活约1040亿，长程编码评测升至61.2%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650456418&idx=1&sn=852a78c85e98da09e9c910f447f42226)

## 内容

原创 NLPer 2026-11-05 11:21 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7c818a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvn9ICBw71lBu22zhicibybLRxYWiaiaM9ozPOPldkCzxBvdetmU1hlrOpCOXqxAlKdDx9TibquKicp7iaANtELNo1SOSXIOPP0gtPHVR8%2F0%3Fwx_fmt%3Djpeg)

后训练大幅增加

今天凌晨，月之暗面放出了 **Kimi K3.1 Pro 的完整模型权重**，vLLM 同步提供 Day-0 支持。此前已经在 Kimi、Kimi Code 和 API 里用上的这款旗舰，现在可以下载到自己的基础设施上运行了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c700cddc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlqG7uJHGHXibR0273ZRXibJgu8ttRYubRoIDMQnIFjcNDlR5icelqvzCMaQMCPbg9NmJrocDWXtianBavicZ2xrzpoyMbuPSwmLtks%2F640%3Ffrom%3Dappmsg)

总参数仍是 **2.8 万亿，每次激活约 1040 亿，支持 100 万 token 上下文**。乍一看，和 K3 没什么区别。

但把两代模型卡放在一起，能看到一个很实在的变化：K3.1 Pro 保留了 K3 的混合架构，同时给其中 24 层注意力加上了稀疏索引。能力提升来自更大规模的后训练，长上下文的运行方式也跟着变了。

## 先把长任务做扎实

K3.1 Pro 从 K3 继续后训练，月之暗面这次大幅增加了后训练计算量，在数百个下游领域上进行大规模联合强化学习。配套调整包括训练框架、长上下文推理、沙箱、任务调度，以及环境质量检查。

在月之暗面的长程编码评测 Kimi Code Bench 3.0 Long-horizon 中，成绩从 K3 的 **55.95% 提升到 61.2%**。金融建模从 **50.4 提升到 57.6**，金融研究从 **58.8 提升到 70.4**。

![月之暗面的 K3 与 K3.1 Pro 内部金融评测](https://wechat2rss.bestblogs.dev/img-proxy/?k=64c3226e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkiamcjNuzjFembibkfdgLzIDTYRFdFBJCJOUFiaTWAHHQ6p3TaS8Eywd8VIn8qrmklctWrdWJ6C2dH1UrdctGSfrdtmT5iaGYdlp8%2F640%3Ffrom%3Dappmsg)

月之暗面的 K3 与 K3.1 Pro 内部金融评测

这类能力可以看一个具体任务。

月之暗面曾让 K3.1 Pro 基于开源人体解剖模型 human-atlas，搭建人体行走动力学模拟器，连同训练和评估流水线一起完成。模型需要处理包含软骨在内的 296 个骨骼组件和 402 个肌肉组件。

一开始，模拟人体走不了几步就倒。经过 167 次任务、420 次独立评审，控制器最终能交替迈步，连续行走 **11.2 秒**。

中间有个挺有意思的转折：怎么调奖励都改善不了手臂动作。K3.1 Pro 转而探测模拟器的动力学，找出了肩部肌肉力臂计算里的 **36 处错误**，修正后再训练。

事实准确性也做了专项改进。在故意挑选易出错问题的内部 Kimi Hallu Bench Hard 压力测试中，开启工具后的事实断言错误率从 K3 的 **23.4% 降到 8.3%**。这是特定压力测试的结果。

外部的 Agent Arena 也给出了一组观察。按 Arena 最新公告，基于社区 **1.75 万多次真实长时程会话**，K3.1 Pro Max 位列其开放模型第一、总榜第 13，Work、Code、Chat 三类中均居开放模型第一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b1956df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmREXibGUvDdNoZ4J2bl1OlouWIq61TibdpMaV1BR5Al23Ar6dmqxP5q69QU5pnKX8rKL9vlWq5V8eicqC5MBpJpM55jMia2HHmzlQ%2F640%3Ffrom%3Dappmsg)

## 注意力开始挑重点

真正值得拆开的技术变化，是这张对照表。

| 项目 | Kimi K3 | Kimi K3.1 Pro |
| --- | --- | --- |
| 总参数与激活参数 | 2.8T / 104B | 2.8T / 104B |
| 层数 | 93 | 93 |
| 线性注意力部分 | 69 层 KDA | 69 层 KDA |
| 其余注意力层 | 24 层 Gated MLA | 24 层 Gated DSA |
| 稀疏索引 | 无 | 每次选择最多 2048 个 token |
| 上下文窗口 | 1M token | 1M token |

两代模型都保留了 69 层 **Kimi Delta Attention（KDA）**。这部分用固定大小的循环状态处理历史信息；其余 24 层负责从缓存的 token 表示中读取更细的信息。

K3 在这 24 层使用 Gated MLA。K3.1 Pro 则在 MLA 旁边增加了 **DeepSeek Sparse Attention（DSA）索引器**。

每次生成时，索引器先用 32 个轻量索引头给历史 token 打分，选出最相关的 **2048 个**。随后，注意力只读取这些位置的完整潜在表示，并在选中的 token 上进行精确计算。

历史仍然要扫描，但扫描的是更小的索引键。以 vLLM 的 FP8 配置为例，索引键连同缩放信息是每 token **132 字节**，完整 MLA 潜在表示则是 **576 字节**。

在很长的上下文中，这种做法让单层解码需要读取的数据，降到稠密 MLA 的约 **23%**。Agent 对着一大份代码库反复改文件、跑工具，后续每一步都要重新利用历史，这部分带宽就很值钱。

## 百万上下文得跑得动

vLLM 的首日支持，做到了这一层下面。

K3.1 Pro 同时要存 MLA 潜在表示、DSA 索引键和 KDA 状态，三者大小不一。vLLM 把它们放进按块组织的连续缓存，不再为了统一页面大小而大量填充空位；预填充和解码分开部署时，也能按整块传输。

索引本身也占显存。同样使用 FP8 时，K3.1 Pro 的每 token 缓存会比 K3 更大。vLLM 因此支持进一步量化：潜在表示用 NVFP4，索引键可选 MXFP4，再用 **Decode Context Parallelism（DCP）**，把历史 token 的缓存分到多张卡上。

在 vLLM 的 **8 张 GB300** 测试中，TP8 加 FP8 缓存大约能同时容纳 3 份完整的百万 token 上下文；叠加低精度缓存和 DCP8 后，约能容纳 **36 份**。这个数字说的是缓存容量。

处理长输入时，也有一处很直观的优化。原来的按注意力头分工，会让多张卡重复做索引计算。vLLM 改成按 token 分工，让每张卡处理自己那部分查询。

同样是 **8 张 GB300、TP8、真实权重、单请求**，34 万 token 输入的首 token 等待时间，从 **15.89 秒缩短到 9.42 秒**。

接着是生成速度。Inferact 同时开放了 K3.1 Pro 专用的 **DSpark 推测解码预览模型**：小模型先提出一批候选 token，再由主模型验证。在 GSM8K、temperature 1.0、top-p 0.95 的测试中，8 张 GB300、TP8、单请求、7 个草稿 token 的配置，获得了约 **3 倍解码加速**。

## 首日也能接着训练

这次 Day-0 还有一个面向训练团队的增量：**zero-mismatch RL**。

vLLM 负责生成 rollout，Megatron 负责训练，verl 把流程接起来。团队让两端在同一批 token 上计算出的 log-prob 逐比特一致，减少训练和生成实现不一致带来的偏差。

他们在完整模型上进行了一次 100 步 LoRA 强化学习实验，覆盖注意力投影和全部 896 个路由专家。整个过程中，rollout 与训练端之间的 KL 始终为 0，AIME mean@8 从 **0.451 升到 0.664**。

团队还在优化这条训练路径的性能，相关工作可以从文末的 **Zero-mismatch RL** 项目继续看。

## 从哪里跑起来

权重在 Hugging Face 的 `moonshotai/Kimi-K3.1-Pro`。除 vLLM 外，模型卡也列出了 SGLang 和 TokenSpeed 的部署入口。

vLLM 的首日适配覆盖 NVIDIA、AMD、Google TPU，以及通过插件接入的阿里平头哥真武 PPU。具体配置按硬件选择：例如部署配方中，MXFP4 权重可用 TP8，在一个 B300 节点或一个 MI355X 节点上运行。

公开权重使用 **Kimi K3.1-Pro 自定义许可证**，对部分模型服务商业用途等情形设有条件，商用部署前需要查看仓库 LICENSE。

接入自己的 Agent 时，还有一件事别漏掉：多轮对话和工具调用，要把模型返回的完整 assistant 消息传回历史，包括 **`reasoning_content` 和 `tool_calls`**。模型卡专门给了示例，只传最终答案会丢掉后续推理需要的内容。

## 参考链接

* Kimi 开放权重：<https://x.com/Kimi_Moonshot/status/2118010528123773297>
* K3.1 Pro 模型卡与权重：<https://huggingface.co/moonshotai/Kimi-K3.1-Pro>
* K3 模型卡：<https://huggingface.co/moonshotai/Kimi-K3>
* K3.1 Pro 技术介绍：<https://www.kimi.ai/blog/kimi-k3-1-pro>
* vLLM Day-0 技术文章：<https://vllm.ai/blog/2026-11-04-kimi-k31-pro>
* vLLM 部署配方：<https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro>
* Zero-mismatch RL：<https://github.com/Inferact/zero-mismatch-rl>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=80c4c5af&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650456418%26idx%3D1%26sn%3D852a78c85e98da09e9c910f447f42226)
