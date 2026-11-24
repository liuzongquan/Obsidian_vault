---
title: "Naive Prompt Optimization: Rethinking the Need for Complex Prompt Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27266"
tags: ["NPO", "提示优化", "IFBench"]
---

# Naive Prompt Optimization: Rethinking the Need for Complex Prompt Search

提出单谱系轻量提示优化NPO，在IFBench与HotpotQA上以更少rollout达到或超过GEPA，且优化后提示可迁移到同族学生模型。

[阅读原文](https://arxiv.org/abs/2608.27266)

## 内容

arXiv:2608.27266v2 Announce Type: replace
Abstract: Efficiently improving autonomous agents across diverse tasks is central to accelerating recursive self-improvement (RSI) in agentic AI, with prompt optimization emerging as a promising approach capable of delivering performance gains comparable to those achieved by fine-tuning model weights, while reducing computational costs in both optimization and serving. However, recent developments increasingly favor unnecessarily complex prompt optimizers. We introduce Naive Prompt Optimization (NPO), a lightweight single-lineage method that iteratively revises prompts using a teacher model with rollout feedback. NPO achieves comparable or better performance than GEPA with fewer rollouts in IFBench and HotpotQA, and its advantage increases with stronger teacher models, suggesting that stronger teacher reasoning may partially substitute for optimizer-side search complexity. In interactive games, NPO remains broadly competitive with GEPA despite its much simpler mechanism, while GRPO still performs better on some tasks less amenable to prompt-only optimization. We also show that NPO-optimized prompts elicit similar performance improvements when applied verbatim to other student models, especially across models within the same family. Overall, our preliminary results show that simple, linear prompt optimization can rival substantially more sophisticated and complex search procedures.
