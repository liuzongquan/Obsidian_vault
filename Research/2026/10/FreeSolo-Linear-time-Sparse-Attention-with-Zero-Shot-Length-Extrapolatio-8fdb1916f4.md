---
title: "FreeSolo: Linear-time Sparse Attention with Zero-Shot Length Extrapolation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17191"
tags: ["FreeSolo", "稀疏注意力", "长度外推"]
---

# FreeSolo: Linear-time Sparse Attention with Zero-Shot Length Extrapolation

提出原生稀疏注意力FreeSolo，含线性时间FS-L与平衡树FS-B，零样本长度外推优于基线。

[阅读原文](https://arxiv.org/abs/2610.17191)

## 内容

arXiv:2610.17191v1 Announce Type: cross
Abstract: Linear-time sequence models typically store long-context information in a recurrent state. A fixed-size state limits how much information can be stored, while hybrid architectures that add full attention for better recall incur quadratic sequence cost. Alternatively, sparse attention with continued pretraining (CPT) can extend the effective context length. Generalization beyond the trained length remains challenging, however, and CPT can be costly. We introduce FreeSolo, a native sparse attention mechanism with a short-range sliding window branch and a long-range branch that selects keypoint cells for direct token attention. Its linear-time variant, FS-L, learns to prune the prefix before query-dependent selection through short CPT. FS-B searches balanced trees with $O(N\log^2 N)$ algorithmic cost including radix-sort construction. FreeSolo demonstrates better zero-shot length extrapolation than the baselines without long-context fine-tuning.
