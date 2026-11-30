---
title: "What Survives the Reset: Induction Circuits in Natural-Language Pre-Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35333"
tags: ["归纳电路", "预预训练", "机制可解释性"]
---

# What Survives the Reset: Induction Circuits in Natural-Language Pre-Pretraining

通过电路移植实验表明自然语言预预训练带来的数据效率优势由可迁移归纳电路承载，且该优势随预训练延长至3亿词后消失。

[阅读原文](https://arxiv.org/abs/2611.35333)

## 内容

arXiv:2611.35333v1 Announce Type: new
Abstract: Pre-pretraining on synthetic data, such as formal languages, has been reported to improve the data efficiency of subsequent language model training, but what transfers, and for how long, is poorly understood. We address this by dissecting one clear transfer early in pretraining: even when embeddings, LM head and tokenizer are reset between stages, natural-language pre-pretraining, and to a lesser degree part-of-speech sequences, gives a much larger advantage over random initialization than the formal language Shuffle-Dyck. We show that this advantage is carried by a transferred induction circuit. After 30M words of pretraining, grafting only this circuit into a random model recovers ~80% of the full gain, re-drawing it in the pre-pretrained model removes almost all of it, and a hand-built circuit with no language-specific information recovers all of it. The advantage fades as the baseline forms its own circuit, and by 300M words of pretraining the best Shuffle-Dyck donor is the better prior. Our results provide a clear case of transferred computation, show that pre-pretraining benefits can vanish with longer pretraining, and suggest that understanding the mechanisms pre-pretraining instills may be necessary to predict benefit type and duration.
