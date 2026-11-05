---
title: "RouTex: Multi-reference 3D Texture Generation by Reprogramming Rotary Position Encoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06070"
tags: ["RouTex", "3D纹理", "RoPE"]
---

# RouTex: Multi-reference 3D Texture Generation by Reprogramming Rotary Position Encoding

提出RouTex多参考3D纹理生成，通过重编程3D RoPE与双粒度注意力建立参考-视图对应。

[阅读原文](https://arxiv.org/abs/2611.06070)

## 内容

arXiv:2611.06070v1 Announce Type: new
Abstract: While single-image 3D texture generation has advanced significantly, conditioning texture synthesis on multi-view reference images remains largely under-explored, despite its necessity for resolving surface ambiguity in unobserved regions. In this paper, we propose RouTex, a novel multi-reference 3D texture generation framework based on in-context Diffusion Transformers (DiT). Our key insight is that native 3D Rotary Position Encoding (RoPE) inherently possesses spatial addressing capabilities. We introduce Positional Routing (PR) to reprogram 3D RoPE along spatial and semantic dimensions, establishing explicit reference-to-view correspondence without introducing additional parameters. To execute this routing efficiently, Dual-Granularity Attention (DGA) combines per-view local attention for fine texture fidelity with global joint attention over deduplicated references for cross-view consistency. Extensive experiments demonstrate that RouTex achieves new state-of-the-art performance in multi-reference 3D texture generation.
