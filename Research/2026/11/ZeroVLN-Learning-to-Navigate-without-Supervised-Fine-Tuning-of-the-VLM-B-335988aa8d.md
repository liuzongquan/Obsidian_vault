---
title: "ZeroVLN: Learning to Navigate without Supervised Fine-Tuning of the VLM Brain"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26414"
tags: ["ZeroVLN", "视觉语言导航", "零SFT"]
---

# ZeroVLN: Learning to Navigate without Supervised Fine-Tuning of the VLM Brain

提出ZeroVLN慢快导航框架，无需导航域SFT，通过语义工具调用与闭环RL联合优化，优于SFT基线。

[阅读原文](https://arxiv.org/abs/2611.26414)

## 内容

arXiv:2611.26414v1 Announce Type: new
Abstract: Representative vision-language navigation (VLN) methods typically couple a vision-language model (VLM) brain with a learnable action head and fine-tune the VLM brain on navigation-domain data to predict geometric goals. However, such adaptation can substantially alter base VLM weights and degrade general visual capabilities. We introduce ZeroVLN, a slow-fast navigation framework that achieves effective navigation with zero navigation-domain SFT of the VLM brain. Rather than teaching the brain to predict geometric goals, we equip it with a semantic tool-calling interface for conveying movement decisions to an action expert in natural language. We first adapt the action expert to carry out these movement requests, then jointly improve the brain's movement decisions and the action expert's continuous execution through closed-loop reinforcement learning (RL). Trained on the same navigation episodes, ZeroVLN substantially outperforms representative SFT-based hierarchical VLN methods on standard VLN-CE (continuous environments) benchmarks, while inducing only minor changes to the brain's weights and largely preserving its general capabilities. To our knowledge, ZeroVLN is the first slow-fast VLN framework with zero navigation-domain SFT of the VLM brain, and the first to jointly optimize its slow and fast policies through closed-loop agentic RL in VLN-CE.
