---
title: "Modeling Bilingual Learning Through LLM Training: A Critical-Period Exploration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32997"
tags: ["关键期假说", "双语训练", "EWC"]
---

# Modeling Bilingual Learning Through LLM Training: A Critical-Period Exploration

论文用小规模GPT-2先后训练英语与德语/芬兰语，比较顺序训练与EWC下内部表征相似度变化，属初步探索。

[阅读原文](https://arxiv.org/abs/2611.32997)

## 内容

arXiv:2611.32997v2 Announce Type: replace
Abstract: Critical-period accounts of second-language (L2) acquisition suggest that the ability to learn a new language may depend on how easily previously acquired first-language (L1) knowledge can be modified. This exploratory computational study extends a neural language-model approach to critical-period effects by examining internal representations rather than behavior. A small two-layer GPT-2 model was trained on English and then on German (a relatively related L2) or Finnish (a relatively distant L2) through either Sequential training or Elastic Weight Consolidation (EWC), which limits change in parameters important for English. Mean-pooled hidden states for 20 held-out probe sentences per language were compared with those of the English-only model using cosine similarity at the embedding layer and two transformer layers after one and two L2 epochs. English similarity remained high in the transformer layers but became negative in the embedding layer. L2 similarity increased in the transformer layers, and German and Finnish differed more in the second transformer layer than in the first. EWC reduced Fisher-weighted parameter drift by about 6% but changed transformer-layer similarity by less than .001. With one training run per condition, these findings are preliminary.
