---
title: "Teaching neural decoders with language"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12921"
tags: ["LaS", "神经解码", "语言监督"]
---

# Teaching neural decoders with language

提出以语言作为监督LaS，将神经特征与自然语言类别描述对齐并用文本原型预测，语音解码准确率较类别标签监督最高提升17.15个百分点。

[阅读原文](https://arxiv.org/abs/2610.12921)

## 内容

arXiv:2610.12921v1 Announce Type: new
Abstract: Brain-computer interfaces decode neural activity, yet class-label supervision (CLS) leaves relationships among classes implicit. We propose Language as Supervision (LaS), which aligns neural features with natural-language class descriptions through learned projections and predicts classes using candidate text prototypes. We evaluate seven encoder architectures with independently trained models for visual, motor, and speech decoding from scalp and intracranial recordings. LaS improves speech-decoding accuracy by up to 17.15~pp over matched CLS baselines. Its representations support candidate-set reuse and label-supervised subject and session adaptation, while LaS enables conditional unseen-frequency decoding in steady-state visual evoked potential (SSVEP) responses. Correct class-description correspondence supports this generalization, and dual-sided attribution visualization shows neural and textual contributions to the same class-matching score. These findings suggest that text descriptions can serve as general-purpose references for learning and interpretation in neural decoding.
