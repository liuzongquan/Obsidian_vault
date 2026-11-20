---
title: "Anthropic揭秘：AI写的代码究竟怎么验证？"
source: "AINLP"
category: "人工智能"
score: 78
published: "2026-11-20T10:07:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457298&idx=1&sn=3b9b9c093f35b5359c43ee35cf8fd82e"
tags: ["Claude Code", "代码验证", "ReVeal"]
---

# Anthropic揭秘：AI写的代码究竟怎么验证？

公众号转述Anthropic Claude Code团队的验证方法论：约90%代码由Claude编写和审查，并解析端到端测试、性质测试等配套论文，包括ICLR 2026的ReVeal。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457298&idx=1&sn=3b9b9c093f35b5359c43ee35cf8fd82e)

## 内容

AINLP 2026-11-20 10:07 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fdc4a1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvmZRciaVfXI49esDVUf2HiaSLvicUZ8TzrFtRSbkxmyvmIjljMMqqlL4wr0aiaANPK36ia7PQndryXpbFUc4iaXDrd9O7ega7N6vj9sU%2F0%3Fwx_fmt%3Djpeg)

11月16日，Anthropic的Claude Code团队发布了一篇技术文章——How the Claude Code team thinks about verification：**团队约90%的代码已经由Claude编写并审查，但他们反而把更多精力放在了如何验证AI生成的代码上。**

这背后是Coding Agent研究中一个越来越重要的问题：模型生成代码的速度已经很快，但如何确保代码真正解决问题、避免无效修复，并在复杂任务中持续改进？

Anthropic在文章中重点讨论了端到端测试（E2E Testing）、性质测试（Property Testing）与差分测试（Differential Testing）。其中一个核心思路是：**不能只让Agent生成代码，还要让它具备独立运行、检查和修正代码的能力。**

对于正在研究Coding Agent的同学来说，这不仅是工程实践问题，还涉及强化学习、Verifier训练、软件工程Benchmark，以及Agent自我进化等前沿方向。

这次结合3篇ICLR、ICML正式录用论文，看看Coding Agent如何从代码生成，逐步走向自我验证、环境反馈训练与程序级自主优化。

另外，我整理了Coding Agent相关20篇论文、开源项目及复现资源的获取入口，需要的同学可以添加小助理，希望可以帮助到你！

扫码回复“Coding Agent”

免费获取全部论文+开源代码

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=33faef58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiaajB6s9TnncYQ7VFiacS1vicTghGrpKre2DBrh5sYGDyM34hoWr6QLRocs4nSjSZF3yy2Yibu4LWpm7ES3nRicEGniawINKsM9qD6djMIE49IQJM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D0)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81d0f8a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnnWoKxgx9YpTe7PwMKYjFk3vv0jibMRtCibAic9YzfLYRibwvsFYDWHAGiaksibnJicBFakR0zxItLkKSlJEfwqTbmILe653seBTM0X4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 为什么Coding Agent需要学会自我验证？

传统代码生成主要关注一次性输出的正确率，例如Pass@1。但在真实的软件工程场景中，Agent往往需要先阅读代码仓库、理解Issue，再进行多轮修改与测试。

**难点在于：测试结果不只是最终评分，更应该成为下一轮代码修改的有效反馈。**

### 01|ReVeal：让代码生成与验证能力一起进化

论文名称：ReVeal: Self-Evolving Code Agents via Reliable Self-Verification

顶会：ICLR 2026

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=131e1be4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiaajB6s9Tnnc1mZbghWSkEBJvfaYJicJlGVH2o0oGhmGrPlNicibvGjam3PJibIuEE0KyzUVdEldickgXUwvw0Yg8MN9KsCpKdtOX9Cne8GXHBAYc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

*图1：ReVeal方法框架。通过代码生成、测试构建、工具反馈与TAPO**强化学习**，实现生成和验证的交替优化。*

关键点：ReVeal将代码推理拆分为生成与验证交替执行的多轮过程。模型先生成候选代码，再自主设计测试用例，调用外部执行工具获取结果，并根据错误反馈继续修改代码。

创新点：提出Turn-level Advantage-based Policy Optimization（TAPO），同时考虑最终任务结果、代码生成质量和验证质量，为不同推理轮次提供更细粒度的奖励信号。相比只奖励最终正确答案的方法，它能够显式训练模型的自验证能力。

实验结果：在LiveCodeBench V6上，ReVeal的Pass@1从第1轮的34.8%提升至第25轮的38.7%；在CodeContests上，25轮配置取得33.6%的Pass@1，高于单轮RL基线的21.0%。

总结：ReVeal说明，代码Agent的能力提升不只来自生成更多候选答案，还取决于能否构建可靠的验证信号，并利用执行反馈完成有效修正。

不过，算法题目的自动测试与真实代码仓库的维护仍有明显区别。模型能够在LiveCodeBench上自我修正，并不代表它已经能够可靠处理复杂软件工程任务。

## 代码能执行，不代表Agent真正学会了修Bug

对于真实Coding Agent而言，环境本身也是重要的训练条件。

一个GitHub Issue可能涉及多个文件、不同依赖版本，以及已有代码逻辑之间的相互影响，即使模型生成了看似合理的Patch，也需要在正确的环境中执行测试，才能判断修改是否有效。

**如果没有可复现的****执行环境****与可信反馈，Agent就很难从交互轨迹中获得稳定的学习信号。**

### 2.SWE-Gym：把真实代码仓库变成Agent训练环境

论文名称：Training Software Engineering Agents and Verifiers with SWE-Gym

