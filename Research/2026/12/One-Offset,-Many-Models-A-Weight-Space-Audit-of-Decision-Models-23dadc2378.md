---
title: "One Offset, Many Models: A Weight-Space Audit of Decision Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39674"
tags: ["决策模型", "权重空间审计", "共享偏移"]
---

# One Offset, Many Models: A Weight-Space Audit of Decision Models

提出Offset Split分解方法，审计26个团队31个决策模型的微调权重，发现共享常量偏移贡献主要增益且可互换。

[阅读原文](https://arxiv.org/abs/2611.39674)

## 内容

arXiv:2611.39674v1 Announce Type: new
Abstract: Dozens of groups release small "decision models": open language models fine-tuned to answer a question about a record with one of a few labels. We ask what these separately trained releases have in common. Our Offset Split replaces a release's weight update at every changed matrix by its mean effect, a constant offset that cannot depend on the prompt, and keeps the input-dependent remainder apart. We audit 31 releases from 26 groups on three bases (Qwen3.5-4B, Qwen3.5-2B, Gemma-4-E4B). The offset alone reaches a plateau: +4.5 to +10.7 points on the Decision Index in 20 of the 22 releases that gain 8 to 25 points. It is sufficient, not necessary: without its offset, a release keeps a median 94% of its gain. Offsets of different groups point the same way, help the same benchmarks and can be exchanged. Their average, a Shared Offset added to an untouched base, gains +8.8 to +10.5 points with no training, where a fitted bias on the label logits gains at most +1.2. Fine-tunes for other purposes lack it, and our label-only adapters reach it and little more. What the strongest releases add is input-dependent and specific to each model.
