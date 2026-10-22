---
title: "Attn-Forcing: Learning Full-Context Attention Proxies for Streaming Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30036"
tags: ["Attn-Forcing", "注意力代理", "流式视频生成"]
---

# Attn-Forcing: Learning Full-Context Attention Proxies for Streaming Video Generation

提出Attn-Forcing，用可学习注意力代理与注意力匹配损失在有限内存下保留全上下文贡献，提升流式视频生成质量。

[阅读原文](https://arxiv.org/abs/2610.30036)

## 内容

arXiv:2610.30036v1 Announce Type: new
Abstract: Increasing the attention context length significantly improves streaming video generation quality, while incurring prohibitive memory and computational costs as the context grows. Existing methods attempt to capture this contextual information through attention selection or compression, but remain limited by bounded representations and lack explicit attention-level supervision to retain historical contributions to current queries. To address this, we introduce Attn-Forcing, a novel framework that preserves full-context attention contributions for streaming video generation under bounded memory and computation. We achieve this by introducing attention proxies that continuously approximate the attention responses induced by the historical context. Specifically, we implement the proxies as learnable visual latents and employ a Proxy Update Module to incorporate visual context from historical latents. Moreover, we propose an Attention Matching Loss to explicitly constrain the attention behavior of the learned proxies using full-context attention supervision. Extensive qualitative and quantitative experiments demonstrate that Attn-Forcing consistently improves streaming video generation quality and achieves state-of-the-art performance over existing baseline methods.
