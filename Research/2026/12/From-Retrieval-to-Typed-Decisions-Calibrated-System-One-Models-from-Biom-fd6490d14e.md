---
title: "From Retrieval to Typed Decisions: Calibrated System One Models from Biomedical Sentence Encoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02486"
tags: ["sbert2s1", "生物医学编码器", "类型化决策"]
---

# From Retrieval to Typed Decisions: Calibrated System One Models from Biomedical Sentence Encoders

提出sbert2s1把检索训练的句向量编码器转为类型化决策模型，并发布BioDecide基准与24.3万条MEDLINE-S1标签。

[阅读原文](https://arxiv.org/abs/2610.02486)

## 内容

arXiv:2610.02486v2 Announce Type: replace-cross
Abstract: Typed decision models answer schema-constrained questions about a text in one forward pass and return probabilities meant to be thresholded. We ask whether biomedical sentence encoders trained for retrieval are good starting points for such models. We present sbert2s1, which converts Sentence-Transformers encoders into bi-encoder, cross-head (C) and prior-fused residual (PFR) decision models, together with BioDecide, a biomedical typed-decision suite, and MEDLINE-S1, 243k training decisions derived from NLM indexing. Across six parent-retriever pairs, retrieval training improves zero-shot matching of content-bearing options. After fine-tuning, its effect depends on the head: across five pairs and three training-set sizes, retrieval training significantly helps PFR, which keeps the retrieval prior, in 10 of 15 comparisons, but helps C in one and hurts it in five. A matched grid of two heads and five training objectives shows that C outperforms PFR under every objective, and that the released policy-gradient recipe trails cross-entropy by 2.5-3.0 points. The deficit appears to stem mainly from its reward normalisation, which inflates the noisy score-function term 3.6-15-fold; an unbiased leave-one-out estimator recovers most of the gap. After temperature scaling, no objective is clearly better calibrated than cross-entropy. In a low-label ablation on one encoder, a fixed cosine prior gave no consistent accuracy advantage over shuffled scores and underperformed the residual alone. Refitting temperatures after document filtering yielded a small loss in seen-task log likelihood and a small improvement on held-out tasks. We release the code, the MEDLINE-S1 labels and a model.
