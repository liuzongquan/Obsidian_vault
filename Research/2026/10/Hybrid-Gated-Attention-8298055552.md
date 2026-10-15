---
title: "Hybrid Gated Attention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.11805"
tags: ["HyGA", "门控注意力", "低秩分解"]
---

# Hybrid Gated Attention

提出混合门控注意力框架HyGA，融合元素级与头级门控并引入低秩分解与可学习注意力汇，实验表明训练损失与多下游任务优于门控注意力。

[阅读原文](https://arxiv.org/abs/2608.11805)

## 内容

arXiv:2608.11805v2 Announce Type: replace
Abstract: Gated attention is an effective approach to mitigate attention sinks and enhance the representational capacity of attention. To further extend its effectiveness-efficiency Pareto frontier, we propose a Hybrid Gated Attention (HyGA) framework that contains three types of gating strategies. Specifically, these gates leverage diverse information from multiple stages of attention, and collaboratively build element-wise/head-wise gating from multiple perspectives, capturing intra-head and cross-head information interactions. Through our hybrid gating components, HyGA could provide multi-source modulation signals, enabling more comprehensive control over information flow and improving the representational capacity of attention. We also introduce low-rank matrix decomposition and learnable attention sink to further enhance training efficiency and stability. In experiments, we evaluate HyGA on widely-used benchmarks based on different backbones. The experimental results show that our HyGA comprehensively improves both training loss and various downstream performances compared with Gated attention. HyGA has also been verified to achieve the best performance at different computation costs, with comprehensive model analyses for better understanding. The proposed HyGA sheds light on a more effective, efficient, and stable attention mechanism.
