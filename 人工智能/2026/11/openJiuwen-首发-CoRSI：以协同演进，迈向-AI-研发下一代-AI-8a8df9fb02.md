---
title: "openJiuwen 首发 CoRSI：以协同演进，迈向 AI 研发下一代 AI"
source: "CSDN"
category: "人工智能"
score: 74
published: "2026-11-30T14:39:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839197&idx=1&sn=d1378fc152d99ddbe549ac7fc78d3c1e"
tags: ["openJiuwen", "CoRSI", "RSI"]
---

# openJiuwen 首发 CoRSI：以协同演进，迈向 AI 研发下一代 AI

openJiuwen首发并开源CoRSI，以Artifact、Harness与模型协同演进构建Agent系统的自我改进闭环。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839197&idx=1&sn=d1378fc152d99ddbe549ac7fc78d3c1e)

## 内容

CSDN 2026-11-30 14:39 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e8e1973&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEwrjJIGZullgXREAappjEXRkKDebnjssRUATcLfMryViaVhibll85lGCHxJYxB8MzMzicG17u4YMeh2ZvyqyO04YobODSU62LOiaoY%2F0%3Fwx_fmt%3Djpeg)

openJiuwen 首发并开源 CoRSI。

导语：openJiuwen 首发并开源 CoRSI。CoRSI 是 JiuwenAgentOS 的持续演进引擎，以 Artifact、Harness 与模型的协同演进为核心，让企业 AI 系统运行更快、成本更低、任务更准、经验更足，长期目标是由 AI 研发下一代 AI 系统。本文将梳理 RSI 的发展与核心瓶颈，并介绍 CoRSI 的设计理念与架构。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

## RSI 的发展脉络

RSI 的发展大致经历了四个阶段（图 1）：理论奠基、搜索与自博弈、大模型驱动的自我改进，以及 2026 年开始的研发自动化。openJiuwen 团队认为，贯穿其中的主线是系统依据什么标准接受一次自我修改，即从形式化证明，到环境给出的明确反馈，再到可执行的自动评估。接受准则越贴近真实任务，自我改进的适用范围越广，评测漏洞被利用的风险也越高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b4cfe9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzztYnzckR0FALjRSNb7tutJzWX1fA8f3RJfN5kDOhJGqkwRiaHRzIuwwSnx5mibu31Kg7OI0QtAWj1mKxicXylnTU7F7dJSIcy4I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 1：RSI 发展的四个阶段*（相关工作见参考资料 [1]–[14]）**

2026 年，大模型能够生成有效的候选改进，算力成本使大规模试错可行，AI 系统优化、软件研发等场景具备可执行的验证信号，RSI 由此进入工程实践。与此同时，“自我进化”一词的使用范围不断扩大，一次性参数调优、具备记忆功能的 Agent 也常被归入其中，因此有必要先明确 RSI 的定义与边界。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

## 定义与现状

在 CoRSI 的设计中，RSI 被界定为形成自我强化的改进闭环，持续提升 Agent 系统在后续版本中的任务能力与自我改进能力。一次改进要计入 RSI，需同时满足三项条件：能够被验证，能够被保留，并作用于后续的自我改进。据此，AI 辅助编程和一次性自动调参不属于 RSI。

演进对象分为三类：Artifact（任务产出且可复用的产物，例如算法、程序、文档与设计方案，以及算子、并行策略、训练与推理配置等 AI 基础设施产物）、Harness（工具、记忆、流程与提示词）和模型（模型参数、模型结构、超参数与训练机制）。按演进闭环的成熟度，RSI 可分为五级（图 2）：

* **R0 任务内优化**：只针对当前任务调整，后续任务不继承。
* **R1 经验积累**：按既定方式沉淀技能、记忆与策略，系统在任务上的表现逐步提升。
* **R2 自主系统改进**：系统自主优化 Artifact 与 Harness，并自主确定模型更新的时机和策略。
* **R3 改进机制递归**：搜索、评估、验证等演进逻辑本身被改进，新模型参与后续演进。
* **R4 系统级协同递归**：三类对象联合优化，每轮只演进其中一部分，整体评估后保留有效的组合，形成整体递归闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5c3f7bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyKQHWD95Eia3vEcecnNLny7pWJsicfFPehjPSiaK1g6P2gxsyRdSrI2kwKGS8CtHA2OE5nedlwlc2RfEkzDiazicsmSnrwUvtJbZfU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 2：RSI 演进对象与成熟度分级*

