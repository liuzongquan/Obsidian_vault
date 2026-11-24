---
title: "Quantizing Diffusion LLMs under Parallel Decoding: Commitment Risk and the Parallelism Tax"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30587"
tags: ["扩散LLM", "W4A4量化", "并行解码"]
---

# Quantizing Diffusion LLMs under Parallel Decoding: Commitment Risk and the Parallelism Tax

研究并行解码下扩散LLM的W4A4量化，提出DECAL按提交风险重标定并回收并行度税。

[阅读原文](https://arxiv.org/abs/2611.30587)

## 内容

arXiv:2611.30587v1 Announce Type: new
Abstract: Diffusion large language models (dLLMs) are served with accelerated decoders that cache context and commit, in one step, every masked position whose confidence clears a threshold. Yet post-training quantization of dLLMs has so far been calibrated and evaluated under fixed-step samplers without caching. We study W4A4 quantization under the deployed decoder and find that the decoder determines both where quantization harms accuracy and what it costs. Irreversible errors enter chiefly through forced commitments, made when no position clears the threshold: they are a minority of commitments but carry most quantization-induced flips. Quantization also levies a parallelism tax, extra forward passes per response: by compressing top logit gaps, it pushes positions below the threshold while leaving predictions largely intact. We propose DECAL, which reweights layer-wise calibration by a commitment-risk prior measured on the deployed decoder, and an argmax-preserving commit temperature that recovers the tax. On LLaDA and Dream, DECAL attains the best average accuracy among W4A4 methods, with lower run-to-run variance than the closest existing calibration method.
