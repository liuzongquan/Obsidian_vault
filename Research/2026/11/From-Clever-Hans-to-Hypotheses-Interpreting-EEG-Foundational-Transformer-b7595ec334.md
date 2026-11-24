---
title: "From Clever Hans to Hypotheses: Interpreting EEG Foundational Transformers with LRP"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11885"
tags: ["EEG基础模型", "LRP", "可解释性"]
---

# From Clever Hans to Hypotheses: Interpreting EEG Foundational Transformers with LRP

将注意力感知的LRP归因扩展到EEG基础Transformer，可验证模型决策并发现如眼动信号依赖等生物可解释线索。

[阅读原文](https://arxiv.org/abs/2605.11885)

## 内容

arXiv:2605.11885v2 Announce Type: replace
Abstract: Emerging foundation models (FMs) in electroencephalography (EEG) promise a path to scale deep learning in diagnostics and brain-computer interfaces despite data scarcity, yet their opaque nature remains a barrier to wider adoption. We investigate attention-aware Layer-wise relevance propagation (LRP) as a post-hoc attribution method for EEG-FMs, extending LRP's use on convolutional neural network (CNN)-based EEG models to the Transformer architectures that current FMs are based on. We find that LRP can both verify EEG-FM decisions and surface novel, biologically plausible hypotheses from them. In motor imagery, it unmasks 'Clever Hans' behavior where models prioritize task correlated ocular signals over the intended motor correlates. In a naturalistic paradigm for affect prediction, it reveals a recurring reliance on a central electrode cluster, suggesting a candidate sensorimotor signature of arousal. Though heatmap interpretation remains ambiguous in this complex domain, the results position LRP as a tool for both verification and exploration of EEG-FMs, a role that will grow in both importance and discovery potential as the underlying models mature.