按这一框架，现有工作已覆盖三类演进对象，整体主要处于 R0 至 R2。从工程落地看，现有 RSI 框架普遍存在以下不足：

1. **单点演进，缺少协同**：多数框架只优化一类对象，Artifact、Harness 与模型之间的相互影响既无法利用，也无法评估。
2. **验证薄弱，结果难以采信**：评估多依赖单一基准或模型打分，缺少隔离部署、对照实验与防作弊机制，演进结果可能来自评测漏洞。
3. **只看当前最优，经验难以积累**：系统通常只保留当前最优版本，缺少完整的演进记录，跨轮次、跨任务的经验难以复用。
4. **组件耦合，难以按需组合**：搜索、评估与执行往往绑定在同一套实现中，用户难以只选用其中一部分，也难以替换为自己的算法。
5. **缺少生产治理**：上线审批、版本管理与回滚等能力尚不完善，模型权重、Harness 与技能尚未作为统一的版本单元管理，难以进入企业生产环境。

这些不足使 RSI 难以在企业环境中长期、自主地运行，这也是 CoRSI 的设计出发点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

## RSI 的核心瓶颈：判定、保留与持续收益

随着基础模型进步，候选改进的生成能力持续提升。要让这些改进真正发挥作用，还需要判断它们是否有效，把有效的改进保留下来，并让它们在后续演进中持续带来收益。回顾发展过程，RSI 的每次进展都伴随接受准则的变化；在工程上，验证门控、版本谱系与回滚等能力仍不完善。因此，openJiuwen 团队认为，RSI 当前的主要瓶颈在于改进的判定、保留与持续收益。围绕这三项瓶颈，可以归纳出以下四个判断。

**判定：改进是否真实有效**

**判断一：接受准则是 RSI 的首要问题。** 形式化证明在工程系统中不可行，单一基准又容易被利用，例如演进系统可能以降低数值精度换取性能。演进系统能够安全达到的能力上限，取决于它的改动能被可信验证的范围。

**判断二：演进速度受限于验证能力与单轮成本。** 候选改进可以大规模并行生成，验证则需要逐一编译、运行和测试，性能类改进还要多次重复测量以排除波动，常常成为闭环的吞吐瓶颈。递归能否带来加速，要看单轮演进的收益能否持续超过推理、验证与训练成本。

**保留：改进能否沉淀并作用于后续演进**

**判断三：改进的价值跨代显现。** 一次当下收益很小的 Harness 调整，可能使下一轮算子搜索的成功率显著提升；一次局部最优的模型更新，也可能压缩后续演进的空间。早期关于自我修改的研究已经注意到，信用分配需要考虑自我修改之间的先后依赖[15]。只保留当前最优版本的系统无法评估这类跨代收益。

**持续收益：改进能否形成递归加速**

**判断四：递归加速的关键在于改进演进机制本身。** 多数系统只演进 Artifact、Harness 或模型参数，搜索策略、评估方法和提议模型仍由人工设计，因此停留在 R2 及以下。模型与 Harness 的协同是通往 R3 的可行做法：演进产生的高质量轨迹用于训练提议模型，更强的提议模型再驱动下一轮演进。

将三项瓶颈落到工程层面，可分解为五项挑战：验证与归因关乎判定，泛化与版本谱系关乎保留，效率关乎持续收益。各项挑战及对应的评价指标如下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4c2040b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEw2FuJcEE9ib1H5kSjMZOgicTLIAzhugL3XtWos68IJ66m2adjg99MeIV9l2PibzhC1OILEicAyNFcicdIURicz0mZFuLC7SHe2ThRGU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 3：持续自我改进的工程挑战与评价指标*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

