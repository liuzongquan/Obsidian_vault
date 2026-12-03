---
title: "Memorize Theorems, Not Instances: Probing SFT Generalization through Mathematical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09270"
tags: ["Theorem-SFT", "监督微调", "泛化"]
---

# Memorize Theorems, Not Instances: Probing SFT Generalization through Mathematical Reasoning

将监督目标从答案转向定理应用，MATH提升8.8%、GeoQA提升20.27%。

[阅读原文](https://arxiv.org/abs/2605.09270)

## 内容

arXiv:2605.09270v3 Announce Type: replace-cross
Abstract: Supervised Fine-Tuning (SFT) is widely used for task-specific adaptation, yet recent work shows it systematically undermines reasoning generalization. We argue the root cause is not memorization itself, but its target: vanilla SFT drives models to exploit and memorize spurious surface correlations in problem-solution pairs, leaving them brittle to superficial input variations. To address this, we propose Theorem-SFT, which reorients supervision toward explicit theorem application by teaching models how rules are invoked rather than what answers look like. Theorem-SFT yields consistent gains across benchmarks and model families: +8.8% on MATH (LLaMA3.2-3B-Instruct) and +20.27% on GeoQA (Qwen2.5-VL-7B-Instruct) without modality-specific re-training. Fine-tuning MLP layers alone matches full-layers performance, implicating feed-forward components as the primary locus of reasoning rules. Our findings reframe the debate: Generalization failures stem not from memorization as a mechanism, but from memorizing the wrong inductive targets.
