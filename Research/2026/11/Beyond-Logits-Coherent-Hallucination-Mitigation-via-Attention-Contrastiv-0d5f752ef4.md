---
title: "Beyond Logits: Coherent Hallucination Mitigation via Attention Contrastive Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34207"
tags: ["ACD", "注意力对比解码", "幻觉缓解"]
---

# Beyond Logits: Coherent Hallucination Mitigation via Attention Contrastive Decoding

论文提出Attention Contrastive Decoding，在注意力层做对比干预，减少LVLM幻觉并提升生成连贯性。

[阅读原文](https://arxiv.org/abs/2611.34207)

## 内容

arXiv:2611.34207v1 Announce Type: cross
Abstract: Large Vision-Language Models (LVLMs) demonstrate impressive multimodal capabilities, yet suffer from hallucination - generating factually inaccurate content. Contrastive Decoding (CD) mitigates this by contrasting amateur and expert branches at the logit level. However, our investigation reveals that such logit-level interventions fundamentally compromise generation coherence, necessitating restrictive penalty constraints unrelated to hallucination suppression.
We introduce Attention Contrastive Decoding (ACD), a training-free plug-in that complements logit-level CD by relocating part of the contrastive operations to the attention mechanism. Operating at an earlier stage of the forward pass, ACD performs smooth semantic-preserving interventions through an Adaptive Subtraction Strategy (ASS), which attenuates hallucination-associated attention patterns while amplifying critical visual information. Extensive experiments demonstrate that combining ACD with existing CD methods (e.g., VCD+ACD) produces substantially more coherent outputs with further reduced hallucinations, eliminating restrictive penalties while enabling trustworthy multimodal generation.
