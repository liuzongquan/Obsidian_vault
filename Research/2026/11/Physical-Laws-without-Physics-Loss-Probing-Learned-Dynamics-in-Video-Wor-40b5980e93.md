---
title: "Physical Laws without Physics Loss? Probing Learned Dynamics in Video World Models through Forced Response"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25626"
tags: ["视频世界模型", "物理规律", "受迫响应"]
---

# Physical Laws without Physics Loss? Probing Learned Dynamics in Video World Models through Forced Response

用非线性受迫响应实验探测视频世界模型是否学到物理动力学，六个骨干均复现线性与高阶响应。

[阅读原文](https://arxiv.org/abs/2611.25626)

## 内容

arXiv:2611.25626v1 Announce Type: new
Abstract: Do video world models learn physical laws without a physics loss, or merely imitate motion? Overall motion and appearance scores cannot settle it. We investigate this through nonlinear forced response: an excitation shakes the support of a suspended object. We introduce dual visual-numeric conditioning and adapt six image-to-video backbones to predict this motion using only the flow-matching loss. Wan predicts motion accurately and generalizes to unseen excitations, objects, poses, and scenes. Counterfactual tests suggest capabilities beyond replaying training videos. But what laws have they learned? We design three tiers of tests using Taylor expansions of the dynamics and geometry. All six reproduce the linear response, including resonance; five capture higher-order dynamics, including nonlinear softening. Remarkably, softening is barely present in training: only 0.74% of the swing's squared displacement. Extensions to a double pendulum and a rocking block show sustained dynamics are learned more faithfully than brief impacts. Yet learned dynamics may fail to appear when state estimation or propagation goes wrong. We turn these tests and findings into strategies to improve video training and generation.
