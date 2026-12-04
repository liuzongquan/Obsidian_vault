---
title: "CamAct: From Personal Visual Memories to Actions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05205"
tags: ["CamAct", "个人相册", "智能体基准"]
---

# CamAct: From Personal Visual Memories to Actions

发布CamAct个人相册智能体基准，含400任务，CAMACT-CLAR以DeepSeek Flash达69.25%通过率。

[阅读原文](https://arxiv.org/abs/2612.05205)

## 内容

arXiv:2612.05205v1 Announce Type: new
Abstract: Prior work on personal agents has explored how to answer questions about personal photos and infer users' needs from conversation history. In everyday life, people also use their albums to get things done, from sharing photos with friends and writing event recaps to deciding what to pack for a trip. This raises a question: can an agent draw on a personal photo album to carry out a user's request in an application? To answer this question, we introduce CamAct, a benchmark for agents that work with personal photo albums. To build the benchmark, we identify events documented in personal albums, construct requests around them, and review the target photos and completion criteria. CamAct comprises 400 tasks covering communication, organization, and planning across 20 users and 15,606 photos, with a human-reviewed evaluation rubric for each task. Completing these tasks requires an agent to select relevant photos, keep its choices aligned with the user's requirements, and check the outcomes of its actions. With this in mind, we introduce CAMACT-CLAR, an agent harness that tracks candidate photos, changes in user requirements, and action receipts returned by tools after each interaction to guide the next step. With DeepSeek Flash as the agent model, it achieves a Pass Rate of 69.25%, outperforming the strongest agent harness by 10.75 percentage points while using fewer tokens than agent harnesses.