## CoRSI 的愿景、设计理念与架构

CoRSI 的长期目标是由 AI 研发下一代 AI 系统。CoRSI 通过统一的架构与引擎，推动 AI 基础设施、Artifact、Harness 与模型协同演进，让企业 AI 系统运行更快、成本更低、任务更准、经验更足，最终具备自主研发下一代 AI 系统的能力。

名称中的“Co”指 Artifact、Harness 与模型的协同演进，也指与开源社区的协同建设。针对上述瓶颈与挑战，CoRSI 的设计遵循以下理念：

1. **原生支持多组件、多参数协同演进**（判断四）：组件内，提示词、工具、记忆与流程等多个参数同时演进，通过对比归因定位每个参数对结果的影响；组件间，Artifact、Harness 与模型交替冻结、轮流演进，由演进协作层评估各自对整体收益的贡献，在多类对象相互促进的同时保持系统稳定。
2. **可分可合**（判断二）：Artifact、Harness 与模型三个方向的 RSI 引擎可独立运行，也可由 CoRSI 演进协作层统一调度、协同演进。各组件通过任务、验证、轨迹和演进单元四项公开接口组合，用户按需选用，并可借助缓存复用、代价模型预筛和分级验证降低单轮开销。
3. **服务化架构**（判断三）：目标与评估、轨迹数据管理、组合版本谱系等公共能力以服务形式提供。各引擎共用评估标准、轨迹数据与版本谱系，一个引擎积累的经验可被其他引擎复用，第三方算法也可直接调用。
4. **验证优先**（判断一）：先建可信的验证闸门，再提升候选生成能力。闸门与演进过程隔离部署；改进前后结果是否一致，按允许误差分级判定；每条闭环都用同等算力预算的基线方法做对照，确认收益确实来自演进；并用注入的作弊样本检验闸门的误放率。
5. **演进可治理**（判断三）：每次演进打包为一个演进单元，附带评测结果和所基于的上一版本，试运行后切换上线，关键节点支持人工审批；完整的版本演进记录（版本谱系）既用于分钟级回滚，也用于跨代归因与经验复用。

CoRSI 引擎由演进协作层、演进引擎层和公共能力层组成，经平台适配层与底层系统对接（图 4）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=698a2219&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyU8SBxJVxSCvBYHhBGmX8e9EnRia6V6CRvLKZg4yXBysDdK9ICickKAVMtAEGajb7BGyTI4dxmsf2W7tnwaaAUPfkKLg2rvflG0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 4：CoRSI 整体架构*

* **演进协作层**：负责目标与演进策略、组合验证，以及交替冻结调度、协同收益归因和多目标约束寻优。
* **演进引擎层**：Auto-Evolve： 以树搜索、遗传算法等搜索方法和多分支缓存复用降低 Artifact 演进的探索成本；FAST-Evolve 提出后验证据驱动的自适应搜索策略以及分层经验沉淀机制，在Math、ADRS、Frontier-CS三个benchmark上取得SOTA；Auto-Harness 以 CATO（对比归因驱动的多参数定向优化）和 Conv-SI 处理多参数归因与多 Agent 演进；Continual Learning 以在线 Agentic RL 和自蒸馏、自对弈，将企业数据闭环沉淀到本地模型。
* **公共能力层**：提供目标与评估、轨迹数据管理和组合版本谱系服务。
* **平台适配层**：RSI-Native Harness 将提示词、上下文处理、工具与执行策略组织为边界清晰、可局部替换的模块，并提供执行轨迹与评测入口；RSI-Native AI 框架提供显式的训推代码和插件化接口，便于 Agent 定位、修改和验证。在 JiuwenAgentOS 中，CoRSI 借助其 RSI 友好的模块化设计修改和验证 Harness，并复用 JiuwenAgentOS 的运行观测与效果评测能力。

