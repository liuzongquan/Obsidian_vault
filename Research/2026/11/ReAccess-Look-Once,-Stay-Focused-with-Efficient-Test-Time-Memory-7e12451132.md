---
title: "ReAccess: Look Once, Stay Focused with Efficient Test Time Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20936"
tags: ["ReAccess", "联想记忆", "细粒度视觉"]
---

# ReAccess: Look Once, Stay Focused with Efficient Test Time Memory

一次视觉预填充即构建联想记忆并渐进检索视觉证据，免重复编码提升细粒度理解与推理速度。

[阅读原文](https://arxiv.org/abs/2611.20936)

## 内容

arXiv:2611.20936v1 Announce Type: new
Abstract: Despite recent advances, vision-language models (VLMs) still struggle with fine-grained visual understanding, often failing to effectively utilize critical evidence already encoded in their visual representations. Existing approaches address this limitation through repeated visual processing or explicit reasoning, introducing substantial computational overhead. In this paper, we propose ReAccess, a lightweight framework that preserves and reuses question-relevant visual evidence through compact associative memory. Constructed during a single visual prefill, the memory supports progressive evidence retrieval that steers both attention queries and hidden representations, enabling effective visual grounding without repeated image encoding or explicit reasoning traces. Extensive experiments demonstrate consistent improvements in both general visual understanding and fine-grained perception, while achieving substantially faster inference than existing reasoning-intensive approaches, demonstrating a promising path to efficient multimodal reasoning.
