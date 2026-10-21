---
title: "Democratizing Tool Learning with Environments Fully Simulated by a Free 8B Language Model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17739"
tags: ["TRUSTEE", "工具调用", "模拟环境"]
---

# Democratizing Tool Learning with Environments Fully Simulated by a Free 8B Language Model

提出TRUSTEE用可小至8B的开源模型全模拟任务、用户、工具与评估，多数场景优于需外部资源的基线。

[阅读原文](https://arxiv.org/abs/2604.17739)

## 内容

arXiv:2604.17739v3 Announce Type: replace-cross
Abstract: Reinforcement learning has become a prevalent paradigm for training tool calling agents, which typically requires online interactive environments. Existing approaches either rely on training data with ground truth annotations or require advanced proprietary language models (LMs) to synthesize environments that remain fixed once created. In this work, we propose TRUSTEE, a cost-friendly method for training tool calling agents with dynamic environments fully simulated by open-source LMs that can be as small as 8B, including task generation, user simulation, tool simulation, and trajectory evaluation, paired with an adaptive curriculum learning mechanism that controls task difficulty dynamically. Our empirical results show that TRUSTEE outperforms baselines which require extra external resources in most cases. These confirm that, with a sufficiently sophisticated design, even simulated environments with a local 8B LM as the backbone could set a strong baseline for tool learning. We hope our proposed paradigm could democratize tool learning and inspire future research on environment scaling with limited resources.