以企业 AI 一体机为例：Auto-Evolve 优化推理算子；Auto-Harness 依据失败轨迹改进 Agent 流程；Continual Learning 利用积累的轨迹更新本地模型；更新后的模型再作为下一轮算子优化的提议模型。每一步都经过组合验证，记入版本谱系，并可以回滚（图 5）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5d0ab19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExs38ADgfJbD4ggs77DF1If74mAO8CvjNymOQcSqWLIKsibuiaUFiahuic5ficicap6jB80cawdEqo46jocCm4GO5MQmlPYIv8m9HxD8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 5：协同演进闭环*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1f2214d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0jqAkXB2hEohZkOqYzXVsmJtnNRQncYh54ZQOpcC5ZGSicYFgtBZP4w%2F640%3Fwx_fmt%3Dpng)

## 开源策略与生态共建

CoRSI 即日起全面开源。总仓库（https://atomgit.com/openJiuwen/co-rsi）提供组件索引、路线图与接入指南，说明如何通过公开接口接入新的算法与验证器；各组件以独立仓库维护、独立发布。社区重点欢迎以下三类共建：

* **场景与验证器**：为新的任务场景贡献可执行的验证器与基准，扩大可被可信验证的范围。
* **演进算法**：通过任务、验证、轨迹和演进单元四项公开接口，以插件形式接入已有的搜索、优化与训练算法，并在同一套指标下比较。
* **RSI-Native 基础设施**：共同建设便于 Agent 理解、修改和验证的 Harness 与 AI 框架，让 Agent 能直接修改并验证框架层的实现。

同时欢迎高校与科研机构围绕接受准则设计、跨代归因、协同归因、收益迁移、验证效率与改进机制递归等开放问题开展联合研究。

**相关链接：**

openJiuwen 官网：<https://openjiuwen.com>

WorkSwarm 官网与下载：<https://openjiuwen.com/workswarm>

openJiuwen GitHub 开源代码仓：https://github.com/openJiuwen-ai

openJiuwen AtomGit 开源代码仓：<https://atomgit.com/openJiuwen>

CoRSI 开源代码仓：

* https://atomgit.com/openJiuwen/co-rsi
* <https://github.com/openJiuwen-ai/co-rsi>

**参考资料**

1.  I. J. Good. Speculations Concerning the First Ultraintelligent Machine. Advances in Computers, 1965.

2.  J. Schmidhuber. Gödel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements. arXiv:cs/0309048, 2003.

3.  S. Thrun, L. Pratt (eds.). Learning to Learn. Springer, 1998.

4.  S. Hochreiter, A. S. Younger, P. R. Conwell. Learning to Learn Using Gradient Descent. ICANN, 2001.

5.  M. Andrychowicz et al. Learning to Learn by Gradient Descent by Gradient Descent. NeurIPS, 2016.

6.  B. Zoph, Q. V. Le. Neural Architecture Search with Reinforcement Learning. ICLR, 2017.

7.  D. Silver et al. Mastering the Game of Go without Human Knowledge. Nature, 2017.

8.  E. Zelikman et al. STaR: Bootstrapping Reasoning With Reasoning. NeurIPS, 2022.

9.  G. Wang et al. Voyager: An Open-Ended Embodied Agent with Large Language Models. 2023.

10. B. Romera-Paredes et al. Mathematical Discoveries from Program Search with Large Language Models. Nature, 2024.

11. C. Lu et al. The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery. arXiv:2408.06292, 2024.

12. S. Hu, C. Lu, J. Clune. Automated Design of Agentic Systems. arXiv:2408.08435, 2024.

13. J. Zhang et al. Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents. 2025.

14. A. Novikov et al. AlphaEvolve: A Coding Agent for Scientific and Algorithmic Discovery. 2025.

15. J. Schmidhuber. [The History of Recursive Self-Improvement](https://mp.weixin.qq.com/<https:/people.idsia.ch/~juergen/recursive-self-improvement.html).> 2026.

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7053c5f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMEd7JV6oohKJ9SgkGkTiaBZrGggH6QSVG8H5WfZpfYbcGVO12h6PPfQ%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=212b9e94&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839197%26idx%3D1%26sn%3Dd1378fc152d99ddbe549ac7fc78d3c1e)
