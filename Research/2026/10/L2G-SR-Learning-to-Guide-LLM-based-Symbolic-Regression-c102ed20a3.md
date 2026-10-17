---
title: "L2G-SR: Learning to Guide LLM-based Symbolic Regression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20685"
tags: ["L2G-SR", "符号回归", "结构验证器"]
---

# L2G-SR: Learning to Guide LLM-based Symbolic Regression

论文提出 L2G-SR，用树编辑距离训练结构验证器引导 LLM 符号回归，在 LLM-SRBench 上取得最佳拟合与方程准确率。

[阅读原文](https://arxiv.org/abs/2610.20685)

## 内容

arXiv:2610.20685v1 Announce Type: new
Abstract: Symbolic regression searches for an equation that explains observed data. Numerical error is commonly used to guide the search, but it alone can favor an accurate surrogate over a candidate with the right structure. We propose L2G-SR, a framework for LLM-based symbolic regression that guides search with a learned structural verifier. We construct structural supervision signal using tree edit distance (TED), accounting for commutative operators and alternative expression forms. A verifier first aligns numerical observations with the formulas, then learns to score a candidate's structural similarity to the target formula. At search time, the target formula is hidden and the verifier complements numerical error in parent selection. An analyst then uses verifier feedback and diagnostic tools to propose revisions, which a generator converts into refined expressions. On LLM-SRBench, L2G-SR achieves state-of-the-art numerical fit, equation level accuracy and TED across the evaluated LLM backbones and domains. L2G-SR demonstrates the value of learned structural guidance for LLM-based symbolic regression.
