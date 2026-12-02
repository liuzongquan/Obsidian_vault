---
title: "Residual Ordered Action Tokenization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00919"
tags: ["ROAT", "动作token化", "VLA"]
---

# Residual Ordered Action Tokenization

提出残差有序动作token化ROAT，用仿射残差量化恢复细节并保留前缀解码，仿真任务成功率较OAT提升9.5点。

[阅读原文](https://arxiv.org/abs/2612.00919)

## 内容

arXiv:2612.00919v1 Announce Type: new
Abstract: Action tokenization is essential for autoregressive policies in vision-language-action (VLA) models, serving as the critical interface between continuous control and discrete token sequences in robotic learning. Existing action tokenizers typically require generating the full sequence before decoding, sacrificing decoding flexibility. Ordered approaches such as Ordered Action Tokenization (OAT) address this by enabling progressive decoding and anytime inference. However, OAT relies on a single stage of finite scalar quantization, which inevitably loses fine action details. Simply expanding the vocabulary to compensate increases prediction difficulty and degrades policy performance. To overcome this limitation, we propose Residual Ordered Action Tokenization (ROAT), which enhances ordered action representations through residual refinement without enlarging the vocabulary. It combines Affine Residual Quantization to recover lost action details with Interleaved Pair Modeling to preserve anytime prefix decoding. Together, these designs substantially improve action reconstruction fidelity while retaining flexible autoregressive generation. Extensive experiments across four simulation benchmarks and two physical manipulation tasks show that ROAT achieves lower reconstruction error and outperforms existing baselines in task success rates, improving average simulation success by 9.5 percentage points over OAT. Moreover, these gains come with negligible parameter and computational overhead. Code and models are available at https://github.com/intcomp/roat.
