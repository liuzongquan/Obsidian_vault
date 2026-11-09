---
title: "Local Intrinsic Dimension Unveils Hallucinations in Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05026"
tags: ["扩散模型", "幻觉", "局部内在维度"]
---

# Local Intrinsic Dimension Unveils Hallucinations in Diffusion Models

将扩散模型结构幻觉视为流形不稳定，指出局部内在维度是主因并提出Intrinsic Quenching抑制。

[阅读原文](https://arxiv.org/abs/2605.05026)

## 内容

arXiv:2605.05026v2 Announce Type: replace-cross
Abstract: Diffusion models are prone to generating structural hallucinations - samples that match the statistical properties of the training data yet defy underlying structural rules, resulting in anomalies like hands with more than five fingers. Recent research studied this failure mode from several viewpoints, offering partial explanations to their occurrence, such as mode interpolation. In this work, we propose a complementary perspective that treats hallucinations as instabilities on the model-induced manifold. We begin by showing that a hallucination filter based on such instabilities matches or exceeds the performance of the recently proposed temporal one. By tracing the source of these instabilities, we identify local intrinsic dimension (LID) as their primary driver and propose Intrinsic Quenching (IQ), a direct corrective mechanism that deflates it to alleviate hallucinations. IQ consistently outperforms standard hallucination reduction baselines across a wide array of benchmarks and offers a highly promising solution for enforcing anatomical consistency in downstream medical imaging tasks.
