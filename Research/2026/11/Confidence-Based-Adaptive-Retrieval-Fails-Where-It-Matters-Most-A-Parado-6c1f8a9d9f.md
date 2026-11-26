---
title: "Confidence-Based Adaptive Retrieval Fails Where It Matters Most: A Paradox in Biomedical Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33210"
tags: ["自适应检索", "置信度校准", "生物医学QA"]
---

# Confidence-Based Adaptive Retrieval Fails Where It Matters Most: A Paradox in Biomedical Question Answering

评测置信度自适应检索在生物医学问答的表现，发现标准考题上校准良好但在专家级难题上AUROC仅0.506，始终检索更安全。

[阅读原文](https://arxiv.org/abs/2611.33210)

## 内容

arXiv:2611.33210v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used for biomedical question answering, but plausible incorrect answers remain a safety risk in clinical settings. Retrieval-augmented generation (RAG) can ground responses in medical literature, while confidence-based adaptive RAG retrieves only when the model appears uncertain. We evaluate this routing strategy on three biomedical QA benchmarks of increasing difficulty and compare models across a broad range of parameter scales. The results reveal a paradox: confidence is well calibrated (AUROC 0.78--0.89) on standard medical exam questions where retrieval adds little value (+2.4\% to -1.4\%), yet becomes \emph{near-random} (AUROC 0.506) on specialist-level questions where retrieval helps most (+11.2\%). Five uncertainty signals---first-token probability, margin, entropy, consistency-based sampling, and verbalized confidence---show the same failure pattern. Five post-hoc calibration correction strategies, including density-ratio reweighting and rank-preserving transformation, do not recover a useful routing signal on hard questions (best AUROC: 0.507). Cross-model comparison shows that larger parameter scale and higher base accuracy do not guarantee reliable confidence-based routing under specialist-domain difficulty shift. These findings challenge the premise of confidence-based adaptive RAG: in high-stakes biomedical settings, defaulting to always-retrieve is safer and more accurate than confidence-based routing when calibration on the target domain is unknown.
