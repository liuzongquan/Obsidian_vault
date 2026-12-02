---
title: "Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01165"
tags: ["PLLC", "潜在压缩", "无损压缩"]
---

# Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments

构建语义熵可精确计算的受控视觉环境以验证码率，提出渐进式无损潜在压缩PLLC，在可控与真实基准保持下游性能。

[阅读原文](https://arxiv.org/abs/2612.01165)

## 内容

arXiv:2612.01165v1 Announce Type: new
Abstract: Classical compression theory follows a rate-verification paradigm: prove a lower bound on the achievable coding rate, then design codes that approach this bound. Learned image compression has largely advanced through empirical comparison instead, partly because the entropy of natural images is unknown and the distance to the optimal rate cannot be directly measured. This paper proposes a step toward bringing rate verification back into learned compression. We construct a series of simple controlled visual environments whose task-relevant semantic entropy is exactly computable, making it possible to evaluate learned compressors by their distance to a known lower bound. These environments are not intended to match the full complexity of natural images; rather, they provide rate-verifiable testbeds for developing and diagnosing compression methods before transferring them to real-world data. Within this framework, we propose Progressive Lossless Latent Compression (PLLC), a unified latent-space method that compresses latent representations of downstream task models. PLLC first learns a quantized bottleneck that meets reference performance, defined as the downstream performance of the original task model before the compression module is inserted. It then progressively strengthens rate regularization. In controlled classification and segmentation environments, this strategy preserves reference performance at coding rates approaching the known semantic entropy lower bounds. We then apply PLLC to real-world Caltech-101 classification and Cityscapes segmentation, where the exact minimum rates for preserving task performance are unknown. On both benchmarks, PLLC compresses the latent representations while maintaining the original task models' downstream performance.
