---
title: "GFlowPO: Generative Flow Network as a Language Model Prompt Optimizer"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.03358"
tags: ["GFlowPO", "提示优化", "GFlowNet"]
---

# GFlowPO: Generative Flow Network as a Language Model Prompt Optimizer

提出GFlowPO，将提示搜索建模为潜变量后验推断，用离策略GFlowNet目标做样本高效探索并动态更新元提示，在少样本文本分类、指令归纳和问答任务上优于现有离散提示优化基线。

[阅读原文](https://arxiv.org/abs/2602.03358)

## 内容

arXiv:2602.03358v2 Announce Type: replace-cross
Abstract: Finding effective prompts for language models (LMs) is critical yet notoriously difficult: the prompt space is combinatorially large, rewards are sparse due to expensive target-LM evaluation. Yet, existing RL-based prompt optimizers often rely on on-policy updates and a meta-prompt sampled from a fixed distribution, leading to poor sample efficiency. We propose GFlowPO, a probabilistic prompt optimization framework that casts prompt search as a posterior inference problem over latent prompts regularized by a meta-prompted reference-LM prior. In the first step, we fine-tune a lightweight prompt-LM with an off-policy Generative Flow Network (GFlowNet) objective, using a replay-based training policy that reuses past prompt evaluations to enable sample-efficient exploration. In the second step, we introduce Dynamic Memory Update (DMU), a training-free mechanism that updates the meta-prompt by injecting both (i) diverse prompts from a replay buffer and (ii) top-performing prompts from a small priority queue, thereby progressively concentrating the search process on high-reward regions. Across few-shot text classification, instruction induction benchmarks, and question answering tasks, GFlowPO consistently outperforms recent discrete prompt optimization baselines.
