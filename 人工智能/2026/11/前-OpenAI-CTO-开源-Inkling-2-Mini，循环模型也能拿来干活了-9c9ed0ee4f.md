---
title: "前 OpenAI CTO 开源 Inkling 2 Mini，循环模型也能拿来干活了"
source: "AINLP"
category: "人工智能"
score: 86
published: "2026-11-23T13:14:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457504&idx=1&sn=4ef9019cd406bb4dc750db443f0ebf29"
tags: ["Inkling 2 Mini", "循环Transformer", "本地部署"]
---

# 前 OpenAI CTO 开源 Inkling 2 Mini，循环模型也能拿来干活了

Mira Murati的Thinking Machines Lab开源26.4B参数循环Transformer模型Inkling 2 Mini，支持32GB内存Mac本地运行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457504&idx=1&sn=4ef9019cd406bb4dc750db443f0ebf29)

## 内容

原创 NLPer 2026-11-23 13:14 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a60279e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvmkeVPmBFf82iaQkKGicYNNRP0VOVCicPMj0VKGiaXhsSCqic1BsQY1F13aPqADIElHX8EFlmZaZKRQD5IPfVN4s7VH7rqsqXFHaMO4%2F0%3Fwx_fmt%3Djpeg)

本地部署可用

**前 OpenAI CTO Mira Murati 创办的 Thinking Machines Lab，开源了自己的第一款循环 Transformer 模型：Inkling 2 Mini。**

Mini 有 26.4B 总参数，能读图、写代码、搜索和调用工具，原生低精度权重约 20GB，官方支持在至少 32GB 内存的 Mac 上本地运行。

Thingking Machines 发布的时候还开了句玩笑：有人嫌 594B 参数的 Inkling 2 Small 太大了，我们听到了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e5a12b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnLicDXuiatWomXoD8gATlMVls76U8QRKiavonNDicqIf0iaphpVK4icxRtNEVL3d9qSTlRq61x0Ee4shrSV1pxwcvtP3ZGVH0WweNuA%2F640%3Ffrom%3Dappmsg)

## Mira Murati 的新公司

Mira Murati 曾任 OpenAI CTO，负责研究、产品和安全工作；2023 年 OpenAI 管理层风波期间，还短暂出任过临时 CEO。离开 OpenAI 后，她创办了 Thinking Machines Lab，希望让 AI 更容易理解，也更容易按使用者的需求定制。

公司先推出的产品叫 **Tinker**。2025 年 10 月发布时，它提供了一套模型微调 API：研究者控制数据和训练算法，平台处理 GPU 调度、分布式训练和故障恢复，支持监督微调与强化学习。

今年 7 月，Thinking Machines 发布了从头训练的首代 Inkling，975B 总参数、41B 激活参数，并开放权重。11 月初，第二代的 Inkling 2 Small 登场，总参数仍有 594B。到了 Mini，这个模型家族终于能放进个人电脑。

它背后的算力投入并不小。今年 3 月，Thinking Machines 与英伟达宣布多年合作，计划部署至少 1GW 的 Vera Rubin 系统，目标从 2027 年开始落地，用于模型训练和定制化 AI 平台。

![2026年3月合作公告中的黄仁勋与Mira Murati](https://wechat2rss.bestblogs.dev/img-proxy/?k=86a1f836&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvmm3SrjasOoyibvj4S3vWbYnkv2Z26X3515lNIppiagh6vocDSEgn7jxibKSWaEMqQNBnLwy2ic6G72P994KjUh36mxQm11EkO2xrM%2F640%3Ffrom%3Dappmsg)

2026年3月合作公告中的黄仁勋与Mira Murati

## 同一组层跑三遍

普通 Transformer 生成一个 token 时，会依次经过一整叠网络层。推理模型还可以继续输出思维链，把中间步骤写出来，再接着往下算。

Inkling 2 Mini 增加的是网络内部的计算深度。它有 24 层，分成四块，每块六层：

* 第 1—6 层处理输入，只运行一次。
* 第 7—18 层构成中间的两块，重复运行三遍。
* 第 19—24 层处理最后的结果，也只运行一次。

每个 token 要经过 **6 + 12 × 3 + 6 = 48 次层计算**，实际存下来的仍是 24 层权重。三遍循环都在这个 token 输出之前完成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fffb4455&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvm4WzpkTjTZsXyjaOvDxTtHjaaWic2Fxib14ZTeTx33Ec9sHDVAT16tv6oQXmn9np0Fd6gmaTzhSqW7HO9yneAekeWmViavVVhcnE%2F640%3Ffrom%3Dappmsg)

