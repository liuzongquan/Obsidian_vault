---
title: "CaLR: Causal Latent Revision for Robust Diffusion Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.20981"
tags: ["CaLR", "扩散语言模型", "推理自校正"]
---

# CaLR: Causal Latent Revision for Robust Diffusion Reasoning

CaLR将推理重构为受限潜变量优化，用因果拓扑矩阵与隐式微分实现并行生成中的中间步骤自校正。

[阅读原文](https://arxiv.org/abs/2609.20981)

## 内容

arXiv:2609.20981v2 Announce Type: replace
Abstract: Autoregressive (AR) models suffer from local greediness, while diffusion language models (DLMs) often lack the strict causal structure required for reasoning. To combine the advantages and overcome the drawbacks of the dual, we propose Causal Latent Revision (CaLR), a framework that reformulates reasoning as constrained latent optimization. By adopting a causal topology matrix (CTM) from an expert model and implicit differentiation, CaLR performs gradient-guided ``thought revision" to enforce logical consistency, enabling dynamic self-correction of intermediate steps during parallel generation. Empirically, CaLR achieves SOTA DLM performance on complex benchmarks, surpassing strong AR baselines and demonstrating superior robustness in constrained tasks like Sudoku.
