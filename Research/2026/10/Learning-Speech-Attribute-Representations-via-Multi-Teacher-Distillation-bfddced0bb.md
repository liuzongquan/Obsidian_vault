---
title: "Learning Speech Attribute Representations via Multi-Teacher Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21941"
tags: ["多教师蒸馏", "语音表征", "自监督"]
---

# Learning Speech Attribute Representations via Multi-Teacher Distillation

提出多属性多教师蒸馏框架，用共享SSL骨干与属性分支同时学习语义、说话人、语言与情感表征。

[阅读原文](https://arxiv.org/abs/2610.21941)

## 内容

arXiv:2610.21941v1 Announce Type: new
Abstract: Recent post-training approaches have shown that self-supervised speech encoders can be adapted to learn a single utterance-level speech attribute through knowledge distillation. In this work, we investigate whether a single speech encoder can simultaneously preserve multiple complementary utterance-level speech representations. We propose a multi-attribute multi-teacher distillation framework that learns semantic, speaker, language, and emotion representations from four frozen teacher models using a shared SSL backbone and attribute-specific branches. Experiments on multilingual semantic retrieval, speaker verification, language identification, and speech emotion recognition show that the proposed model achieves performance close to dedicated single-task students while requiring only a single shared encoder. Furthermore, the learned layer aggregation strategies reveal that different speech attributes naturally emerge at different depths of the SSL encoder, providing new insights into the organization of speech representations.
