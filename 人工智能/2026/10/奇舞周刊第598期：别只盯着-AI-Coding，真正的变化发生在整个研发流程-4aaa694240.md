---
title: "奇舞周刊第598期：别只盯着 AI Coding，真正的变化发生在整个研发流程"
source: "奇舞精选"
category: "人工智能"
score: 65
published: "2026-10-16T15:29:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4MTYwMzY1Mw==&mid=2247518525&idx=1&sn=5402683ec82fec5c422d7a30f8277257"
tags: ["AI Coding", "研发流程", "Coding Agent"]
---

# 奇舞周刊第598期：别只盯着 AI Coding，真正的变化发生在整个研发流程

奇舞周刊汇总多篇AI研发流程实践，涵盖腾讯OK平台、百度网盘Coding Agent与淘宝AI购物助手评测。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4MTYwMzY1Mw==&mid=2247518525&idx=1&sn=5402683ec82fec5c422d7a30f8277257)

## 内容

原创 小编 2026-10-16 15:29 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8a76216&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F64qITeBoCYpaMibWEqBjW9NicqfMEWxSibuq7CdNRa6eS6OaRlRY3s1q1PibIl2t4g23a2M5ib1jhKRuzBMsKD6S3oAIBnDdLHW9qUQwjAufdg1w%2F0%3Fwx_fmt%3Djpeg)

## 奇舞推荐

## ■■■

