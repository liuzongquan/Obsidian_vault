---
title: "Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39127"
tags: ["HUDDLE", "多机器人协作", "结构化审议"]
---

# Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks

构建多机器人通信基准并提出HUDDLE结构化审议协议，让机器人共享局部上下文并核验视觉主张，决策准确率最高提升42个百分点。

[阅读原文](https://arxiv.org/abs/2611.39127)

## 内容

arXiv:2611.39127v1 Announce Type: cross
Abstract: Humans have developed communication skills to disambiguate and coordinate during high-stakes collaborative tasks. Whether teams of robotic systems can do the same remains unclear, especially when no single robot has full access to the information necessary to make the correct decision. With recent developments in Vision-Language Model (VLM)-powered generalist robotic systems, such scenarios are becoming prevalent and have raised serious safety concerns. First, we introduce a benchmark across four environments modeled as Dec-POMDPs with communication, in which a team of robots having access to separate pieces of key evidence must jointly decide whether to proceed with an action. We find that VLMs from diverse model families struggle under unstructured communication, and in some cases team accuracy drops to near chance. While large frontier models are able to solve simpler cases, they still struggle with more complex environments while bringing higher costs and latency. Second, we introduce HUDDLE, a structured deliberation protocol where robots share their local context, ground visual claims in their observations, and assess the collected information before voting. HUDDLE substantially improves decision accuracy by up to 42 percentage points. Lastly, we discuss next steps to address communication as a key bottleneck in multi-robot decision-making and inform safe and collaborative systems.
