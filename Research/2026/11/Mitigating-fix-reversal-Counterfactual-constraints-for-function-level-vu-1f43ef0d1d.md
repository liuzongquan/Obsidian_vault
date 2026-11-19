---
title: "Mitigating fix reversal: Counterfactual constraints for function-level vulnerability detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24489"
tags: ["CFVul", "漏洞检测", "fix reversal"]
---

# Mitigating fix reversal: Counterfactual constraints for function-level vulnerability detection

指出函数级漏洞检测存在修复反转，主因是长度捷径，提出CFVul用滑窗编码与长度约束，PrimeVul上PairRank达59.4%。

[阅读原文](https://arxiv.org/abs/2611.24489)

## 内容

arXiv:2611.24489v1 Announce Type: cross
Abstract: Function-level vulnerability detectors often exhibit fix reversal, assigning a higher vulnerability probability to a fixed version than to its vulnerable counterpart. Fixes usually lengthen functions, and larger length increases are associated with more severe reversal. Code-transformation experiments indicate that fix reversal mainly stems from a length shortcut: vulnerability probability increases with function length when content is fixed. We propose CFVul to address this problem. Sliding-window encoding covers complete functions, retaining fix information beyond the truncation boundary. During training, a content constraint encourages the vulnerable version to receive a higher vulnerability probability under a common length input. During inference, a length constraint averages vulnerability probabilities over fixed reference lengths, reducing the influence of actual length changes. On PrimeVul, CFVul achieves a fix-pair ranking metric, PairRank, of 59.4\%, exceeding the existing methods compared. For fixes that increase function length by more than 15\%, PairRank rises from CodeBERT's 25.8\% to 48.4\%. PairRank also improves in experiments with four additional models and three additional datasets. By weakening the length shortcut, CFVul reduces cases in which fixed versions receive higher vulnerability probabilities than vulnerable versions. It requires only existing fix pairs and applies to multiple pretrained code models, facilitating adoption in existing detectors.
