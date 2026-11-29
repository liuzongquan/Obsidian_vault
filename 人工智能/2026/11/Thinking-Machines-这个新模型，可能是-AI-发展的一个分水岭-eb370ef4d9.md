---
title: "Thinking Machines 这个新模型，可能是 AI 发展的一个分水岭"
source: "十字路口Crossing"
category: "人工智能"
score: 85
published: "2026-11-29T10:09:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113455&idx=1&sn=fc6af9f575076be19d538925c5a73320"
tags: ["Inkling 2 Mini", "端侧多模态", "Thinking Machines"]
---

# Thinking Machines 这个新模型，可能是 AI 发展的一个分水岭

Thinking Machines以Apache 2.0开源端侧多模态模型Inkling 2 Mini，可在断网MacBook上运行多Agent场景。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113455&idx=1&sn=fc6af9f575076be19d538925c5a73320)

## 内容

Gennie 2026-11-29 10:09 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e39b1d0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqm7mREDPQqwqlAuaF7RJz7I7AYMLRxLZqq4eLyXhLA3ID9bB0RBNMC6fnOhsSp5ibic1V8Ow9sfPs3Iolend2pxCET9dsW0XIIvk%2F0%3Fwx_fmt%3Djpeg)

最终，Token 会免费。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e03ea623&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqljoficMu4ho6Nmx6TVUzVeLZ7XXM3piaTHmJHwicnnd1vGjYmCreiaGsn6UbcaS6tzIl03LKDTGiaus75fRYNVJbCOxggONM0oNvp0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

👦🏻 作者: Gennie

🧑‍🎨 排版: NCon

两周前，前 OpenAI CTO Mira Murati 创办的 Thinking Machines Lab[1] 发布了第二代模型家族的首款作品 Inkling 2 Small[2]。

模型很强，但我们编辑部看完参数表都笑了：一个名字叫「Small」的模型，总参数量高达 **594B**。在 Reddit 的 r/LocalLLaMA 和 X 上，开发者们纷纷吐槽：硅谷顶级实验室对「小」的定义，大概需要一整柜企业级 GPU 才能装得下。

没想到仅仅过了两周，当地时间 2026 年 11 月 20 日，Thinking Machines Lab 带着一句颇有幽默感的回应杀了个回马枪——团队在社交平台上写道，既然大家觉得 594B 的 Inkling 2 Small 太大了，「我们听到了」，随即基于 Apache 2.0 协议正式开源[3]了真正能塞进个人电脑的端侧多模态模型 **Inkling 2 Mini**[4]。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c17f168&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqlQXBTB7CicMlnu9ibBCCJIjARh3bFvujicl7ACyIc4UHzNaVahsaVuicIjHPAeCoXS5icmWeia63ib1uu78icIOP2vQS87Mg5AoAUxG5c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Thinking Machines 官方发布帖：回应 Inkling 2 Small 太大的反馈，发布 Inkling 2 Mini。来源：X（@thinkymachines）。

这一次，他们没有晒数据中心里的算力集群，而是在官方发布页上放出了两个极具画面感的离线 Demo：

第一个场景在万米高空的机舱里。一位研究员带着一台开启「飞行模式」的 48GB 内存 M5 Pro MacBook Pro，在完全断网的状态下运行 Inkling 2 Mini，几分钟内从零写出并跑通了一款可交互的 3D 飞行模拟器。

第二个场景叫 **Thinkyville**——一座由 Inkling 2 Mini 编写的像素风小镇。小镇里住着 20 位性格各异的 AI 村民，他们各自规划日常、串门八卦、举办烘焙比赛，还会认真回复玩家贴在门上的留言条。**而驱动这 20 个持久化 Agent 同时在线运转的算力底座，依然只是同一台断网的 MacBook。**

在「十字路口Crossing」，过去大半年我和身边的创业者、Infra 工程师聊起模型演进时，总绕不开两个反复浮现的问题：

第一，**基础模型真的会吞噬一切吗？** 当云端前沿模型一路狂奔向万亿参数和更高昂的订阅账单，端侧与中小模型究竟只是大模型的「缩水玩具」，还是会演化出完全不同的物种形态？

第二，**当能力真正下放到端侧，模型的「斩杀线」会如何重算？哪些过去算不过账的旧机会，今天值得重做一遍？**

