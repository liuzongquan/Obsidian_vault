---
title: "Do Better Syllable Boundaries Improve Pure Spoken Language Models?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01115"
tags: ["语音语言模型", "音节边界", "低比特率"]
---

# Do Better Syllable Boundaries Improve Pure Spoken Language Models?

对比无监督与监督音节边界，发现边界质量并非冻结编码器语音模型瓶颈，低比特率下仍重要。

[阅读原文](https://arxiv.org/abs/2612.01115)

## 内容

arXiv:2612.01115v1 Announce Type: new
Abstract: Pure spoken language models are trained on discrete units from self-supervised speech encoders without text. Syllable-scale units have recently reduced sequence lengths and bitrates of spoken language models, while showing strong syntactic modeling performance. However, current unsupervised syllable boundaries still fall short of oracle alignments. We examine whether pursuing better boundary detection is worthwhile. We compare different strategies in a controlled pipeline: fixed-rate pooling, the unsupervised ZeroSyl method, a lightweight supervised predictor, and oracle forced alignments. Every system mean-pools the same self-supervised features within its segments, quantizes them, and trains a language model. Supervised and oracle boundaries follow true syllables more closely on clustering metrics. Downstream, however, unsupervised boundaries remain competitive, even leading on lexical probing tasks, with only modest oracle gains on syntax and narrative. Boundary quality is therefore not the bottleneck for frozen-encoder spoken language models. However, boundaries still matter at low bitrate: at roughly 50 bit/s, fixed-rate pooling trails on every probe. Higher-rate fixed pooling is competitive on lexical and narrative probes, though it still lags on syntax.
