---
title: "Adaptive Look, Flexible Thought: Learning How and How Long to Think in Multimodal Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15810"
tags: ["L2T", "多模态推理", "快慢思考"]
---

# Adaptive Look, Flexible Thought: Learning How and How Long to Think in Multimodal Reasoning

提出统一推理框架L2T，通过模态感知路由奖励与难度感知快慢策略联合优化视觉感知与文本推理，吞吐提升1.7–3.6倍。

[阅读原文](https://arxiv.org/abs/2610.15810)

## 内容

arXiv:2610.15810v1 Announce Type: cross
Abstract: The introduction of long chain-of-thought (CoT) reasoning and external tools has substantially improved the performance of multimodal large language models (MLLMs) on general and reasoning tasks. However, existing fast-slow reasoning paradigms mainly regulate textual reasoning length, while visual computation introduced by external tools or visual tokens is often treated as an auxiliary component. This separation prevents MLLMs from jointly optimizing visual perception and textual reasoning. To address this issue, we propose L2T (adaptive Look, flexible Thought), a unified reasoning framework that jointly optimizes the form and depth of computation. L2T first discretizes tool-produced visual states into visual tokens, bringing visual perception and textual reasoning into a shared autoregressive space. Based on this unified representation, L2T introduces a modality-aware routing reward to select appropriate reasoning modes and a difficulty-aware fast-slow strategy to adapt reasoning depth according to task complexity. Experiments on general perception and reasoning-intensive tasks demonstrate the effectiveness of L2T. Compared with explicit tool-calling approaches, L2T maintains competitive performance while achieving 1.7--3.6 times higher throughput.
