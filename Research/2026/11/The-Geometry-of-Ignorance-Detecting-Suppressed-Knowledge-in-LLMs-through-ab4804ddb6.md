---
title: "The Geometry of Ignorance: Detecting Suppressed Knowledge in LLMs through Activation Fragmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05272"
tags: ["anon-vectors", "知识检测", "卸载鲁棒性"]
---

# The Geometry of Ignorance: Detecting Suppressed Knowledge in LLMs through Activation Fragmentation

用概念查询与匿名改写的隐状态差向量几何一致性检测被抑制知识，十个指令微调模型上可可靠区分已知与未知。

[阅读原文](https://arxiv.org/abs/2611.05272)

## 内容

arXiv:2611.05272v1 Announce Type: new
Abstract: Evaluating whether a large language model (LLM) genuinely knows a concept remains a fundamental problem, since behavioral metrics can be fooled by suppression: a model that refuses to answer may still harbor recoverable knowledge. The framework measures the geometric coherence of \textit{anon-vectors}, the differences in hidden states between a concept-specific query and its anonymized paraphrase, and shows that genuine knowledge forms a tight, low-entropy cluster while ignorance forces geometric fragmentation. Across ten instruction-tuned LLMs from three model families, all fragmentation metrics reliably separate known from unknown concepts, and post-unlearning, fragmentation geometry correlates with adversarial recovery across four attack types and five unlearning algorithms, though the direction of that relationship is shown to depend on attack methodology. Furthermore, a layer-resolved analysis reveals that different adversarial mechanisms exploit this geometry at varying depths, with high attack-specific correlations that are invisible to behavioral evaluation. Together, these results constitute a single-phase, attack-free proxy for unlearning robustness that captures aspects of parametric knowledge inaccessible to output-level metrics. A reference implementation is available at https://github.com/AdarPeleg/geometry-of-ignorance
