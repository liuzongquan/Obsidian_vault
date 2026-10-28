---
title: "SELF: A Robust Singular Value and Eigenvalue Approach for LLM Fingerprinting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.03620"
tags: ["SELF", "模型指纹", "权重取证"]
---

# SELF: A Robust Singular Value and Eigenvalue Approach for LLM Fingerprinting

提出基于注意力权重奇异值与特征值分解的LLM指纹方案，抗量化、剪枝与微调攻击。

[阅读原文](https://arxiv.org/abs/2512.03620)

## 内容

arXiv:2512.03620v2 Announce Type: replace-cross
Abstract: Safeguarding the Intellectual Property (IP) of Large Language Models (LLMs) against model theft represents a critical challenge in contemporary AI research. Although fingerprinting is essential for establishing forensic evidence for model derivation, existing methods are susceptible to false claim attacks, weight manipulations, or high false positive rates, undermining their utility. To overcome these limitations, we propose SELF, \rev{a novel intrinsic weight-based fingerprinting scheme tailored for robust IP forensics via adversarial model lineage verification}. SELF eliminates dependency on input and inherently resists false claims, achieving robust \rev{provenance detection} through unique, scalable and transformation-invariant fingerprint extraction via singular value and eigenvalue decomposition of LLM attention weights. Experimental results demonstrate that SELF maintains high IP infringement detection accuracy while significantly outperforming state-of-the-art baselines in reducing false positives and showing strong robustness against various downstream modifications, including quantization, pruning, and fine-tuning attacks. Our code is available at https://github.com/HanxiuZhang/SELF\_v4.
