---
title: "Explaining Navigation Decisions: Stage-Aware Visual Attribution for Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34028"
tags: ["视觉语言导航", "可解释性", "阶段感知归因"]
---

# Explaining Navigation Decisions: Stage-Aware Visual Attribution for Vision-Language Navigation

提出阶段感知归因框架，构建动作条件时序指令-视觉归因，缓解导航解释的阶段不敏感，并在Unitree G1验证。

[阅读原文](https://arxiv.org/abs/2610.34028)

## 内容

arXiv:2610.34028v1 Announce Type: new
Abstract: As Vision-Language Models (VLMs) increasingly enable robots to follow language instructions, understanding their navigation decisions becomes important for reliable deployment. Existing explainability methods overlook a key challenge in Vision-Language Navigation (VLN): evidence for the current action may be distributed across historical and current observations and associated with different instruction stages. We identify instruction-stage insensitivity, where existing methods produce similar explanations despite changes across different navigation stages. To address this issue, we propose a stage-aware attribution framework for VLN. We first construct action-conditioned temporal instruction--visual attributions across observations. These attributions are projected into instruction space to estimate stage associations, which guide the aggregation of relevant historical evidence for refining the current explanation. An instruction-guided spatial filter further suppresses isolated responses while preserving compact, instruction-relevant regions. Experiments across multiple VLN policies and benchmarks show improved attribution quality over existing methods. We further demonstrate that our method acts as a diagnostic tool for analyzing failure cases, and validate its applicability to real-world navigation on a Unitree G1 robot.
