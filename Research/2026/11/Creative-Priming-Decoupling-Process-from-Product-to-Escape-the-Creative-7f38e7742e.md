---
title: "Creative Priming: Decoupling Process from Product to Escape the Creative Paradox"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11740"
tags: ["创造性启动", "GRPO", "提示生成"]
---

# Creative Priming: Decoupling Process from Product to Escape the Creative Paradox

提出creative priming，用GRPO训练启动模型生成任务专属引子，将创造过程与回答生成解耦以绕开创造悖论。

[阅读原文](https://arxiv.org/abs/2611.11740)

## 内容

arXiv:2611.11740v1 Announce Type: new
Abstract: Many of the most consequential advances promised by AI, from curing diseases and inventing new technologies to formulating new scientific theories, are fundamentally creative acts. Yet creativity is uniquely difficult to learn because it faces a creative paradox: learning to repeat past examples of creative success makes those specific examples more likely to recur, inhibiting the very creativity desired. This work argues that creativity is better modeled as an explicit process rather than as a property of individual artifacts, and proposes to learn the underlying generative principles behind the creative process. In particular, to escape the paradox, we introduce creative priming (CP), wherein a trained priming model generates a prompt-specific primer that assists a response model in being creative, explicitly decoupling the creative process from response generation. The priming model learns through GRPO, rewarding primers that lead to responses that are novel, high-quality, and diverse, thereby reinforcing the process that yields creative responses without reinforcing any specific response.