关于这两个问题，我们在最新一期《十字路口Crossing》播客[《端侧AI正在迎来历史性拐点？｜对话曾晓东：无界方舟创始人/CEO》](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113356&idx=1&sn=9b862495dcab803af5a9ed9d69d6fb37&scene=21#wechat_redirect)里专门展开聊过。曾晓东在节目中提到，端侧模型不是云端大模型的「缩水版」，只有围绕端侧的内存墙与能耗限制重新设计模型架构和推理框架，硬件和 Agent 应用才算得过账；他也介绍了无界方舟新开源的千亿参数端侧模型 Edge0-145B：通过 Latent MoE 架构改造与动态内存调度，在 30 多 GB 内存的笔记本电脑上就能流畅运行，用来做本地 Vibe Coding。

感兴趣的朋友可以在小宇宙、Apple Podcasts 或 @Koji杨远骋 的视频号、B 站收听收看这期完整对话。

拆完 Inkling 2 Mini 的技术报告、模型卡与社区实测，我们有一个强烈的体感：**它并不是又一个按比例缩小的「常规 26B 模型」，而是一次把「循环 Transformer（Looped Transformer）」与「端到端原生 4-bit 训练」真正推向主流开源生产的架构实验。**

**这甚至，可能是一个「分水岭」时刻。**

站在 2026 年底的这个节点，它为我们观察端侧 Agent 的未来，提供了一个绝佳的切片。

Part 1｜从 975B 到 20GB 装进背包：Mira Murati 的「反大一统」路线图

要读懂 Inkling 2 Mini，得先看清 Thinking Machines Lab 过去一年半有些「反共识」的出牌节奏。

2025 年初，前 OpenAI CTO Mira Murati 联合 OpenAI 联合创始人 John Schulman 等核心研究者创立了这家实验室，并在同年 7 月拿下了创纪录的 20 亿美元种子轮融资[5]，估值直奔 120 亿美元。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4536c1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqmqXruSaHSjFWNXc2tpQFyrQeZXMgJInrrwS3rM92mf0m2jgxeK2YnPQXrllhRFnf3MIFuZM5LrtPT4FaZUHwXcdOH3vNhYErQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Thinking Machines Lab 联合创始人兼 CEO、前 OpenAI CTO Mira Murati。图片来源：Dartmouth 官方人物介绍。

在很长一段时间里，外界都在猜：又一家含着金汤匙出生的 NeoLab，是不是也要去卷一个比 ChatGPT 或 Claude 更大的超级聊天机器人？

但他们交出的答卷却走了另一条路：

•**先做「改模型的铲子」，再发模型**：2025 年 10 月，公司推出的首个商业化产品不是 ToC 聊天应用，而是名为 **Tinker** 的 Python 原生微调与强化学习（RL）API，让研究团队和企业无需自己运维分布式 GPU 集群就能深度定制模型。

•**押注交互与开放权重**：2026 年 5 月，团队预览了延迟低至 0.40 秒的全双工语音视频交互模型   
TML-Interaction-Small；7 月 15 日，正式开源首款 975B 总参数（41B 激活）的旗舰 MoE 模型 Inkling[6]；11 月 5 日推出第二代首款模型 594B 的 Inkling 2 Small；仅仅 15 天后，26.4B 的 Inkling 2 Mini 落地。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=532af3e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPql1slXXOt8WcV88sic0tsRxxv5a2LI5kEtYqOKmK23JAVbrNSykNCbVdlGYkzLicEZ92hSmzf4hlAds3ELsuUJUib2QfK3ODqCmMw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

从 Tinker 到 Inkling 2 Mini 的四个关键产品节点。来源：Thinking Machines Lab 官方发布页；十字路口Crossing 整理。

贯穿这条产品线的，是 Thinking Machines Lab 最核心的一个非共识押注——反对「一刀切式的大一统 AI」[7]。

他们的逻辑很直接：由单一巨头在中心化机房里训好、然后封装在黑盒 API 里的通用模型，永远无法天然掌握一家对冲基金的交易直觉、一家制造企业的工艺参数，或是你个人电脑里积攒数年的私有 Context。此前他们与桥水基金（Bridgewater Associates）做过一次联合实验——拿开源模型针对桥水内部的金融专业知识做深度后训练，最终在金融推理测试中拿到了 84.7% 的高分，不仅跑赢了顶级闭源旗舰，推理成本还降到了后者的约十四分之一。

一旦看懂这个商业闭环，你就会明白 Inkling 2 Mini 为什么采用最宽松的 **Apache 2.0 协议**完全开源：**在 Thinking Machines 的棋盘上，开源权重从来不是用来收过路费的围墙，而是铺向每一台开发者笔记本和企业私有服务器的生态入口；**当越来越多团队基于这套底座用 Tinker 做定制、做 RL 后训练，真正的商业飞轮才刚刚开始转动。

Part 2｜不靠堆参数，靠「在脑子里多转三圈」：三个关键工程变量

过去两年，端侧小模型一直困在一个物理死结里：**想要模型足够聪明、能干复杂的 Agent 活，就得堆层数、堆参数；可一旦参数上去，显存带宽和内存体积立刻爆表，普通人的笔记本根本跑不动。**

Inkling 2 Mini 之所以能在 **约 20GB 的原生权重体积**下打出越级表现，靠的是在架构与训练管线上同时拧动了三个关键变量。

变量一：Looped Transformer —— 用「时间上的反复推敲」换「空间上的极致紧凑」

传统的 Transformer 像一条单向流水线：每个 Token 从第 1 层进去，一路往前走到底层输出，每一层权重只用一次。如果遇到一道需要多步逻辑推演的复杂 Bug，层数不够深的小模型就只能把思考过程「吐」在外面——生成大段大段冗长的思维链（CoT）文本。这不仅拖慢了响应速度，还会迅速塞满宝贵的上下文窗口。

Inkling 2 Mini 换了一种活法：

•**物理 24 层，逻辑 48 层**：模型在硬盘和内存里只存了 **24 层**稀疏混合专家（MoE）网络（每层 128 个专家，每次路由激活 8 个），分为 4 个各含 6 层的模块。推理时，前 6 层（Prelude，序曲层）只跑 1 次，最后 6 层也只跑 1 次，但**最核心的中间 12 层（第 6–17 层）会共享同一套权重，在内部循环运行 3 次**，相当于每个 Token 实际走过了 6 + 12×3 + 6 = 48 层计算。

•**5.4B 等效激活参数**：根据官方模型卡[8]披露，模型总物理参数为 **26.4B**，单次前向激活仅 **3.4B**；算上中间层循环 3 次带来的额外每轮约 1.0B 激活开销，每个 Token 的等效激活参数也只有 **5.4B**。

•**为什么偏偏循环「中间层」？** 这一设计延续了早期 Universal Transformers[9] 的直觉：网络的首尾几层主要负责把词元（Token）和内部表征做「翻译对齐」，而真正承担抽象逻辑推理的恰恰是中段网络。团队在 28 项评测中做了对比，循环中间 12 层在其中 27 项上都显著优于循环末尾 12 层，带来了 **1.51 至 1.91 倍**的等效算力收益。

•**跨轮「传纸条」机制（Attention Residuals & Gated Messages）**：如果只是机械地把同一层重复跑三遍，训练很容易崩溃——正如不少研究者在 Hacker News 社区讨论[10]中指出的那样，把常规训好的模型硬拿来循环，往往只增加算力却不涨智商。为此，Inkling 2 Mini 从训练之初就引入了注意力残差与门控消息机制[11]：第 2、3 轮循环不仅读取序曲层的输出，还会通过 4 个学习的门控控制器读取上一轮中间层留下的「消息（Message）」，动态决定忘掉多少旧输入、吸收多少新推演。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f850111&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmWmicmfyKm9ibldSmID6JwcFjHWbdfFX6xYgribVibnGekQKHrwFWDukVwialYZsFeeicrNgiat8PBibyibeOsbhcHb0wENXUOy7Hmf16E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

循环架构：前 6 层和后 6 层各运行一次，中间 12 层共享权重、运行三次。来源：Hugging Face。

这就像一位经验老到的程序员：**写下代码前先在脑海里把边界条件默默验算三遍，而不是抓起草稿纸写满三页废话。**内部对照实验显示，不带循环的同级别基线模型虽然训练省了 7.5% 算力，但在 512K 超长 Agent 轨迹上要多花 **140% 的推理算力**，才能追平循环架构的效果。

变量二：中途剪枝与蒸馏「愈合」（Pruning & Healing）

为了让模型瘦身进消费级设备，团队没有从头训一个小胚胎，而是直接在主力预训练阶梯上动了一次漂亮的「外科手术」：

模型起初带着每层 **384 个专家**（每次选 8 个，稀疏度 48）进行预训练；到了中期训练（Midtraining）的特定节点，团队一刀剪掉了三分之二使用率较低的专家，只保留每层最活跃的 **128 个专家**；紧接着，用内部更大尺寸的 Inkling 模型蒸馏出 **1 万亿（1T）Tokens** 进行「愈合训练」，让留下的精锐专家接管被裁撤专家的职能，最后再走完 SFT 与跨越 2,000 步、总计 **2.2 万亿 Tokens** 的大规模强化学习与在线策略蒸馏（On-policy Distillation）。

变量三：端到端原生 NVFP4 训练 —— 终结「训完再压就变笨」

熟悉本地部署的朋友都知道，很多开源模型发榜时用的是 BF16 高精度跑分，等社区压成 4-bit 塞进显卡后，代码和工具调用的精准度往往大打折扣——尤其是在 MoE 架构上。

Inkling 2 Mini 直接把量化搬进了预训练和 RL 的全流程：依托 NVIDIA GB300 硬件加速与定制算子，模型前 20 层专家权重从头到尾直接以 **4-bit NVFP4** 精度训练，最后 4 层采用 **8-bit MXFP8**。这意味着官方放出的 ~20GB 权重就是它的「原生母带」，**零后量化转换折损**。

更让人惊喜的是这种原生低比特训练带来的二次压缩韧性。在 Unsloth 的量化实测[12]中，其 17.63GB 的 4-bit 版本（UD-Q4\_K\_XL）与无损参考基准的 Top-1 Token 一致率高达 **98.0%**；哪怕压到极端的 8.02GB 1-bit 版本（UD-IQ1\_M），依然保留了 **90.2%** 的一致率，连 16GB 内存的轻薄本都能轻松拉起。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=947e5f11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPql40aB7NWibTwhBjInw8d44iaYRsSXlDrjjOwH0DMvJMgFsB9KpricgAdhFrSXawRibuVwpOGBkMur4uCUA8BHibAIiaTxVZerzlErsI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Unsloth 发布 Inkling 2 Mini 本地部署支持与量化版本。16GB 内存需选择合适的量化档位，并为运行开销留出空间；并非所有版本都能装入 16GB。来源：Unsloth 原帖。

Part 3｜重新算一笔「模型斩杀线」的账：强在推理与动手，不在死记硬背

每次新模型发布，跑分表总是漫天飞。但站在产品与创业者的视角，我们更关心两件事：**和同体量标杆比，它的真实账本怎么算？它的能力长板和短板分别切中了什么场景？**

我们把当前 26B–31B 档位最受关注的三款开源 Apache 2.0 模型——阿里的稠密标杆   
Qwen3.8-27B、Google DeepMind 的 Gemma 4 31B 以及 Meta 主打端侧 Agent 的 Muse Glimmer 30B——和它放在同一张桌子上对比：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5927df6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqlVBcD4icQ95IozPfJfSKJibbNvPeJsb4cB58SFjIQSamycDg5hXSNicIkPDjaiaA6rtNIiccw8CIbcSWBEpkR83iaIpzOUKnhPgiaSIU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

仔细看这张表，你会发现两组极其耐人寻味的信号：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=22d583be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmJncTY8ibvFDTXfeXkibMFLALibvsXH0mOUFcbPeVRxwRAsTBk8QsicwRZ8FSmercFlsXzor4DZCryoHp9jmocpl3e4v0EBVh5VGQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Hugging Face 整理的编程与知识工作评测；各项指标的单位与评测口径不同。

1. 「效率斩杀线」被大幅拉低：同样 20.1 分，快 4 倍、省 6 倍

在第三方权威榜单 Artificial Analysis 智能指数 v5.0[16] 上，Inkling 2 Mini 拿到 **20.1 分**，与稠密架构的守门员 Qwen3.8-27B 打成平手；在官方评测的 48 项细分基准中，它拿下了 32 项第一，尤其在代表真实软件工程能力的 DeepSWE v1.1（48.2% vs 42.2%）、SWE-bench Pro v2 Hard（77.9% vs 73.8%）、SWE-bench Verified（79.2%）以及企业级综合测试 Vals Index v2.2[17]（46.5%）上全面领跑 100B 以下开源模型。

**但真正的杀手锏不在分数本身，而在拿到这个分数的代价。**

因为每次只激活 5.4B 等效参数，在同等智能水平下，Inkling 2 Mini 消耗的算力比 Qwen3.8-27B 少约 **2.8 倍**，单任务平均完成时间快了整整 **4 倍**（9.0 分钟 vs 38.2 分钟），官方 API 单任务成本更是便宜了 **6 倍**（$0.59 vs $3.53；官方定价每百万输入/输出 Token 仅 $0.15 / $0.50，OpenRouter 第三方低至 $0.08 / $0.35）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db19aac4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqneIPCHGhoSFGic6jDe8vOvBwq7pDURpYqnKicj1oBPKEp4PqRyyibxiaKsc5TYBauodZgGbCFbXUDicDpIIZdJjskOln10kcqMegEU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AA Intelligence Index 的每任务耗时与成本对比，成本采用首方 API 定价；不代表本地设备推理速度。来源：Artificial Analysis（2026-11-20）；十字路口Crossing 制图。

斯坦福大学 Hazy Research 与 Scaling Intelligence 实验室还用一项专门针对端侧 AI 的硬核指标测试了它——**「每焦耳智能（Intelligence per Joule）」**，即每消耗一单位电能可以换来多少有效智能。在单台 NVIDIA DGX Spark 上，Inkling 2 Mini 跑出了 **0.703** 的高分，断层领先于 Qwen3.6-35B-A3B（0.430）和 Gemma-4-26B-A4B（0.159）。而在苹果芯片端，Exo Labs 测得它在 96GB M5 Ultra Mac Studio 上解码速度高达 **210 tok/s**，在 48GB M5 Max 笔记本上也能稳定跑出 **125 tok/s**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54dcbf7d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqmsKJmvmpd2bO7q8RfrERuVW852to3wskepay4kddPicq38s3CYDwMnzibYqyZBT9sB3eCuVezeUYpcSrR7BColPXI9FDyGylL6k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

EXO 团队报告的本地推理结果：96GB M5 Ultra Mac Studio 解码 210 tok/s，48GB M5 Max MacBook Pro 解码 125 tok/s。结果对应其测试硬件与推理引擎配置；视频中的价格对比采用 API 定价。来源：EXO Labs 原帖。

2. 推理深度与知识容量的解耦：「小脑瓜不背百科全书，但极其擅长查资料和用工具」

表格最右列藏着理解 Looped Transformer 本质的一把钥匙：在考察纯粹事实记忆与幻觉率的 AA-Omniscience v1.1 上，Inkling 2 Mini 得分 -8.6（无幻觉率 63.4%），明显落后于 27B 全量稠密激活的 Qwen3.8-27B（无幻觉率 71.4%）。

Thinking Machines Lab 在报告里非常坦诚地指出了这一物理定律：**让中间层循环三次，能显著提升多步推理和长上下文检索（如 256K–512K 大海捞针**  
**MRCR v2****拿到 46.4%），但没法凭空往 26.4B 的权重里塞进更多冷门百科知识——事实记忆依然高度依赖物理总参数量。**

那怎么补齐知识短板？答案是：**不会背没关系，现场去搜、去调工具、去看屏幕。**

一旦允许调用搜索、MCP 工具和 Python 解释器，Inkling 2 Mini 立刻展现出极强的「动手能力」：在 BrowseComp（79.0%）、DeepSearchQA（85.3%）、MCP Atlas（82.7%）以及结合 Python 裁剪放大的桌面 GUI 视觉定位 ScreenSpot Pro（87.7%）上全部拿下同级第一。

Hugging Face 团队分享的几组 Vibe Test 实测案例[11]，非常直观地展示了这种原生多模态 + Agent 闭环的威力：

•**餐巾纸草图直接变全栈应用（Napkin to App）**：给模型拍一张手绘在纸上的旅行分账应用（Trip Split）线框图，配上一段话提示词，它看懂了手写批注里的交互逻辑，一次性写出单文件原生 HTML/CSS/JS 应用，自动用 Playwright 点击验收，**第一次尝试就全数通过全部 13 项功能测试**。

•**24 轮自我截图审美的动态《星月夜》**：给它一张梵高《星月夜》原画作为参考，不准加载任何外部图片素材，它纯手写 WebGL2 着色器代码，并通过截图工具自己渲染、自己看图挑刺，连续迭代了 24 轮，最终生成了星空旋转、柏树摇曳、村庄灯火闪烁的 60 帧实时动画。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69da3ea0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmnhEkJRJFmxeZBEibS1YaRreFbqt8wuhKS0FX24ByGOXo1XwISzPqBTktYtokia8x0cRINic2FxBt5fUyQ4ZRibhnjSL9e1sIq0qQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Trip Split 的输入：手绘分账应用线框图及交互批注。来源：Hugging Face。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69c7d161&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqnNQufmefzkZnKLRT1rX0BUCpwhSBZ4YTaBp2hMlIsuODPOLXpZTXHZISjRxRsHSItWXIRhiaDF9iaZMB1XNicC2XSeWGCiaxE2jbE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Trip Split 的输出：根据手绘稿生成的应用界面。来源：Hugging Face。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ea96adf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqkFH1Hu8219GuNzd2szeZAJ1qnJsLM2dIT3eklicgo1fJiaKR3UrWL9lpHvAWHeGRmfj9A4dLJH0o5e9iac7oy9AwOJOYAY4PibdN4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

梵高《星月夜》（1889）：提供给模型的参考画面。来源：Hugging Face 演示素材。

3. 必泼的冷水：它的真实短板在哪里？

在「十字路口Crossing」，我们一贯反感把任何新模型吹成「全能神迹」。结合模型卡披露的边界以及 r/LocalLLaMA 社区的首波实测[18]，有四盆冷水必须提前泼在前面：

1.**多轮闲聊与复杂约束指令并非强项**：在多轮对话评测 MultiChallenge（50.0%）和多约束遵循 ComplexConstraints v1.1（33.4%）上，它均落后于 Qwen3.8-27B。它生来更像一个埋头干活的理工科 Worker，而不是八面玲珑的陪聊伴侣。

2.**中文表达仍有「生硬感」与夹杂现象**：非英语语种的输出质量有所下降，内部中文测试中观察到了措辞截断和中英混杂问题；不少开发者在双语翻译与中文写作实测中也反馈，其细腻度暂不及深耕中文语料的 Qwen 系列。

3.**Debug 时偶发「死循环牛角尖」**：在调试复杂代码时，模型有时会陷入反复自我检查却不推进进度的推理死循环，在工程侧务必要设置最大输出 Token 与 Agent 轮数上限。

4.**本地工具调用需套好沙盒**：相比超大参数前沿模型，小模型在遵循复杂项目规范上稳定性略弱，偶尔可能在未经确认的情况下执行覆盖或删除文件等破坏性操作（内部评测破坏性动作率为 10.2%，虽远低于同级竞品，但仍需隔离运行）。

Part 4｜水面之下的暗线：当模型开始「默想」，人类还能看懂它的心思吗？

除了端侧性能，这次发布里还藏着一条非常硬核、却极少被中文媒体展开聊的暗线：**AI 安全与可监控性（Monitorability）**。

伴随 Inkling 2 Mini，团队还同步开源了一个仅供科研使用的「可变循环」孪生权重 **TML-d24-varloop-research**[19]，允许研究者在推理时自由指定中间层循环 1 到 5 次（甚至外推测试到 10 次）。

为什么要专门发这样一个研究模型？

在硅谷 AI 圈，一直有传闻称新一代闭源前沿大模型（如业内热议的 GPT-6 Astra 级别模型）也在底层引入了某种形式的循环架构。这在对齐与安全社区引发过一场激烈的争论：

过去，人类之所以能有效监督推理模型有没有「耍滑头」或「暗中搞破坏」，很大程度上得益于标准 Transformer 单次计算的深度有限——遇到复杂阴谋或长链路规划，模型**被迫在可见的思维链（CoT）里把心里话写出来**，监控器一读便知。

可一旦模型拥有了循环层，它就能在不吐出任何一个文字的情况下，在隐空间（Latent Space）里连续做多轮深度推演——换句话说，**模型学会了「不出声地默想」**。

Thinking Machines Lab 在 TML-d24-varloop-research 上做了一组极具启发性的实验：

•**不写草稿的心算极限翻倍**：在强制禁止输出思维链的   
Think Fast 测试中，循环 1 次时模型能可靠（50% 成功率）解决人类耗时 **16 秒**的任务；当循环增加到 3 次时，这个无思维链心算时长跃升到了 **37 秒**；而在考察纯串行多跳推理的   
N-Hop Lookup 任务上，即便模型训练时最多只见过 5 次循环，推理时把循环拉到 **10 次**，准确率依然在持续攀升。

•**26B 规模下，思维链变短但尚未「黑盒化」**：随着循环次数增加，模型写出来的 CoT 长度缩短了一半以上，但剩下的文字依然保持人类可读；在   
LinuxArena 隐蔽破坏测试中，增加循环次数也没有让模型表现出更强的暗中作恶倾向。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8d61ff5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqn6bHOpvLs0pbOY0XHECtIbERyIAwaLQXX6KTHTXB2Z8ADC502ciamzMBjnazBicsIwb5mzKIxLicm1Lj0Z95PgEOhKicKlcUM8AKg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可变循环研究模型的平均思维链长度：1、3、5 次循环分别为 3,703、1,731、1,661 tokens。样本仅包含所有五种循环次数下均答对的 GPQA Diamond 题目。来源：Thinking Machines Lab；十字路口Crossing 制图。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f89d99d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fa16Y4PLxPqnt5UCxZoCmIaEVJUCjRFf0dlic9onuFgYOpowWq7iarjskKJbbXWiaSNpeqEUop8lfq5dz5xSiamFib2nE8AqjcicGXW8go2MkoP1FY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Thinking Machines 官方说明：在本次测试规模下，增加循环次数后，思维链更短但仍可读，未观察到可监控性明显下降；这并不意味着更大规模模型也具备同样性质。来源：Thinking Machines 原帖。

**当然，「在 26B 规模下还安全」，不代表到了万亿参数规模、循环几十次时依然透明。**把业界首个真正能打的生产级循环 Transformer 连同可变循环研究权重一起开源，并联合国家深度推理设施（NDIF）与可解释性团队 Goodfire 开放内部激活探针，某种程度上正是开源科学对未来前沿黑盒风险的一次「提前排雷」。

Part 5｜站在端侧的十字路口Crossing：给 AI Builder 的三个判断

聊完技术与评测，回到我们最关心的问题：**Inkling 2 Mini 的出现，对正在一线做产品的创业者和独立开发者意味着什么？**

我们梳理了三个值得放入你产品假设里的判断：

判断一：「认知内核（Cognitive Core）」正在取代「缩水百科全书」

**过去很多团队对小模型失望，是因为用错了期待——总拿考大模型的「闭卷默写」去考小模型。**Inkling 2 Mini 验证了一条截然不同的路线：**端侧模型不需要把整个互联网背在权重里，它只需要保住极高密度的「元能力」——逻辑推理、代码生成、视觉理解（原生识图 + 92.8% 文档解析）以及长达 1M Token 的上下文吞吐。****至于事实知识，交给本地知识库、搜索和 MCP 工具链去即时挂载就够了。**

判断二：「云端旗舰主脑 + 本地常驻 Worker 蜂群」的账终于算得过来了

前阵子我们在播客里和几位做 Agent Infra 与个人助手的朋友聊过一个痛点：大家都想给用户配一个「24 小时不关机、随时看屏幕、整理本地文件、盯代码仓库」的 Personal Agent，但如果每一轮心跳、每一次截屏、每一回代码自检都去调昂贵的云端旗舰 API，Token 账单几天就能击穿产品的毛利；更不用说金融、医疗、法务和核心代码库根本不允许敏感 Context 出域。

现在看一眼这笔新账本：一台 32GB 统一内存的 Mac mini 或 MacBook，装上 Apache 2.0 免费商用的 Inkling 2 Mini，平时以 0.1–0.2 的低 reasoning\_effort 静默处理日常归档、GUI 识别与工具路由，遇到硬骨头再把 reasoning\_effort 拉高到   
0.9 甚至转发给云端大模型兜底。就像开篇那个单机跑 20 个村民的 Thinkyville 小镇一样，**本地多 Agent 并发驻留的边际电费几乎趋近于零**。

判断三：Day 0 生态已经铺平，选对场景立刻就能试水

这次 Thinking Machines Lab 的工程协同做得极扎实，发布当天主流端侧与服务端生态几乎全线打通：

•**Mac 用户（Apple Silicon）**：32GB 及以上内存可直接通过 MLX（mlx-lm 已原生支持 NVFP4 + MXFP8 混合精度无损加载）、Ollama、LM Studio[20] 或 Exo Labs 运行；16GB–24GB 内存设备可通过 Llama App 或 llama.cpp 拉取Unsloth 4-bit GGUF 权重[21]（17.6GB，附带 639MB 视觉投影器与0.4GB DSpark 投机解码草稿模型加速）。

•**单卡 PC 与企业私有化部署**：NVIDIA RTX 系列、DGX Spark 或数据中心 B300 可通过 Unsloth Desktop、SGLang（Day 0 支持 --speculative-algorithm DSPARK 投机解码加速）与 vLLM 一键拉起 OpenAI 兼容接口。

•**务实的选型建议**：如果你的工作流以 **英文代码仓库维护、本地 Coding Agent 子任务、复杂 PDF/图表视觉解析（配合 Python 工具）、浏览器自动化或企业内网工具编排**为主，Inkling 2 Mini 绝对值得第一时间接入评测；如果你的产品核心依赖**高质量中文长文创作、细腻的中文客服多轮对话或双语本地化翻译**，现阶段建议搭配   
Qwen3.8 系列对照测试，或利用 Tinker / Unsloth 喂入垂直中文语料做一轮轻量微调后再上线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a650b328&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fa16Y4PLxPqmiaiapb6EsvbesaaBSoRO6uTibYo7wG9pnicS3mY30tK81MORFBXia6TUo76ahQo2B0ddS7h16NTpNHEwLyUx49bibMXLMkmaGClO94%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

SGLang 在单张 NVIDIA B300 上启用/关闭投机解码的吞吐与逐 Token 延迟对比。来源：Hugging Face。

写在最后

回看那个在万米高空飞行模式下跑起来的像素小镇 Thinkyville：机舱之外没有光纤，没有云端算力集群，但屏幕里的 20 个小人依然在有条不紊地安排日程、交换秘密、烘烤面包。

乔布斯当年之所以迷恋个人电脑，是因为他把计算机比作「心智的自行车」——不是一座只属于少数大机构的蒸汽机房，**而是一件每个普通创造者都能骑上就走、把个人潜能放大十倍的随身工具。**

在云端算力军备竞赛越卷越重、内存与硬件价格起伏不定的 2026 年，悲观者很容易觉得：小团队和个人开发者离模型主战场越来越远了。但像 Inkling 2 Mini 这样的作品总是提醒我们另一面——**当架构创新把推理深度折叠进 20GB 的本地空间，把百万上下文和工具调用变成人人可用的 Apache 2.0 积木时，属于「积极行动者」的运气面积，其实又变大了一圈。**

不妨今晚就拉下权重，关掉 Wi-Fi，看看在你自己的笔记本里，能长出怎样的新世界。

参考资料

[1]Thinking Machines Lab：<https://thinkingmachines.ai/>

[2]Inkling 2 Small：<https://thinkingmachines.ai/news/inkling-2-small/>

[3]Apache 2.0 协议正式开源：<https://huggingface.co/thinkingmachines/Inkling-2-Mini>

[4]Inkling 2 Mini：<https://thinkingmachines.ai/news/inkling-2-mini/>

[5]20 亿美元种子轮融资：<https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops>

[6]Inkling：<https://thinkingmachines.ai/news/introducing-inkling/>

[7]反对「一刀切式的大一统 AI」：<https://techcrunch.com/2026/07/15/thinking-machines-amps-up-its-bet-against-one-size-fits-all-ai-with-its-first-open-model-inkling/>

[8]官方模型卡：<https://thinkingmachines.ai/model-card/inkling-2-mini/>

[9]Universal Transformers：<https://arxiv.org/html/1807.03819v1>

[10]Hacker News 社区讨论：<https://news.ycombinator.com/item?id=50581260>

[11]注意力残差与门控消息机制：<https://huggingface.co/blog/inkling2mini>

[12]Unsloth 的量化实测：<https://unsloth.ai/docs/models/inkling-2-mini>

[13]Qwen3.8-27B：<https://unsloth.ai/docs/models/qwen3.8>

[14]Gemma 4 31B：<https://huggingface.co/google/gemma-4-31B-it>

[15]Muse Glimmer 30B：<https://huggingface.co/meta-models/Muse-Glimmer-30B>

[16]Artificial Analysis 智能指数 v5.0：<https://artificialanalysis.ai/models/inkling-2-mini>

[17]Vals Index v2.2：<https://www.vals.ai/models/thinkingmachines_inkling-2-mini>

[18]r/LocalLLaMA 社区的首波实测：<https://www.reddit.com/r/LocalLLaMA/comments/1y2qf66/inkling_2_mini_on_agentic_coding_and_translation/>

[19]TML-d24-varloop-research：<https://huggingface.co/thinkingmachines/TML-d24-varloop-research>

[20]LM Studio：<https://lmstudio.ai/models/inkling-2-mini>

[21]Unsloth 4-bit GGUF 权重：<https://huggingface.co/unsloth/Inkling-2-Mini-GGUF>

推荐阅读

[![端侧AI正在迎来历史性拐点？｜对话曾晓东：无界方舟创始人/CEO](https://wechat2rss.bestblogs.dev/img-proxy/?k=db8db68b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fa16Y4PLxPqlSpuk7UKUfTYw3PPasNWoTlgvcfoRiaHlGltTbZCV0wicu5W44wUlKIDf5DibCEYF7iacL0jeu0ict1hiaECTFmiaeJHgoTJTjt5WjZc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113356&idx=1&sn=9b862495dcab803af5a9ed9d69d6fb37&scene=21#wechat_redirect)[![【年终复盘②】RSI 可能是 NeoLab 的机会、Personal Agent 真的有用、创业要造灭火器还是砖头？｜对话谷雨：AI 带给我的10个 Aha Moments](https://wechat2rss.bestblogs.dev/img-proxy/?k=8816dba5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqlRY1NdzBlNIQb8huqSKs1bZiarmV6XSjvkjyrtibLPwSwOQPSEYBj5wbYv8pxFqs2wdazwFqRfrWnhfJwBZo13xMZhw8MkEiaqn4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649113115&idx=1&sn=5d0928c72b758bccea81eb26e1d7146e&scene=21#wechat_redirect)[![AI 时代，PhD 路上的 10 个关键问题｜对谈李磊：港大 PhD、小米 MiMo 研究员](https://wechat2rss.bestblogs.dev/img-proxy/?k=3240e196&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqmZhbncL93uZfjnjGtqrP37h9dyWOFC6ibIwn328dXbd8Zma7sMlicQL2aDt2qu8eVINz58ic6nODg5c74opN7IGibdg29qBsBiatAE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649112608&idx=1&sn=c6b4ba0ca2e53bbb0e96e9282cf66a1a&scene=21#wechat_redirect)

加入会员群

[![我们正在搭建「新一代 AI 创业者」微信会员群](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccf80945&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqnfeeQibBVkcocq0mkvNt8jbed5qzE6AKkMTQ5KJico62ytgafMXK8HDtthTHVUjz5heafOwXzd1sLhPiaE0g5caR4Hus4Uy5uwng%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzAxMDMxOTI2NA==&mid=2649111825&idx=1&sn=dd3bb20eaba3beec444a5260a9ec0b61&scene=21#wechat_redirect)

评论有奖

![评论有奖：评论区随机抽取 1 位读者，赠送「十字路口」周边：Hands Dirty Club 卫衣](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3d78ec7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fa16Y4PLxPqkDOJibkJHwn8Gicl9EG80Nt65dFQ9eTZV9Hd3qPC87wTFaawaoHSPpA3dgAwJqA4UUAnibz1sJqrUEmczCQnAXqVdj3zsib5GdIAc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3a86e376&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzAxMDMxOTI2NA%3D%3D%26mid%3D2649113455%26idx%3D1%26sn%3Dfc6af9f575076be19d538925c5a73320)
