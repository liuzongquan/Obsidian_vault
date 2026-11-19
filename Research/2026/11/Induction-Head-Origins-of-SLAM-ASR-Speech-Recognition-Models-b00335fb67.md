---
title: "Induction Head Origins of SLAM-ASR Speech Recognition Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24721"
tags: ["SLAM-ASR", "归纳头", "语音识别"]
---

# Induction Head Origins of SLAM-ASR Speech Recognition Models

分析SLAM-ASR内部机制，发现其依赖冻结语言模型的归纳头及差分注意力头对，可用于提升噪声下转写质量。

[阅读原文](https://arxiv.org/abs/2611.24721)

## 内容

arXiv:2611.24721v1 Announce Type: new
Abstract: What makes a small trained map from encoder states to the embedding space of a frozen language model sufficient for competitive speech recognition? The premise of the SLAM-ASR architecture is that a frozen language model possesses linguistic knowledge rich enough to perform the recognition task. This assumption, while reasonable, provides little insight into the mechanisms underlying these models. We therefore seek the concrete internal structures on which they rely. This work shows that SLAM-ASR models rely on induction heads of the frozen language model: the same heads that copy repeated token sequences in text are also important for mapping speech embeddings to transcript tokens. Moreover, we find pairs of heads that behave as a constrained form of differential attention, cancelling attention noise and sharpening attention onto the previously generated word. Finally, we show how induction heads could be used to improve transcription quality under noisy audio.
