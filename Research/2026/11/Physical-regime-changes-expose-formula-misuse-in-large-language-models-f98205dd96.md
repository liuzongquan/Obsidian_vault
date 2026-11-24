---
title: "Physical regime changes expose formula misuse in large language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28669"
tags: ["物理量纲", "公式误用", "RLVR"]
---

# Physical regime changes expose formula misuse in large language models

在72种物理机制上发现前沿LLM常超适用范围套用公式致准确率降13-57个百分点，SFT加RL可提升61个百分点。

[阅读原文](https://arxiv.org/abs/2611.28669)

## 内容

arXiv:2611.28669v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly employed for scientific computing across the Earth and environmental sciences, but problems in these fields often involve distinct physical regimes. LLMs may fail to recognize these regime-dependent constraints, applying formulas outside their domains of validity and producing plausible but physically incorrect results. We systematically investigate these failures through controlled experiments and assess whether post-training can improve regime-aware reasoning. Across 72 physical mechanisms, we find frontier LLMs frequently misapply formulas outside their regimes of validity, reducing accuracy by 13-57 percentage points. Reinforcement learning with verifiable rewards enables Qwen3.5-9B to match DeepSeek V4 Flash (284B) on regime-dependent tasks, but its effectiveness is limited by the formulas available in the base model. Combining supervised fine-tuning on a few worked examples with reinforcement learning improves accuracy by 61 percentage points, while distillation from a teacher supplied with the correct formula raises accuracy from 0% to 71%.
