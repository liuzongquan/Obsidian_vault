---
title: "Steering Vision-Language Models for Visual-Contextual Privacy in Location Disclosure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27323"
tags: ["VLM", "地理定位隐私", "推理时干预"]
---

# Steering Vision-Language Models for Visual-Contextual Privacy in Location Disclosure

提出路由与引导框架，从隐藏态推断合宜披露粒度并干预解码，改善VLM位置披露隐私对齐。

[阅读原文](https://arxiv.org/abs/2610.27323)

## 内容

arXiv:2610.27323v1 Announce Type: cross
Abstract: Vision-language models (VLMs) can infer sensitive information such as geolocation from subtle visual cues, creating privacy risks when responses disclose more detail than the visual context warrants. We study visual-contextual privacy in geolocation disclosure, where a VLM should reveal location information only at the granularity appropriate to the visual context depicted in the image. We first show that this contextually appropriate granularity is recoverable from pre-generation hidden states, even when generated responses are misaligned, with disclosure levels exhibiting an ordered structure along a common hidden-state direction. Motivated by this, we propose an inference-time route-and-steer framework: an ordinal granularity router maps visual-contextual privacy representations to a disclosure route, and a disclosure-level-conditioned steering module applies route-specific hidden-state interventions during decoding. Across four VLM backbones, our method improves visual-context-aware disclosure alignment, better balances over- and under-disclosure, and incurs only modest changes on general capability benchmarks. It further transfers to another dataset with a distinct data distribution and privacy-risk taxonomy.
