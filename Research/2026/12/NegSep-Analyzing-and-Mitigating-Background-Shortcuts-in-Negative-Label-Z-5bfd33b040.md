---
title: "NegSep: Analyzing and Mitigating Background Shortcuts in Negative-Label Zero-Shot OOD Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01162"
tags: ["NegSep", "OOD检测", "CLIP"]
---

# NegSep: Analyzing and Mitigating Background Shortcuts in Negative-Label Zero-Shot OOD Detection

分析负标签零样本OOD检测中的背景捷径问题，提出免训练框架NegSep分离背景与非背景负标签并独立归一化打分。

[阅读原文](https://arxiv.org/abs/2612.01162)

## 内容

arXiv:2612.01162v1 Announce Type: new
Abstract: Vision-language models (VLMs), such as CLIP, have shown strong capabilities in zero-shot out-of-distribution (OOD) detection. However, negative-label-based approaches remain vulnerable to background shortcuts, where contextual cues spuriously attract OOD images toward in-distribution (ID) labels. We analyze this failure by examining the semantic composition of the negative label space and how heterogeneous negative evidence is jointly scored. Based on this analysis, we propose NegSep, a training-free framework that separates negative labels into background-related and non-background subsets and evaluates them through independently normalized scoring branches. Shortcut-prone subset and branch-level analyses show that background-related negative evidence provides complementary OOD signals for shortcut-induced false ID acceptances. Experiments across multiple OOD benchmarks demonstrate that NegSep substantially improves robustness under background shortcuts while remaining competitive on standard OOD benchmarks, without retraining, prompt tuning, or region-level supervision.
