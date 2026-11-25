---
title: "UniCon: Unified Framework for Efficient Contrastive Alignment via Kernels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16678"
tags: ["UniCon", "对比对齐", "核方法"]
---

# UniCon: Unified Framework for Efficient Contrastive Alignment via Kernels

提出UniCon核化统一框架，为线性与非线性编码器提供对比对齐闭式全局解。

[阅读原文](https://arxiv.org/abs/2604.16678)

## 内容

arXiv:2604.16678v1 Announce Type: cross
Abstract: Contrastive objectives power state-of-the-art multimodal models, but their training remains slow, relying on long stochastic optimization. We propose a Unified Framework for Efficient Contrastive Alignment via Kernels (UniCon), which spans linear and nonlinear encoders as well as one-to-one and many-to-many alignments. At its core, UniCon introduces the contrastive similarity weight matrix $S(\gamma)$, which enables closed-form global solutions that provably replace minibatch back-propagation with exact updates. Through the lens of reproducing kernel Hilbert spaces (RKHS), UniCon provides a kernelized perspective that unifies contrastive alignment and reveals its connection to spectral methods. To validate the theory, we conduct experiments on synthetic, unimodal, multimodal, and zero-shot tasks, demonstrating that UniCon achieves substantial efficiency gains while preserving generality and strong empirical performance.
