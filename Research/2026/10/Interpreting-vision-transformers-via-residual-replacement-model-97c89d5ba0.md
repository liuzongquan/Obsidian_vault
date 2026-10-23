---
title: "Interpreting vision transformers via residual replacement model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.17401"
tags: ["ViT可解释性", "稀疏自编码器", "残差替换"]
---

# Interpreting vision transformers via residual replacement model

用稀疏自编码器提取ViT全层6.6K特征并提出残差替换模型，生成忠实精简电路并用于去偏。

[阅读原文](https://arxiv.org/abs/2509.17401)

## 内容

arXiv:2509.17401v2 Announce Type: replace-cross
Abstract: How do vision transformers (ViTs) represent and process the world? This paper addresses this long-standing question through the first systematic analysis of 6.6K features across all layers, extracted via sparse autoencoders, and by introducing the residual replacement model, which replaces ViT computations with interpretable features in the residual stream. Our analysis reveals not only a feature evolution from low-level patterns to high-level semantics, but also how ViTs encode curves and spatial positions through specialized feature types. The residual replacement model scalably produces a faithful yet parsimonious circuit for human-scale interpretability by significantly simplifying the original computations. As a result, this framework enables intuitive understanding of ViT mechanisms. Finally, we demonstrate the utility of our framework in debiasing spurious correlations.
