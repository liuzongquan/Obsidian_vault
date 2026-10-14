---
title: "When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.28438"
tags: ["自训练崩溃", "代码LLM", "递归微调"]
---

# When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs

研究代码LLM的递归自训练，发现所有递归方案均低于起点，AI自评门会退化为橡皮图章式数据筛选。

[阅读原文](https://arxiv.org/abs/2606.28438)

## 内容

arXiv:2606.28438v2 Announce Type: replace-cross
Abstract: Recursive self-training can degrade neural generative models when generated data is reused without fresh human data or external quality control. We study this risk in code LLMs, where AI-generated code can enter real repositories, later become training data, and create a repository-scale self-training loop. While software development traditionally interrupts this loop through pull-request review, tests, compilation, and human approval, AI coding tools now produce code faster than humans can review it, and code review itself is increasingly automated by AI systems. We therefore compare three recursive fine-tuning regimes: no review, human-style exogenous-gate review using model-independent filters such as compilation and static quality checks, and AI-self-gate review using the code LLM's own signals such as perplexity and binary self-scoring. Across multiple code LLMs and benchmarks, every tested recursive regime falls below its own starting point; exogenous filters preserve executable validity and sometimes reduce decline, while AI-self-gate filters can look strong early but later lose their filtering effect. In the clearest case, the binary self-gate enters a rubber-stamp regime where acceptance scores rise while benchmark correctness falls. We explain this behavior by formulating review as gated distributional reweighting, proving that AI self-gating degenerates to ungated self-training under a self-confirming acceptance condition, and giving a spectral analysis of representation-level covariance concentration under recursive retraining. These results suggest that stable recursive code LLM training requires exogenous verification rather than model-coupled self-review.
