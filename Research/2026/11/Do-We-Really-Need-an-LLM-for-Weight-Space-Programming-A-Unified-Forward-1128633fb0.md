---
title: "Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34612"
tags: ["FWSP", "权重空间编程", "前向优化"]
---

# Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries

提出无需优化器LLM的前向权重空间编程框架FWSP，盲路由精确调度83.3%，Protected FisherGate补丁使HumanEval pass@1达84.2%。

[阅读原文](https://arxiv.org/abs/2611.34612)

## 内容

arXiv:2611.34612v2 Announce Type: replace
Abstract: Recent work on Weight-Space Programming demonstrates that large language models (LLMs) can edit neural weights without backpropagation, raising a fundamental question: is an LLM necessary for the underlying weight-space optimization itself? We introduce Forward Weight-Space Programming (FWSP), a deterministic, optimizer-LLM-free framework that turns forward observations into structured weight updates via two complementary analytic solvers: constrained analytic weight fitting (O1-O4) and protected subspace optimization (OrthGate, Protected FisherGate, and rank-r protected excision), orchestrated by automatic blind routing and paired verification with zero extra per-token compute. Across six modalities and twenty-three models (50K networks to 12B DiTs, 27B LLMs, and FP8 MoEs), blind routing reaches 83.3% exact dispatch vs. 33.3% for a 27B LLM agent with identical tools on 18 structured blind-dispatch trials. A math-calibrated Protected FisherGate patch achieves 84.2% HumanEval pass@1 (1K budget; 75.4 +/- 9.4% across 3/5 verified subsets; +14.6 pp over BF-512, -23.4% tokens), while layer-wise O4 multi-teacher synthesis reaches 70.30% 4-domain official average with zero backpropagation, competitive with RL distillation. Finally, we prove and verify two geometric boundaries, subspace entanglement and frozen representation span, where FWSP-localized LoRA bridges forward-only and gradient adaptation.
