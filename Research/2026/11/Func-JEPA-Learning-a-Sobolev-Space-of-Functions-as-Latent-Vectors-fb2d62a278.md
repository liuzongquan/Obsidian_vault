---
title: "Func-JEPA: Learning a Sobolev Space of Functions as Latent Vectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19542"
tags: ["Func-JEPA", "Sobolev空间", "符号数学"]
---

# Func-JEPA: Learning a Sobolev Space of Functions as Latent Vectors

提出函数编码器Func-JEPA，潜空间近似Sobolev空间且微分为学习到的潜算子，冻结后复用于四类下游任务。

[阅读原文](https://arxiv.org/abs/2611.19542)

## 内容

arXiv:2611.19542v1 Announce Type: cross
Abstract: Pretraining an encoder once and reusing it across tasks is a widespread approach in vision and language. However, neural symbolic mathematics still trains a dedicated sequence-to-sequence model for each task, so that no representation of a function is shared. In this work, we propose the Function Joint-Embedding Predictive Architecture (Func-JEPA, abbreviated f-JEPA): an encoder of mathematical functions, pretrained on their symbolic form, whose latent space imitates the Sobolev space H^1 and in which differentiation is a learned latent operator. The norm of a latent is computed exactly from the function, whereas its direction is learned to match Sobolev angles. The frozen encoder is then reused by lightweight modules for decoding, composition, integration, and regression from samples. The representation and four downstream tasks are evaluated within and outside the pretraining distribution. f-JEPA recovers exact formulas from noisy samples more often than the compared symbolic-regression methods, whereas computer algebra and task-specific models remain stronger on standard integration and differential-equation benchmarks.
