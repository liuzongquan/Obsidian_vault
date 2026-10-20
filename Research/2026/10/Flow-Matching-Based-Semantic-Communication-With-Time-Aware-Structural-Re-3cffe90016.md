---
title: "Flow Matching-Based Semantic Communication With Time-Aware Structural Residual Injection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23922"
tags: ["语义通信", "Flow Matching", "残差注入"]
---

# Flow Matching-Based Semantic Communication With Time-Aware Structural Residual Injection

提出基于Flow Matching的语义通信框架，仅传提示嵌入与低维残差向量即可高保真重建图像。

[阅读原文](https://arxiv.org/abs/2610.23922)

## 内容

arXiv:2610.23922v1 Announce Type: cross
Abstract: Generative semantic communication (SemCom) enables low-bandwidth image transmission by reconstructing images from semantic descriptions. However, text-only schemes often suffer from poor structural fidelity due to the stochastic nature of generative models, while still requiring high transmission payload and inference latency. This letter proposes a dual-information-flow SemCom framework based on Flow Matching. At the transmitter, the most semantically matched prompt is selected from multiple candidate descriptions, while an ultra-low-dimensional structural residual velocity vector is extracted from the inversion trajectory of the original image. At the receiver, a Time-Aware Recursive Residual Injection (TARRI) network progressively releases structural corrections along the denoising trajectory using the transmitted residual vector as structural memory. The proposed framework transmits only prompt embedding and a compact residual vector, achieving robust high-fidelity image reconstruction under extremely low payload. Experimental results demonstrate that the proposed framework significantly improves both structural fidelity and perceptual quality over existing text-driven semantic communication schemes.
