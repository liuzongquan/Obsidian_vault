---
title: "From Words to Hues: How LLM Representations Align with Human Colour-Naming Geometry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01703"
tags: ["颜色命名", "LLM表征", "RS分析"]
---

# From Words to Hues: How LLM Representations Align with Human Colour-Naming Geometry

研究纯文本LLM是否编码人类颜色命名几何，发现Llama-3.1与Qwen-2.5上层表征与人类相似矩阵对齐，并部分恢复色相环结构。

[阅读原文](https://arxiv.org/abs/2612.01703)

## 内容

arXiv:2612.01703v1 Announce Type: new
Abstract: Colour provides a controlled domain for testing whether text-only language models recover structure derived from human colour perception without direct visual grounding. Colour naming data mapped onto a well-characterised perceptual space provide empirical estimates of colour-category similarity. We ask whether language models encode not only direct colour-word associations but also human colour-naming geometry. We study compact colour lexicons for British English (32 terms), Spanish (31), and French (27), extracting layer-wise hidden states from instruction-tuned Llama-3.1 and Qwen-2.5 models at 7-8B and 70-72B scales. For each term, models generate five related colour names (lexical neighbours), whose token-level hidden states are averaged into a lexical-neighbourhood centroid. Representational Similarity Analysis against human-derived similarity matrices shows consistent upper-layer alignment. Label-permutation and cross-colour scrambling controls show that this alignment depends on the correct colour-term correspondence. Multidimensional scaling and Procrustes alignment show partial recovery of hue-circle geometry. Basic colour terms show stronger global alignment and more stable circular ordering, while non-basic terms retain weaker but structured hue relations. Hue-sorting probes provide complementary evidence that the recovered structure is partly accessible in model outputs. Overall, the hidden-state geometry of model-generated lexical neighbourhoods partially recovers human colour-naming geometry, which is itself grounded in perceptual colour space.
