---
title: "When Attention Goes Blind: Numerical Failure in ALiBi Positional Encodings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03994"
tags: ["ALiBi", "数值下溢", "位置编码"]
---

# When Attention Goes Blind: Numerical Failure in ALiBi Positional Encodings

发现ALiBi线性偏置下溢使部分注意力头失效，重训148M模型显示钳制修复不改变下游性能。

[阅读原文](https://arxiv.org/abs/2608.03994)

## 内容

arXiv:2608.03994v2 Announce Type: replace
Abstract: We identify a previously overlooked failure mode of ALiBi positional encoding: its linearly growing bias eventually underflows floating-point precision, which zeroes out a large fraction of attention weights and renders the affected attention heads partially blind. We analyze this failure mode, formalize the distance at which each head goes blind, and confirm its occurrence in pretrained ALiBi models. To assess its impact, we pretrain 148M-parameter decoder models with altered slopes and four mitigation strategies, individually and in combination. We find that preventing underflow by clamping leaves performance on downstream benchmarks and associative retrieval unchanged, indicating that underflow does not necessarily degrade ALiBi models. In contrast, log-scaled distances with explicit slopes substantially improve associative retrieval, especially beyond the training context. Based on these findings, we provide concrete recommendations on how to train models with ALiBi.
