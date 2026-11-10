---
title: "HaloProbe: Bayesian Detection and Mitigation of Object Hallucinations in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.06165"
tags: ["HaloProbe", "物体幻觉", "贝叶斯检测"]
---

# HaloProbe: Bayesian Detection and Mitigation of Object Hallucinations in Vision-Language Models

提出HaloProbe贝叶斯框架，检测并非侵入式缓解视觉语言模型物体幻觉。

[阅读原文](https://arxiv.org/abs/2604.06165)

## 内容

arXiv:2604.06165v3 Announce Type: replace
Abstract: Large vision-language models can produce object hallucinations in image descriptions, highlighting the need for effective detection and mitigation strategies. Prior work commonly relies on the model's attention weights on visual tokens as a detection signal. We reveal that coarse-grained attention-based analysis is unreliable due to hidden confounders, specifically token position and object repetition in a description. This leads to Simpson's paradox: the attention trends reverse or disappear when statistics are aggregated. Based on this observation, we introduce HaloProbe, a Bayesian framework that factorizes external description statistics and internal decoding signals to estimate token-level hallucination probabilities. HaloProbe uses balanced training to encourage learning from internal evidence and combines it with a learned prior over external features to recover the true posterior. While intervention-based mitigation methods often degrade utility or fluency by modifying models' internals, we use HaloProbe as an external scoring signal for non-invasive mitigation. Our experiments show that HaloProbe-guided decoding reduces hallucinations more effectively than state-of-the-art intervention-based methods while preserving caption utility and linguistic fluency.
