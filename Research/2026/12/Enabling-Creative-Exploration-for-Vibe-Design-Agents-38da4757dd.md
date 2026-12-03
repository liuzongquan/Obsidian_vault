---
title: "Enabling Creative Exploration for Vibe Design Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.15078"
tags: ["Vibe Design", "主题采样", "生产A/B"]
---

# Enabling Creative Exploration for Vibe Design Agents

在设计Agent中加入规划采样步骤提升视觉多样性，并完成54天、339万任务的生产A/B评估。

[阅读原文](https://arxiv.org/abs/2609.15078)

## 内容

arXiv:2609.15078v4 Announce Type: replace
Abstract: Vibe design agents turn natural-language prompts into rendered interfaces, yet repeated runs of the same request often collapse onto nearly identical palettes, fonts, and styling. Raising token temperature adds randomness directly to code generation and can hurt layout coherence. We separate visual exploration from coding by adding a lightweight planning step before implementation. Drawing on Verbalized Sampling, the agent proposes three structured design options (coordinated UI themes or image prompts) along with weights reflecting how conventional each option is. A sampler draws one option at a tunable temperature, and the downstream generator builds the UI under fixed decoding settings. Across 168 benchmark prompts, theme sampling expands repeated runs from one chosen option to nearly three and substantially increases visual variety across rendered screens. Image-prompt sampling barely changes whole-screen similarity, yet reaches a 1.32 win/loss ratio under an LLM judge, showing that localized imagery strongly shapes perceived appeal even when the rest of the layout stays similar. Finally, we evaluate joint theme and image sampling in a 54-day production A/B study (3.39 million tasks, 87,416 labeled conversations) spanning a generator upgrade, documenting steady correction rates, fewer thumbs-down ratings with wide uncertainty, and measurable latency and server-error costs.
