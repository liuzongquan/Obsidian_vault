---
title: "From Associations to Activations: Comparing Behavioral and Hidden-State Semantic Geometry in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.00628"
tags: ["语义几何", "表征相似性", "17.5M试验"]
---

# From Associations to Activations: Comparing Behavioral and Hidden-State Semantic Geometry in LLMs

通过1700万+试次比较8个指令微调LLM的行为与隐藏状态语义几何，发现强制选择行为更对齐隐藏状态。

[阅读原文](https://arxiv.org/abs/2602.00628)

## 内容

arXiv:2602.00628v3 Announce Type: replace-cross
Abstract: We investigate the extent to which an LLM's hidden-state geometry can be recovered from its behavior in psycholinguistic experiments. Across eight instruction-tuned transformer models, we run two experimental paradigms -- similarity-based forced choice and free association -- over a shared 5,000-word vocabulary, collecting 17.5M+ trials to build behavior-based similarity matrices. Using representational similarity analysis, we compare behavioral geometries to layerwise hidden-state similarity and benchmark against FastText, BERT, and cross-model consensus. We find that forced-choice behavior aligns substantially more with hidden-state geometry than free association. In a held-out-words regression, behavioral similarity (especially forced choice) predicts unseen hidden-state similarities beyond lexical baselines and cross-model consensus, indicating that behavior-only measurements retain recoverable information about internal semantic geometry. Finally, we discuss implications for the ability of behavioral tasks to uncover hidden cognitive states.
