---
title: "Alignment Imprint: Zero-Shot AI-Generated Text Detection via Provable Preference Discrepancy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16923"
tags: ["LAPD", "AI文本检测", "对齐印记"]
---

# Alignment Imprint: Zero-Shot AI-Generated Text Detection via Provable Preference Discrepancy

论文从理论上推导对齐留下的分布印记，提出加权统计量LAPD做零样本AI文本检测，实验中相对最强基线提升45.82%。

[阅读原文](https://arxiv.org/abs/2604.16923)

## 内容

arXiv:2604.16923v2 Announce Type: replace
Abstract: Detecting AI-generated text is an important but challenging problem. Existing likelihood-based detection methods are often sensitive to content complexity and may exhibit unstable performance. In this paper, our key insight is that modern Large Language Models (LLMs) undergo alignment (including fine-tuning and preference tuning), leaving a measurable distributional imprint. We theoretically derive this imprint by abstracting the alignment process as a sequence of constrained optimization steps, showing that the log-likelihood ratio can naturally decompose into implicit instructional biases and preference rewards. We refer to this quantity as the Alignment Imprint. Furthermore, to mitigate the instability in high-entropy regions, we introduce Log-likelihood Alignment Preference Discrepancy (LAPD), a standardized information-weighted statistic based on alignment imprint. We provide statistical guarantee that alignment-based statistics dominate Fast-DetectGPT in performance. We also theoretically show that LAPD strictly improves the unweighted alignment scores when the aligned and base models are close in distribution. Extensive experiments show that LAPD achieves an improvement 45.82% relative to the strongest existing baselines, yielding large and consistent gains across all settings.