顶会：ICML 2025

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c6b7393&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiaajB6s9TnnfJiaqVBVh563w6bsUqTrKYxOnKMmsAbXM7sqGZKvn5VDibvGaYydLbAqSUwnVFdVUY27Gd58w6q9UJ2T3XVHKVol7Ew4LfLqZOk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

*图2：SWE-Gym的训练与推理扩展实验。上图展示训练轨迹数量与任务解决率的关系，下图展示基于Verifier的候选轨迹筛选效果。*

关键点：SWE-Gym构建了包含2438个真实Python软件工程任务的训练环境，每个任务提供代码仓库、自然语言问题描述、可执行环境及单元测试，用于训练软件工程Agent和结果验证器。

创新点：区别于只提供最终代码补丁的静态数据集，SWE-Gym将真实任务、运行环境、测试反馈与Agent交互轨迹结合，使模型能够学习完整的软件问题解决过程，并进一步通过Verifier筛选多条候选修复轨迹。

实验结果：基于491条交互轨迹微调32B代码模型后，OpenHands Agent在SWE-bench Verified上的解决率从7.0%提升至20.6%。结合训练得到的Verifier进行推理阶段候选筛选，进一步达到32.0%。

总结：SWE-Gym表明，真实可执行环境与高质量训练反馈能够显著提升软件工程Agent的任务解决能力。对于相关研究，数据集规模之外，环境可复现性与反馈可靠性同样关键。

## Agent不只修代码，开始修改自己的程序

前两篇研究分别解决代码如何验证、Agent如何训练。但还有一个更进一步的问题：

**既然Coding Agent可以修改代码，能否让它直接修改自身的工具与****工作流****，实现持续优化？**

### 3.Darwin Gödel Machine：让Coding Agent自主改进自身代码

论文名称：Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents

顶会：ICLR 2026

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c27a98ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiaajB6s9Tnnfqtxad5xwNrQLcFc2dnvsNI4gHu9Av9xvlfOgK5yTsbD7L1Ygk8ibETt0ncvHicg0wPVy1E3l43dYrATgId28jpU6VgmHqEAxoI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

*图3：Darwin Gödel Machine自我进化框架。系统从历史Agent档案中选择候选版本，修改Agent代码，通过Benchmark评估后保存新的演化分支。*

关键点：DGM让Coding Agent直接修改自身程序代码，通过父代选择、代码自我修改、任务评估和历史版本存档构建开放式进化循环，持续探索更有效的代码编辑工具与任务执行策略。

创新点：不同于只优化Prompt或固定Agent工作流的方法，DGM将Agent程序本身作为搜索空间，并保留多个历史版本进行分支探索，避免单纯沿当前最优方案迭代而陷入局部最优。

实验结果：经过80轮演化，DGM在论文所采用的SWE-bench实验设置中，将任务成功率从20.0%提升至50.0%；在完整Polyglot基准上，成功率由14.2%提升至30.7%。消融实验表明，自我修改与开放式探索均有助于性能提升。

总结：DGM把Agent自我改进从预设规则与外部调参，推进到程序级自主修改。但目前优化的主要是Agent代码和执行工作流，而非基础大模型参数。

## 三篇论文指向Coding Agent的三个关键问题

把这三项研究放在一起，可以看到Coding Agent能力提升的三条不同路线。

|  |  |  |  |
| --- | --- | --- | --- |
| 研究 | 核心优化对象 | 关键机制 | 研究价值 |
| ReVeal | 代码生成与验证策略 | 自生成测试+TAPO | 提升多轮修正能力 |
| SWE-Gym | 软件工程Agent与Verifier | 可执行环境+轨迹训练 | 提供有效训练反馈 |
| DGM | Agent自身程序 | 自我修改+开放式搜索 | 探索持续自主优化 |

它们并不是同一个系统的三个连续阶段，而是分别从验证机制、训练环境和程序设计三个层面，探索如何提升Coding Agent的能力。

这也给相关科研工作提供了几条值得深入的方向：

**第一，验证信号的可靠性。** 如何减少无效测试、错误反馈和奖励投机，让Agent不仅通过测试，还能真正满足任务要求？

**第二，长程任务的训练效率。** 如何从复杂交互轨迹中完成信用分配，利用有限的环境执行成本提升Agent能力？

**第三，自主改进的泛化性。** Agent在一个Benchmark上搜索出的工具和工作流，能否迁移到新的代码仓库、语言或任务？

Claude Code团队近期对代码验证的重视，与这些研究问题形成了呼应：**未来Coding Agent竞争的关键，不只是生成速度和一次性正确率，也包括验证质量、执行反馈和长期任务可靠性。**

对于正在研究Agent、强化学习、自动程序修复及软件工程大模型的同学，这些方向都值得持续跟进。

围绕Coding Agent的自我验证、训练环境与自主进化，我们整理了相关顶会论文、开源代码和科研学习资料，帮助同学进一步梳理技术路线，了解Benchmark、训练方法与复现流程，涵盖Agent训练、代码验证、SWE-bench相关Benchmark及前沿论文学习资源。

扫码回复“Coding Agent”

免费获取全部论文+开源代码

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=196dcdd0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiaajB6s9TnncYQ7VFiacS1vicTghGrpKre2DBrh5sYGDyM34hoWr6QLRocs4nSjSZF3yy2Yibu4LWpm7ES3nRicEGniawINKsM9qD6djMIE49IQJM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D5)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81d0f8a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnnWoKxgx9YpTe7PwMKYjFk3vv0jibMRtCibAic9YzfLYRibwvsFYDWHAGiaksibnJicBFakR0zxItLkKSlJEfwqTbmILe653seBTM0X4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f3a66ec5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650457298%26idx%3D1%26sn%3D3b9b9c093f35b5359c43ee35cf8fd82e)
