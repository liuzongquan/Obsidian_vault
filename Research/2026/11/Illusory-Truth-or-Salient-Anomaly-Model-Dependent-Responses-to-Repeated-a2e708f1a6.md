---
title: "Illusory Truth or Salient Anomaly? Model-Dependent Responses to Repeated Poisoned Passages in RAG-Style Contexts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41012"
tags: ["RAG投毒", "重复文本", "SciFact"]
---

# Illusory Truth or Salient Anomaly? Model-Dependent Responses to Repeated Poisoned Passages in RAG-Style Contexts

论文用 BEIR SciFact 固定上下文比较四个模型，发现重复投毒段落的检测率影响因模型而异。

[阅读原文](https://arxiv.org/abs/2610.41012)

## 内容

arXiv:2610.41012v3 Announce Type: replace
Abstract: Repeated passages in retrieved evidence may influence how language models identify misinformation, even when those passages restate a single underlying claim rather than provide independent support. We compare four instruction-tuned models on 200 claims from the BEIR SciFact test split using paired, fixed seven-document contexts. The minority condition contains one poisoned document and six non-target documents, whereas the majority condition contains the original poisoned document, five paraphrases, and one non-target document. Poison detection rates increase from 45.5% to 66.0% for Apertus-8B and from 4.0% to 15.5% for Aya-Expanse-8B, but decrease from 80.0% to 47.5% for Mistral-Nemo and from 25.0% to 9.5% for Gemma-3-12B-IT. All four paired comparisons are statistically significant. These contrasting results suggest that repeated poisoned evidence does not affect all models in the same way. One possible interpretation is that repetition makes the poisoned claim more conspicuous to some models, potentially facilitating its detection, while other models may treat repeated formulations as reinforcing evidence, potentially reducing their ability to identify the poisoned claim. Although these interpretations require further investigation, the findings highlight the importance of model-dependent responses to repeated evidence in retrieval-augmented settings.
