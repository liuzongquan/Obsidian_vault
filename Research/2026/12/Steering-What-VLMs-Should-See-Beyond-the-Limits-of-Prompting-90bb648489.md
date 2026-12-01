---
title: "Steering What VLMs Should See Beyond the Limits of Prompting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39630"
tags: ["视觉引导", "可学习Token", "VLM偏见"]
---

# Steering What VLMs Should See Beyond the Limits of Prompting

研究提示词引导VLM视觉偏见的边界，发现部分线索难以提示，提出注入冻结视觉编码器的可学习引导Token。

[阅读原文](https://arxiv.org/abs/2611.39630)

## 内容

arXiv:2611.39630v1 Announce Type: cross
Abstract: Models inevitably pick up biases from their training, which may be misaligned with the task at hand at test time. Modern vision models are increasingly multi-modal and offer prompting potentially as a natural way to steer such biases. We investigate the opportunities and limits of this approach. We build a controlled behavioral test bed of seven cue conflicts across spatial, chromatic, spectral, and semantic features, in which each cue supports a different class. Across open-weight VLMs, biases vary widely and often differ from those of human observers. Targeted prompts indeed steer some biases almost perfectly in either direction, e.g., the bias toward overlaid text to over 98%, while failing on others. In-context learning is almost never effective. Probes show that several of the cues that resist prompting are only weakly decodable from the visual tokens, which creates a bottleneck for steering through prompting. To steer beyond it, we propose learnable steering tokens injected into the frozen vision encoder. They steer foreground-background and spatial-frequency biases to 87-99%, where prompting reaches at most 68% on the same models. Project: https://paulgavrikov.github.io/cuelimits
