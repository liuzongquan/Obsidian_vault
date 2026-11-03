---
title: "MSP-LLM: A Structured Large Language Model Framework for Inorganic Material Synthesis Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.07543"
tags: ["MSP-LLM", "材料合成", "前驱体预测"]
---

# MSP-LLM: A Structured Large Language Model Framework for Inorganic Material Synthesis Planning

提出结构化LLM框架将无机材料合成规划拆为前驱体预测与合成操作预测两阶段，实验显示在子任务与整体任务上均优于既有方法。

[阅读原文](https://arxiv.org/abs/2602.07543)

## 内容

arXiv:2602.07543v4 Announce Type: replace
Abstract: Material synthesis planning (MSP) remains a fundamental and underexplored bottleneck in AI-driven materials discovery, as it requires not only identifying suitable precursor materials but also designing coherent sequences of synthesis operations to realize a target material. Although several AI-based approaches have been proposed to address isolated subtasks of MSP, a methodology for solving the entire MSP task has yet to be established. We propose MSP-LLM, a structured LLM-based framework that formulates MSP as a two-stage process composed of two constituent subproblems: precursor prediction (PP) and synthesis operation prediction (SOP). Our approach introduces a discrete material class as an intermediate decision variable that organizes both tasks into a chemically consistent decision chain. For SOP, we further incorporate hierarchical precursor types as synthesis-relevant inductive biases and employ precursor constraint factorization that preserves precursor-related information in the autoregressive decoding state. Extensive experiments show that MSP-LLM consistently outperforms existing methods on both PP and SOP, as well as on the MSP task, demonstrating an effective and scalable framework with practical potential for autonomous MSP.
