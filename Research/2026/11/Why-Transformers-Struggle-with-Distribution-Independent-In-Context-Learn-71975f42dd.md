---
title: "Why Transformers Struggle with Distribution-Independent In-Context Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.03503"
tags: ["ICL", "分布偏移", "Transformer"]
---

# Why Transformers Struggle with Distribution-Independent In-Context Learning

发现Transformer上下文学习在无噪多项式回归分布偏移下显著退化，并归因于输出饱和与注意力集中。

[阅读原文](https://arxiv.org/abs/2502.03503)

## 内容

arXiv:2502.03503v4 Announce Type: replace-cross
Abstract: With in-context learning (ICL), transformer models adapt to new tasks from illustrative examples at inference time without updating their parameters. A common interpretation is that transformers implement implicit learning algorithms in their forward pass. We test this interpretation and ICL capability under distribution shift in noiseless polynomial regression, where the context uniquely determines the target function. Models that are near-perfect in distribution exhibit sharp performance degradation under shifts in the input or target-function distribution. This behavior persists across polynomial degrees and multiple training interventions, and in higher-dimensional nonlinear regression. We identify two architectural mechanisms that explain this breakdown: output saturation at finite boundary values linked to final normalization, and attention concentration on a small subset of the context, which can limit context-dependent adaptation required for ICL. Controlled experiments, architectural ablations, targeted interventions, and theoretical analysis provide strong evidence for both mechanisms and their consequence: strong in-distribution ICL does not imply distribution-independent ICL, which calls for caution when using ICL instead of explicit retraining or adaptation under distribution shift.
