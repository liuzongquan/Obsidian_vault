---
title: "Decision 1.0: Towards Open Decision Foundation Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18629"
tags: ["Decision 1.0", "决策模型", "Lux-9B"]
---

# Decision 1.0: Towards Open Decision Foundation Models

论文发布开放权重决策模型Decision 1.0，Lux-9B在显式决策和推理任务上分别达84.17%和91.25%。

[阅读原文](https://arxiv.org/abs/2611.18629)

## 内容

arXiv:2611.18629v1 Announce Type: new
Abstract: Intelligent software needs reusable judgments inside its control flow: selecting an action, testing a condition, or assessing evidence against a rubric. We present Decision 1.0, an open-weight family that turns textual state and runtime-defined questions into typed probability distributions. Its Choice, Noul, and Score interface lets applications specify outcomes at inference time and compose predictions into agents and workflows. Each question produces its candidate distribution without autoregressive text generation. Six models cover bidirectional encoder and causal decoder architectures, including a workflow specialist. Training draws on verifiable tasks, natural-language annotations, and workflow adaptation. On a common decision benchmark, Lux-9B achieves 84.17\% on explicit decisions and 91.25\% on inference, with a weighted overall score of 77.22\%. Results also expose gaps in composition, transfer, and probability calibration. Released weights and inference code provide a basis for developing decision models as reusable components of software.
