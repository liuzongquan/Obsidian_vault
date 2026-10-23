---
title: "ManimAgent: Self-Evolving Multimodal Agents for Visual Education"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.30296"
tags: ["ManimAgent", "动画生成", "情景记忆"]
---

# ManimAgent: Self-Evolving Multimodal Agents for Visual Education

提出ManimAgent，用视觉语言模型评分反馈构建正负双通道情景记忆库并跨任务继承，无权重更新下提升动画生成Pass@1。

[阅读原文](https://arxiv.org/abs/2606.30296)

## 内容

arXiv:2606.30296v3 Announce Type: replace
Abstract: Multi-round reflection lets agents built on large language models recover from failures within a single task, but each task remains an isolated episode: lessons learned across many reflection rounds on one task are discarded before the next begins. We study this gap on a code-generation task: from a scientific paper section, the agent writes Python in the open-source Manim library to render a mathematical animation. We present ManimAgent, a self-evolving multimodal agent that carries reflection experience across tasks through a dual-channel Episodic Memory Bank grown entirely from its own task stream, with no weight updates and no human seeds. After each animation converges, a vision-language model scores the rendered keyframes; the resulting signals populate a positive channel M+ that stores success rationales as soft Reference Examples, and a negative channel M- that stores validated failure patterns as hard Known Pitfalls. On a fixed-probe evaluation against no-memory, matched-budget retrieval-augmented generation, and shuffled-memory baselines, blind human Pass@1 rises and reflection rounds fall as memory size grows.
