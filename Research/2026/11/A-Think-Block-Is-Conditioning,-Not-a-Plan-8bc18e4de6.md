---
title: "A Think Block Is Conditioning, Not a Plan"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19341"
tags: ["Think Block", "条件控制", "图像生成"]
---

# A Think Block Is Conditioning, Not a Plan

通过替换而非消融检验生成模型think block，发现其价值主要是明确要画什么，而非可执行计划。

[阅读原文](https://arxiv.org/abs/2611.19341)

## 内容

arXiv:2611.19341v1 Announce Type: new
Abstract: Generative models increasingly write a chain of thought before drawing, and report large gains from doing so. We ask what that text contributes, by substitution rather than ablation: holding the generator, sampler and seeds fixed, we replace the think block with controlled alternatives and measure the image. Across a unified model with a think mode, a reinforcement-learned reasoning generator, and a planner driving a frozen diffusion model, the same picture emerges. Content-free prose of matched length is worth nothing or less ($-0.05$ to $-0.15$). One sentence from an unrelated 8B model, naming the subject and a few identifying details, matches the generator's own plan in three to six times fewer conditioning tokens. The value sits where the referent is in doubt: writing down a name is worth $+0.33$ when it is right and $+0.05$ when it is wrong, and where the generator already succeeds the whole effect is $-0.07 \pm 0.07$. Cutting a plan at the text encoder's window leaves 272 of 286 images byte-identical, and a plan rewritten to fit that window ties a bare identification ($+0.003 \pm 0.044$), so a plan contains nothing the identification does not already supply. Field-level interventions find only colour executed reliably, and a control writing the same sentences into the user prompt shows that limit belongs to the generator rather than to the planning channel. Two judges and two annotators replicate the central contrasts. A think block earns its keep as a specification of what to draw, not as a plan that is carried out.
