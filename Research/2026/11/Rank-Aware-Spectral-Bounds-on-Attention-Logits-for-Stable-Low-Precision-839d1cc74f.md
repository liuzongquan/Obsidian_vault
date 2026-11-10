---
title: "Rank-Aware Spectral Bounds on Attention Logits for Stable Low-Precision Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.18851"
tags: ["FP8训练", "注意力logits", "谱界"]
---

# Rank-Aware Spectral Bounds on Attention Logits for Stable Low-Precision Training

推导秩感知注意力logit集中不等式，给出FP8几何感知缩放，减少溢出并保持MMLU精度。

[阅读原文](https://arxiv.org/abs/2602.18851)

## 内容

arXiv:2602.18851v2 Announce Type: replace-cross
Abstract: Attention scores in transformers are bilinear forms $S\_{ij} = x\_i^\top M x\_j / \sqrt{d\_h}$ whose maximum magnitude governs overflow risk in low-precision training. We derive a rank-aware concentration inequality: when the interaction matrix $M = W^Q W^{K\top}$ has rank $r \ll d$, tail probabilities for $\max\_{i,j}|S\_{ij}|$ decay as $\exp(-d^{2}\alpha^{2}/(\gamma r))$ rather than $\exp(-d\alpha^{2})$, where $\gamma > 1$. For transformer attention where $r = d\_h$, this yields $8$ to $28\times$ tighter concentration than rank-agnostic bounds in modern architectures. We apply this result to FP8 training, deriving geometry-aware scale factors that provide principled overflow guarantees without observing activations. The method computes per-layer scales from the spectral norm $\|W^Q W^{K\top}\|\_2$ via implicit power iteration, includes a grouped query attention formulation that avoids key expansion, and remains compatible with fused attention kernels. Across GPT-2 XL to Llama-2-70B, geometry-aware scaling eliminates overflows in transient scenarios where delayed scaling fails, while achieving comparable downstream MMLU accuracy.