团队也试过把循环放到最后 12 层，但在 28 项评估中，有 27 项是循环中间层更好。他们的理解是，中间层更适合承担抽象推理，开头和结尾则更多负责输入输出与内部表示之间的转换。

循环也要付计算成本。Mini 单遍激活约 **3.4B** 参数，中间层重复两次，每次又增加约 1B 的有效计算。计入循环后，每个 token 对应 **5.4B 的有效激活量**。

每遍都用同样的权重，怎样避免只重算一遍？关键在信息怎样跨过循环。

Inkling 2 Mini 用上了 Kimi 团队提出的 **Attention Residuals**。普通残差连接一路累加各层输出；这里则让网络层通过注意力，从前面不同块的输出中选择、混合自己需要的信息。

三遍计算都从最前面六层的输出出发。到了第二遍和第三遍，中间各子层还会读取上一遍中间两块的输出，形成跨循环的 **message**。门控模块再决定，原有信息保留多少，上一遍的消息吸收多少。

训练刚引入循环时，门控先挡住跨循环消息，再逐渐学会利用它，避免突然改变信息流，让训练失稳。

可解释性公司 **Goodfire** 提前拿到了权重，研究这些信息怎样流动。下图把三遍计算展开：黑色箭头是同一遍内部的读取，彩色箭头把上一遍的中间结果送到下一遍。

![Goodfire展开的三遍计算与跨循环信息流](https://wechat2rss.bestblogs.dev/img-proxy/?k=4efcd54b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmFwggE4RwxK5ahTgtTiaoqiavsviccAia9TBP43Gyp6KcSTdA2gkjnkVo9vOvcibAHJdkicPvib9z5Yny2NKkiasYic2gQ0pzejNM2NxYk%2F640%3Ffrom%3Dappmsg)

Goodfire展开的三遍计算与跨循环信息流

他们发现，后续循环往往更偏向读取上一遍第三块的输出，尤其是第三块自身。于是，物理上编号较前的层，也能在下一遍读到编号较后、但上一遍已经算出的结果。

## 不写出来也能往下想

团队还开放了 **TML-d24-varloop-research**，用来单独研究循环次数的影响。它在训练中见过一到五遍循环，主要以三遍为主；面向使用者发布的 Inkling 2 Mini 则固定运行三遍。

在完全不输出思维链的 Think Fast 测试中，研究模型从一遍增加到三遍，能够以 50% 成功率完成的任务难度，从人类需要 **16 秒**提高到了 **37 秒**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=18f50bc7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvl6LHJyxXIic37lYvUn0gxObT0JOy9bQ0WJdDo3LxDDBuVqXZEXZfpIa14VuAD3gbib9j3tkCZayTXgVrk6QX4wnwdxZoTrkPY0k%2F640%3Ffrom%3Dappmsg)

**N-Hop Lookup** 则要求模型沿着几张虚构对照表连续查找：从 A 找到 B，再从 B 找到 C，直到终点，中间不能写演算过程。链条越长，需要在内部连续处理的信息就越多。

在这项任务上，增加循环的帮助一直延续到训练时没见过的十遍。其他许多任务的收益，则在三遍之后逐渐趋缓。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45e1571a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmmjyYVZqjE4bRGc1SuPvLFjxmZ5r2V5PIWiaQJL8QLE0431tLjGpiaDOk8QeE7MAyiaVYoVlhhUfrNiaHeib5xmbzcUJjbsnuuBnVk%2F640%3Ffrom%3Dappmsg)

输出思维链时，也能看到变化。下图横轴是平均推理 token 数，纵轴是正确率，左边是 GPQA Diamond，右边是 DeepSWE。更多循环的曲线，通常能用更少文字达到相近或更高的成绩。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=166cfdab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnWLvEH5uErNcIGEZcv82V3wAoglwTR88mZHVdOoXgEGko4q1VaNFJxWwtY1AzS5Hs6AogW0wgcW3EDXoqHFpqKWuz8TIGGJC8%2F640%3Ffrom%3Dappmsg)

团队挑出一组在所有循环次数下都答对的 GPQA 题目：一遍循环平均用了 **3703** 个推理 token，五遍降到 **1661** 个。推理仍能读懂，但反复犹豫、纠错和回头检查少了。

研究模型在多跳推理、长上下文检索上受益较明显，闭卷知识问答的改善很有限。

## 放到真实任务里

Mini 的实际强项，主要落在编码、工具调用和检索。

它的 AA Index v5.0 为 **20.1**，与 Qwen3.8-27B 相同。DeepSWE v1.1 为 **48.2%**，Qwen 是 42.2%；SWE-bench Verified 为 **79.2%**，Qwen 是 77.8%。Terminal Bench 2.1 则是 Qwen 稍高，73.0% 对 71.6%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620522a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkXbcWEtozBvPoxkgQUiarWkMArH3LS7Q9WNhhribhVSSSYmw7oZmqo6oL3GTwsUKpTgrtJ8KENd0bJLWcicIMWby6tBoBZ6H3XfY%2F640%3Ffrom%3Dappmsg)

