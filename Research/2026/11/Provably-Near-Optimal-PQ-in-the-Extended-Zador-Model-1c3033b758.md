---
title: "Provably Near-Optimal PQ in the Extended Zador Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31579"
tags: ["PQ量化", "Zador", "EZPQ"]
---

# Provably Near-Optimal PQ in the Extended Zador Model

论文证明SVD是PQ最优预条件旋转，并提出EZPQ量化算法与失真下界证书。

[阅读原文](https://arxiv.org/abs/2611.31579)

## 内容

arXiv:2611.31579v1 Announce Type: new
Abstract: This paper investigates Product Quantization (PQ) Optimization with Gaussian data. It offers three key contributions (i) a proof that SVD is the optimal preconditioning rotation for PQ; (ii) a new Extended Zador (EZ) estimator of the $k$-means quantization cost that is accurate in low bit rates and low dimensions; and (iii) a novel segmentation algorithm based on 1-d bin packing of global bit allocations. The result is a simple algorithm (EZPQ) with strong approximation guarantees. It matches OPQ's empirical accuracy while providing a per-instance distortion lower bound certificate under the Gaussian EZ cost model. On typical real embedding spectra, EZPQ with 2 bits per coordinate is often certifiably within 1% of the optimum in this model. It also consistently achieves a lower reconstruction error than all random-rotation-based algorithms such as EDEN, E-RaBitQ, and TurboQuant.
