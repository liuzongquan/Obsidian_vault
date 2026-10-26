---
title: "Mitigating the Likelihood Paradox in Flow-based OOD Detection: An Entropic Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.09581"
tags: ["SPEM", "OOD检测", "归一化流"]
---

# Mitigating the Likelihood Paradox in Flow-based OOD Detection: An Entropic Perspective

提出免训练的语义比例熵操作SPEM，修正流模型对OOD输入似然异常偏高的问题。

[阅读原文](https://arxiv.org/abs/2602.09581)

## 内容

arXiv:2602.09581v2 Announce Type: replace-cross
Abstract: Deep generative models that can tractably compute input likelihoods, including normalizing flows, often assign unexpectedly high likelihoods to out-of-distribution (OOD) inputs. We mitigate this paradox from an entropic perspective with Semantic Proportional Entropy Manipulation (SPEM), a training-free procedure that applies stronger perturbations to inputs less similar to an in-distribution (ID) memory bank. We derive theoretical lower bounds showing that this entropy gap increases the expected log-likelihood difference in favor of the ID, and experiments on standard benchmarks show that this manipulation realigns the likelihood ordering with human intuition. Strikingly, this realignment persists even when the flow is given only visually meaningless noise instead of the original input, and we analyze this phenomenon theoretically to characterize the conditions under which it occurs.