SWE-bench Pro v2 Hard 的 **77.9%**，对应发布图列出的 51 道困难任务。表中也列出了各自的 Agent 框架：DeepSWE 使用 mini-swe-agent，Mini 的 Terminal Bench 2.1 使用 pi。

搜索服务商 **Parallel** 给出了另一组很有意思的结果。

它把 DeepSearchQA、HLE 和自己的商业研究测试 WISER 合在一起，每项取 100 题，分别让模型在有搜索和无搜索时作答。Inkling 2 Mini 的搜索综合分从 **16.9 提高到 78.4**，增幅为 61.5 分，排在这套榜单第九，效率榜第一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd05bef9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkXMN5HVFKekofmPDay79wfV1ffU72yrtc6ic3RHTYcYmFaibp9BfYRLQgReMIiaHdJY2AZeLkPstau0xHEozOiaZkDnUZ0p5xUaLs%2F640%3Ffrom%3Dappmsg)

除了共享中间层，Mini 还裁掉了大量专家。训练中期，团队把每层 384 个专家裁到 128 个，保留使用最多的三分之一，每个 token 仍选择八个。随后用更大的内部 Inkling 模型生成的 **1T token** 继续训练，让留下的专家补上被裁部分的工作。

低精度也从训练阶段就开始了。从预训练到强化学习，专家层前向计算使用 NVFP4，最后四层用 MXFP8，发布时沿用相同精度。这份原生低精度检查点的权重约占 **20GB**。

官方演示中，研究者在飞机上用一台 **M5 Pro、48GB 内存的 MacBook Pro**，离线生成了可玩的飞行模拟器。

![官方飞行模拟器演示的静态画面](https://wechat2rss.bestblogs.dev/img-proxy/?k=f75676f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvlVzr7xlEJYGYiaYjo9icx6aOESRddygicOianSFibaA4qiaibK7zsmn9H4RicIRRs2ZGjMlmhuNJLtP97IgykWrMlZbVMwibenIMJwva9U%2F640%3Ffrom%3Dappmsg)

官方飞行模拟器演示的静态画面

Niels Rogge 则在 Unsloth Desktop 里试了 Inkling 2 Mini。他觉得这个应用像是运行本地模型的 Claude Desktop，并表示模型用起来很不错。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15d551f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlibG6TmsWSt5Hz0AERHyMyTK8DFiavPwetbnQKkPKTl7yzKfgfWBhCFwicGkiaXHIQtggoIZg83IEQOfGsRx0rMnfjVGm3xERgiaUk%2F640%3Ffrom%3Dappmsg)

目前官方支持至少 32GB 内存的 Apple Silicon Mac，以及 DGX Spark；NVIDIA 路径已有 SGLang、vLLM 等接入，GGUF 版本可以通过 Unsloth、llama.cpp 使用。模型支持文本和图片输入、文本输出，最高 **1M token** 上下文；本地实际能开多长，还取决于 KV cache 和剩余内存。

模型卡也列出了它的短板：多轮对话和复杂约束不是最强的部分，中文可能出现表达残缺、语言混杂，调试代码时有时会反复检查而不往前走。本地速度还取决于新架构在相应推理引擎里的支持情况。

## 最后

模型把更多计算留在内部，读到的思维链还够不够用？这也是循环架构带来的一个新问题。

Thinking Machines 在这个规模上没有观察到可监控性明显下降，Goodfire 则在研究怎样直接读取各轮循环中的信息。团队把可变循环研究模型也一起开放了，可以把一遍、三遍和更多遍摆到同一套实验里，继续看能力与可监控性怎样变化。

## 参考链接

* Inkling 2 Mini 发布与技术说明：<https://thinkingmachines.ai/news/inkling-2-mini/>
* 模型卡与使用范围：<https://thinkingmachines.ai/model-card/inkling-2-mini/>
* 模型权重：<https://huggingface.co/thinkingmachines/Inkling-2-Mini>
* Goodfire 信息流研究：<https://www.goodfire.com/research/interpreting-inkling-2-mini>
* Parallel 榜单与方法：<https://parallel.ai/leaderboard>
* Tinker：<https://thinkingmachines.ai/tinker/>
* Ouro 项目与发布记录：<https://ouro-llm.github.io/>
* 商汤 SenseNova Loop-9B 发布：<https://www.sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=18f24805&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650457504%26idx%3D1%26sn%3D4ef9019cd406bb4dc750db443f0ebf29)
