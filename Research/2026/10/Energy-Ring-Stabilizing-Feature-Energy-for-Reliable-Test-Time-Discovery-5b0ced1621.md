---
title: "Energy Ring: Stabilizing Feature Energy for Reliable Test-Time Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14525"
tags: ["Energy Ring", "测试时发现", "能量间隙"]
---

# Energy Ring: Stabilizing Feature Energy for Reliable Test-Time Discovery

论文从能量视角分析测试时发现中已知与未知类能量间隙易塌缩的问题，提出Energy Ring稳定该间隙，显著提升TTD性能。

[阅读原文](https://arxiv.org/abs/2610.14525)

## 内容

arXiv:2610.14525v1 Announce Type: new
Abstract: Test-Time Discovery (TTD) aims to recognize known classes and detect novel ones while the model is already deployed, operating directly on a continual unlabeled test-time stream. Existing TTD methods are overly conservative, making known and unknown features collapse together and difficult to separate during test-time adaptation. In this paper, we revisit TTD from an energy perspective and find that the natural energy gap between known and unknown classes is unstable and easily collapses. We therefore propose Energy Ring to stabilize this gap by anchoring the two types of classes on separate energy rings. A lightweight adapter enlarges the norm-based gap while preserving known-class directions, and a perturbation consistency module forms compact clusters for unknown classes. During testing, energy-guided confidence weighting improves prediction, and a stability-based rectification mechanism corrects unreliable updates. Experimental results show that Energy Ring significantly improves TTD performance against existing TTD methods.
