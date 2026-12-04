---
title: "HyperTransport: Amortized Conditioning of T2I Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08254"
tags: ["HyperTransport", "激活引导", "超网络"]
---

# HyperTransport: Amortized Conditioning of T2I Generative Models

用超网络把CLIP嵌入映射为干预参数，单次前向生成新概念干预，比逐概念拟合快3600-7000倍。

[阅读原文](https://arxiv.org/abs/2605.08254)

## 内容

arXiv:2605.08254v2 Announce Type: replace-cross
Abstract: As foundation models grow in capability, the ability to efficiently and reliably control their behavior becomes critical. Fine-tuning these models can be costly, and while prompting can be practical for controllability, it offers no continuous, interpretable control over the strength of a requested attribute. This limitation has driven interest in activation steering techniques that offer more stable and predictable control over model behavior. However, existing activation steering methods require per-concept optimization, which makes them ill-suited to deployment scenarios where the concept set is large, evolving, or only specified at request time: each new concept incurs at least minutes of optimization on the target model. We propose HyperTransport, a hypernetwork framework that amortizes this cost by mapping embeddings from a pretrained encoder (CLIP in our instantiation) directly to intervention parameters, trained end-to-end using an optimal transport loss. Once trained, HyperTransport produces each new intervention in a single hypernetwork forward pass, 3600-7000x faster than per-concept fitting. On concepts unseen during training, it matches the strongest per-concept baselines at inducing the target concept. By decoupling concept representation from intervention prediction, HyperTransport combines three capabilities that no existing approach offers as a set: amortized steering for open-ended concept sets, continuous interpretable strength control, and cross-modal conditioning where reference images can directly steer text-based generation. We validate HyperTransport on DMD2, Nitro-1-PixArt, and FLUX.2 [klein] across 158 held-out test concepts. In pairwise comparisons, both human and VLM judges prefer HyperTransport over prompting ~2x as often.
