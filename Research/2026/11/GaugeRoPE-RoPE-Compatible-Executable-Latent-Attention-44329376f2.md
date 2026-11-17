---
title: "GaugeRoPE: RoPE-Compatible Executable Latent Attention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20524"
tags: ["GaugeRoPE", "KV缓存压缩", "RoPE"]
---

# GaugeRoPE: RoPE-Compatible Executable Latent Attention

提出GaugeRoPE免训练实现RoPE兼容的潜在KV执行，Mistral-7B上5.85倍压缩、2.48倍解码吞吐。

[阅读原文](https://arxiv.org/abs/2611.20524)

## 内容

arXiv:2611.20524v1 Announce Type: cross
Abstract: Latent KV cache compression reduces memory footprint by mapping historical keys and values into compact representations. However, generic compressed key states require reconstruction to native dimension before applying RoPE and computing attention scores, adding sequence-scaling overhead to the decode path. We characterize when a latent KV representation can serve directly as the execution state of pretrained RoPE. For RoPE-based transformers, exact static linear execution of the rotary key path requires the latent-to-native map to preserve the pretrained RoPE action through an intertwining relation, restricting exact mixing to coordinates that share the same RoPE frequency. Guided by this characterization, we build GaugeRoPE, a training-free executable latent KV representation. It combines a RoPE-compatible carrier that preserves the rotary action with an approximate position-independent residual key--value (RKV) correction for complementary key and value information, both evaluated without per-token dense historical K/V reconstruction. On Mistral-7B, GaugeRoPE achieves $5.85\times$ KV compression while maintaining quality close to the full-cache baseline. Additional MHA results validate the construction beyond GQA. GaugeRoPE achieves up to $2.48\times$ the decode throughput of the vanilla uncompressed baseline through direct latent execution.
