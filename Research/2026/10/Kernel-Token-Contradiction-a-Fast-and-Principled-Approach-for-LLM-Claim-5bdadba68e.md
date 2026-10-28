---
title: "Kernel Token Contradiction: a Fast and Principled Approach for LLM Claim Uncertainty Quantification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.22506"
tags: ["KTC", "不确定性量化", "核方法"]
---

# Kernel Token Contradiction: a Fast and Principled Approach for LLM Claim Uncertainty Quantification

提出Kernel Token Contradiction做声明级不确定性量化，CPU上比交叉编码器GPU方法快8.2倍以上，多语言多模型表现持平或更优。

[阅读原文](https://arxiv.org/abs/2608.22506)

## 内容

arXiv:2608.22506v2 Announce Type: replace
Abstract: Claim-level Uncertainty Quantification (UQ) aims to mitigate the lack of reliability of Large Language Models (LLMs) by evaluating the factuality of each claim in their outputs. We introduce Kernel Token Contradiction (KTC), a lightweight approach to compute claim-level UQ under realistic white-box conditions. KTC represents the candidate tokens involved in LLM generation as a positive semi-definite kernel that integrates both the LLM's conditional distribution and a token contradiction score. We then use the Von Neumann entropy to quantify the uncertainty of this kernel. To estimate token contradiction, we develop a new approach based on frequency statistics from the Wikipedia corpus. Although CPU-only, our approach achieves over an 8.2x speedup compared to state-of-the-art GPU-accelerated methods based on cross-encoders, and over a 65x speedup compared to CPU-only methods with comparable performance. Our evaluation spans two benchmarks across four European languages and 16 different models. KTC not only matches the average performance of existing methods but also outperforms them in high-precision regimes. This combination of computational efficiency and accuracy makes real-time monitoring of LLM outputs practical in production.
