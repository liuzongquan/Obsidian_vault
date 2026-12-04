---
title: "Shattered Compositionality: Counterintuitive Learning Dynamics of Transformers for Arithmetic"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.22510"
tags: ["技能组合", "算术推理", "学习动态"]
---

# Shattered Compositionality: Counterintuitive Learning Dynamics of Transformers for Arithmetic

发现Transformer学算术技能呈逆序或并行，源于相关性匹配，缩放与草稿监督均不能缓解。

[阅读原文](https://arxiv.org/abs/2601.22510)

## 内容

arXiv:2601.22510v4 Announce Type: replace-cross
Abstract: Large language models (LLMs) often achieve strong benchmark accuracy yet remain brittle under small distribution shifts. While recent mechanistic studies reveal the discrepancy between LLMs and humans in skill compositions, the learning dynamics of skill acquisition and the role of data distributions remain elusive. In this study, we train transformers on synthetic arithmetic tasks with black-box model-agnostic metrics for analyzing non-human skill compositions. We discover that transformers often acquire skills for arithmetic in reverse order or in parallel instead of human-like sequential rules--a phenomenon we refer to as shattered compositionality. To explain these behaviors, we provide evidence that correlational matching to the training data, rather than causal or procedural composition, shapes learning dynamics. As a consequence, this non-human acquisition creates competition between partially learned skills, producing characteristic mixing errors and weaker robustness under controlled distribution shifts. We further show that the same qualitative behavior persists in modern LLMs and is not mitigated by pure model scaling or scratchpad supervision. Our results highlight a mismatch between training-time skill acquisition and the human-like hierarchical compositions, with implications for reasoning reliability and out-of-distribution robustness.
