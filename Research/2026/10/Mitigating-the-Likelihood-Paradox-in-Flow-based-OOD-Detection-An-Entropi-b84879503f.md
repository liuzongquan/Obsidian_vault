---
title: "Mitigating the Likelihood Paradox in Flow-based OOD Detection: An Entropic Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.09581"
tags: ["SPEM", "流模型OOD", "熵操纵"]
---

# Mitigating the Likelihood Paradox in Flow-based OOD Detection: An Entropic Perspective

提出免训练SPEM方法，通过语义比例熵操纵缓解流模型OOD检测中的似然悖论，并给出理论下界。

[阅读原文](https://arxiv.org/abs/2602.09581)

## 内容

arXiv:2602.09581v2 Announce Type: replace-cross
Abstract: Deep generative models that can tractably compute input likelihoods, including normalizing flows, often assign unexpectedly high likelihoods to out-of-distribution (OOD) inputs. We mitigate this paradox from an entropic perspective with Semantic Proportional Entropy Manipulation (SPEM), a training-free procedure that applies stronger perturbations to inputs less similar to an in-distribution (ID) memory bank. We derive theoretical lower bounds showing that this entropy gap increases the expected log-likelihood difference in favor of the ID, and experiments on standard benchmarks show that this manipulation realigns the likelihood ordering with human intuition. Strikingly, this realignment persists even when the flow is given only visually meaningless noise instead of the original input, and we analyze this phenomenon theoretically to characterize the conditions under which it occurs.
