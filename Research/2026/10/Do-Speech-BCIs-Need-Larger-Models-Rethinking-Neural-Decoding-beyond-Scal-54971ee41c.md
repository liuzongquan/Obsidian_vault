---
title: "Do Speech BCIs Need Larger Models? Rethinking Neural Decoding beyond Scaling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23175"
tags: ["语音BCI", "BEST", "神经解码"]
---

# Do Speech BCIs Need Larger Models? Rethinking Neural Decoding beyond Scaling

论文提出BEST两阶段语音BCI解码，仅用3.85%参数在Brain-to-Text 2024达6.19% WER。

[阅读原文](https://arxiv.org/abs/2610.23175)

## 内容

arXiv:2610.23175v1 Announce Type: new
Abstract: Recent speech brain-computer interfaces (BCIs) increasingly rely on large models and complex multi-stage pipelines for neural decoding. However, in speech BCI, where training data are scarce, noisy, and expensive to collect, the benefits of model scaling remain unclear. This work revisits a fundamental question: are large models truly necessary for accurate neural decoding? We propose BEST (Brain-Encoding-Speech-Text), a two-stage framework for efficient neural-to-text decoding. Instead of relying on large generative models or phoneme-centric pipelines, BEST introduces hierarchical intermediate representations and a compact speech-oriented decoder that directly maps neural activity to text. This design preserves essential structure while significantly reducing computational cost, enabling robust generalization in low-resource settings and practical deployment under constrained resources. On the Brain-to-Text '24 and '25 benchmarks, BEST achieves word error rates (WERs) of 6.19% and 1.62%, respectively, using only 3.85% of the parameters required by comparable methods. Beyond these results, we provide three key insights: (1) decoder scaling yields non-monotonic gains; (2) cross-modal alignment is more critical than model size; and (3) overfitting degards sequence-level performance. Representation analysis further reveals a consistent neural-audio-text alignment pathway.
