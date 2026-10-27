---
title: "Late Attention Layers Alone Can Copy Entity Tokens, but Not Without Attending to Their Context"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.35663"
tags: ["实体复制", "注意力消融", "Qwen3-8B"]
---

# Late Attention Layers Alone Can Copy Entity Tokens, but Not Without Attending to Their Context

用层间控制和注意力切除定位Qwen3-8B实体复制依赖后半部两组层及上下文token对实体的注意力。

[阅读原文](https://arxiv.org/abs/2609.35663)

## 内容

arXiv:2609.35663v2 Announce Type: replace
Abstract: Large language models (LLMs) reliably perform entity copying, in which a model copies tokens referring to an entity, termed entity tokens, from the prompt into its output to answer a question. Although entity copying is straightforward for most LLMs, existing research does not provide a systematic account of which layers specialize in this fundamental task or how other tokens in the same sequence, termed context tokens, influence the model's ability to copy the entity tokens. To address these questions, we conduct experiments on Qwen3-8B using two novel methods: genie-in-a-bottle, which controls exactly which layers can participate in an entity-copying task, and attention lobotomy, which cuts off specific tokens' attention to entity tokens without affecting the remaining attention distribution. We find that two distinct groups of layers in the second half of the model are both necessary and sufficient for entity copying. Moreover, in addition to the decoding position's attention to entity tokens, context tokens' attention to entity tokens also proves necessary for copying the exact tokens, even though context tokens do not store entity information themselves unless they satisfy particular semantic properties. Our findings establish the critical role of late layers in entity copying under the guidance of context tokens, calling for future work on how models propagate and consume entity information.
