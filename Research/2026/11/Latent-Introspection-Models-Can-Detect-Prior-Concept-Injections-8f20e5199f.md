---
title: "Latent Introspection: Models Can Detect Prior Concept Injections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.20031"
tags: ["隐状态内省", "Qwen 32B", "注入检测"]
---

# Latent Introspection: Models Can Detect Prior Concept Injections

在Qwen 32B中发现潜在内省能力：可检测上文概念注入及具体概念，提示其内省机制后敏感度由0.3%升至39.9%。

[阅读原文](https://arxiv.org/abs/2602.20031)

## 内容

arXiv:2602.20031v3 Announce Type: replace
Abstract: We uncover a latent capacity for introspection in a Qwen 32B model, demonstrating that the model can detect when concepts have been injected into its earlier context and identify which concept was injected. While the model denies injection in sampled outputs, logit lens analysis reveals clear detection signals in the residual stream, which are attenuated in the final layers. Furthermore, prompting the model with accurate information about AI introspection mechanisms can dramatically strengthen this effect: the sensitivity to injection increases massively (0.3% -> 39.9%) with only a 0.6% increase in false positives. Also, mutual information between nine injected and recovered concepts rises from 0.61 bits to 1.05 bits, ruling out generic noise explanations. Our results demonstrate models can have a surprising capacity for introspection and steering awareness that is easy to overlook, with consequences for latent reasoning and safety.
