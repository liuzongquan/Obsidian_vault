---
title: "How much does pretraining contamination help time series foundation models?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35071"
tags: ["时间序列", "预训练污染", "Chronos"]
---

# How much does pretraining contamination help time series foundation models?

审计时间序列基础模型预训练污染，发现语料内与语料外窗口差异低于5.7%。

[阅读原文](https://arxiv.org/abs/2611.35071)

## 内容

arXiv:2611.35071v1 Announce Type: cross
Abstract: Time series foundation models are judged by their zero-shot accuracy on benchmark data, but their pretraining corpora come from the same public archives as the benchmarks. A benchmark series may have been seen in training (direct leakage), or series closely related to it may have been (indirect leakage). We ask how large a score difference either is associated with. Comparing with certainly unseen data does not answer this, since such data postdates the model and differs for other reasons, so we take two other routes. First, on daily rain-gauge records whose presence in the released Chronos training files we verify value by value, we compare in-corpus gauges with out-of-corpus gauges from the same network and years. Across four Chronos checkpoints the in-corpus windows are harder, not easier. After adjusting for a difference in intrinsic difficulty, the membership-associated gap is below 5.2% of token cross-entropy when stations are resampled and below 5.7% when nearby gauges are resampled together (one-sided 97.5% limits). Five checkpoints from three families that never listed these gauges show the same gap and, as a covariate-free control, bound it at 5.8%. Four loss-based membership scores and an adaptation probe detect nothing on this benchmark. Second, we plant windows in a training corpus at known doses and continue training six checkpoints from four families. Planted exact copies become detectable after 8 to 80 exposures, depending on the checkpoint and its training schedule, and not at all in Moirai; by our estimate from the published sampler, Chronos pretraining shows each day of these records in about one training crop and almost never a whole window. TimesFM is the only family whose planted near-duplicates and blends both pass the share test, and Chronos shows a weak blend signal at 320 exposures. On the benchmark we could audit, the membership-associated gap is small.