[别只盯着 AI Coding，真正的变化发生在整个研发流程](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649804241&idx=1&sn=9938f93cb8517ac9dafb033f20535936&scene=21#wechat_redirect)

本文以腾讯 OK 平台的实践为背景，讨论 AI 如何从辅助写代码，进入需求理解、实现、验证和交付的完整研发流程。方案强调先将需求与验收条件结构化，再约束 Agent 的修改范围，通过质量门禁、关键路径测试和代码审查形成反馈闭环，并把可复用经验沉淀为知识资产。文章将关注点从代码生成速度转向需求交付质量，为团队设计 AI 研发流程、确定人工介入节点和建立质量标准提供参考。

[我们放弃了“全自动生成代码”——网盘 Coding Agent 落地与迭代实录](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607686&idx=1&sn=a9428c9fdf46957a8cc77ed5ac070368&scene=21#wechat_redirect)

本文复盘了百度网盘团队将 Coding Agent 接入真实研发流程的探索。早期方案按需求分析、技术设计、任务拆分、代码生成和质量检查依次执行，但未经确认的需求、缺失的历史约束和未就绪的外部接口，会让错误沿流水线不断传递。团队因此转向人机多轮反馈的 Agentic Engineering Loop：执行前识别歧义与待确认项，执行中分轮验证，通过过程记录和统一状态视图帮助开发者及时介入。文章揭示了“流程跑通不等于交付正确”，并讨论如何重新划分人、Agent 和工程工具的职责。

[Agent 不能只记录调用了什么，还要记录为什么调用｜KDC 系列 03](https://mp.weixin.qq.com/s?__biz=MzI4NjY4MTU5Nw==&mid=2247507016&idx=1&sn=a41886374622356bc4c5cf43c6b88e72&scene=21#wechat_redirect)

本文从用户询问退款条件、Agent 却直接执行退款的案例出发，说明工具调用成功并不意味着业务行动正确。文章提出用可审计的判断记录连接目标、知识、证据、风险、授权和执行结果，并区分 Tool、Skill 与 Capability，分别承担具体操作、业务步骤组织和行动治理职责。核心不是保存模型完整的内部思维，而是让系统能够检查行动依据和授权条件。这套探索性设计思路，为业务 Agent 的权限控制、人工确认与事后追溯提供了参考。

## 技术实践

## ■■■

[淘宝AI购物助手在线评测落地实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546388&idx=1&sn=9ccd19e3c6a8ee97a5ec6a963d2eb105&scene=21#wechat_redirect)

本文介绍淘宝购物助手如何将 LLM-as-a-Judge 从离线实验推进到日级线上评测。面对多业务域、多轮对话和持续变化的数据，团队围绕数据清洗、分布式推理、评测标准、结果聚合及人工校准建立完整流程，并将数仓逻辑与推理工作流解耦。文章还讨论了上下文过长、重复回刷和评测分母污染等工程问题，说明低分可能来自数据或评测标准，也可能来自 Agent 本身。核心启发是：可信评测不仅依赖模型能力，更依赖数据质量、判定口径和持续校准。

[给270万行代码开“上帝视角”：Agent 自主定位根因实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247697763&idx=1&sn=a5e75230ca5550ba7e79216a536ea8a2&scene=21#wechat_redirect)

本文围绕腾讯广告复杂商品数据链路的排障问题，介绍如何利用 Agent 辅助跨服务根因定位。由于异常会沿数据流和调用链传播，问题表象与故障源往往不在同一位置，单看局部日志难以还原全貌。方案以系统拓扑、服务依赖和代码信息为知识基础，连接问题发现、根因分析、受控修复与经验沉淀，让后续排查能够复用既有处置知识。文章重点展示了系统级上下文对 Agent 排障的价值，以及自动修复中保留控制边界的必要性。

[从海量用户行为中挖掘 LLM 智能，十项基准全线提升](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496616&idx=1&sn=3a254fdd75c20aed85a4f24e87f092f4&scene=21#wechat_redirect)

本文介绍小红书的 Vela 框架，探索如何从海量用户行为中提取大模型可学习的训练信号。方案将匿名化、脱敏后的用户行为历史转换为训练任务，研究用户理解能力的训练对其他任务表现及后续强化学习的影响。相较于只依赖人工指令或合成问答，这项工作提供了一种从行为序列构造训练数据的思路。文章适合关注数据工程、用户理解与模型后训练的读者，阅读重点在于行为信息如何转化为学习任务，以及这些训练信号能否带来跨任务的能力迁移。

[淘宝直播数字人互动Harness-Aware Training实践：让Agent Model随Harness一起进化](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546378&idx=1&sn=acbf0c13b09390b7057ed41e41e3cd52&scene=21#wechat_redirect)

本文讨论直播数字人互动中，模型如何适应持续变化的 Agent 运行环境。实际系统中的 Prompt、Skills、Hooks 和工具配置都会迭代，仅提升模型在固定配置下的能力，未必能保证部署后的稳定表现。团队将运行环境变化纳入训练分布，通过监督微调、On-Policy Distillation 和强化学习等阶段，推动模型同时学习任务能力与环境适应能力。文章将模型训练和 Harness 工程联系起来，为理解低延迟业务模型的训练、部署及协同优化提供参考。

## 拓展边界

## ■■■

[从单服务到跨应用工作流：小红书 AllSpark 提出 CompoWorld，探索组合式环境扩展](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496655&idx=1&sn=3463687dc709bc15539816a09b9b9dbe&scene=21#wechat_redirect)

本文介绍小红书 AllSpark 团队提出的 CompoWorld，探索如何通过组合可复用服务扩展 Agent 的训练环境。单个工具调用通常只覆盖局部操作，而真实任务往往需要跨应用传递信息、处理依赖并完成多个步骤。该工作从工具规范与服务构建出发，组织服务之间的依赖关系，进一步生成跨应用任务，用于模型训练与评测。文章提供了一个新视角：Agent 能力提升不仅来自更强的模型，也来自训练环境的丰富程度，以及任务是否覆盖真实工作流的组合与协作要求。

[淘宝 TaoMate-H3 开源：三步生成「分钟级」音视频连续创作](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546392&idx=1&sn=0ff5f3328fdd7643f56dfeb03f2774bb&scene=21#wechat_redirect)

本文介绍面向连续音视频创作的 TaoMate-H3，关注生成时长扩展后的一致性、音画同步与推理效率问题。方案结合少步生成 LoRA、分块自回归和持续音视频 KV 缓存，使生成过程能够分段推进，利用前序信息保持连续性，并通过音频引导协调声音与画面。项目提供推理代码和权重，便于进一步研究具体实现。阅读时也应区分模型计算耗时、首段潜变量生成时间和首段可播放视频的等待时间，避免将不同延迟指标混为一谈。

[SSR-Merge：把 LoRA 合并从“参数算术”变成“信号路由”｜ICML 2026](https://mp.weixin.qq.com/s?__biz=MzI4NjY4MTU5Nw==&mid=2247507016&idx=2&sn=719b4e742b0c5f8fde899eba2b07f0ef&scene=21#wechat_redirect)

本文介绍 SSR-Merge，尝试解决多个 LoRA 直接进行参数合并时的能力干扰问题。其思路从参数空间的平均与加权转向信号空间的路由：利用校准数据的统计信息构造解析路由器，通过流式统计降低处理成本，再将结果重参数化为标准 LoRA，避免额外引入运行时路由开销。文章为理解模型合并提供了不同角度：关键不仅是参数如何相加，还包括不同适配器产生的信号如何协调，适合关注参数高效微调与多能力融合的读者。

-END -

**如果您关注前端+AI 相关领域可以扫码进群交流**

![图片](https://mp.weixin.qq.com/s?__biz=Mzg4MTYwMzY1Mw==&mid=2247518525&idx=1&sn=5402683ec82fec5c422d7a30f8277257)

添加小编微信进群😊

## 关于奇舞团

奇舞团是 360 集团最大的大前端团队，非常重视人才培养，有工程师、讲师、翻译官、业务接口人、团队 Leader 等多种发展方向供员工选择，并辅以提供相应的技术力、专业力、通用力、领导力等培训课程。奇舞团以开放和求贤的心态欢迎各种优秀人才关注和加入奇舞团。

![图片](https://mp.weixin.qq.com/s?__biz=Mzg4MTYwMzY1Mw==&mid=2247518525&idx=1&sn=5402683ec82fec5c422d7a30f8277257)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d4e366e7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4MTYwMzY1Mw%3D%3D%26mid%3D2247518525%26idx%3D1%26sn%3D5402683ec82fec5c422d7a30f8277257)
