---
title: "DUALVIEW: Leveraging Broad and Output-Specific Evidence for LLM-based Multi-Output Text Regression"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19206"
tags: ["DualView", "多输出回归", "参数高效"]
---

# DUALVIEW: Leveraging Broad and Output-Specific Evidence for LLM-based Multi-Output Text Regression

提出DualView用冻结LLM提取宽泛与输出特定表示做多输出回归，拟合参数少82至1842倍仍优于七种基线。

[阅读原文](https://arxiv.org/abs/2610.19206)

## 内容

arXiv:2610.19206v2 Announce Type: replace
Abstract: While work on LLM-based regression has largely focused on scalar prediction, multi-output text regression remains less explored. We present DualView, a parameter-efficient approach to leverage LLMs for multi-output text regression. DualView first extracts broad and output-specific representations from a frozen LLM, then uses a dual-branch architecture to produce the full score vector. Across five heterogeneous regression tasks and eight LLMs (up to 122B), DualView outperforms seven supervised regression baselines while requiring 82--1842 times fewer fitted parameters than the three strongest baselines. These improvements extend across individual output dimensions and persist even with limited training data. Notably, DualView using a smaller open-weight LLM can outperform unsupervised prediction with Gemini 3.1 Pro. Controlled ablations show that broad and output-specific evidence provide complementary predictive benefits, while lightweight shared predictors achieve strong performance with fewer trainable parameters.
