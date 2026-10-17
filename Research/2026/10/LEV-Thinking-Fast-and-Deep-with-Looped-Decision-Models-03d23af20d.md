---
title: "LEV: Thinking Fast and Deep with Looped Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20951"
tags: ["LEV", "循环决策模型", "按需深度"]
---

# LEV: Thinking Fast and Deep with Looped Decision Models

论文提出循环决策模型 LEV，2.6B 模型在 JevBench 上深度 1 到 4 准确率从 63.2% 升至 76.2%，按需深度省 15%–24% 算力。

[阅读原文](https://arxiv.org/abs/2610.20951)

## 内容

arXiv:2610.20951v1 Announce Type: new
Abstract: Decision models answer typed questions about an input with one probability per option, computed in a single forward pass without generating text. Like the fast System 1 of dual-process theory, they answer at once, but their depth is fixed at training time, so they spend the same computation on easy and hard questions. Models that reason in generated text can think longer, but they pay for every extra step in decoded tokens. We present LEV, a decision model that thinks deeper by rerunning its layers in a loop instead of generating tokens. LEV builds on a language model pretrained as a loop, reads the options after every loop step and trains all steps jointly, so one checkpoint can answer at any depth. On three looped backbones, accuracy rises with depth on the same weights, mostly on hard questions, and a 2.6B LEV goes from 63.2% at depth one to 76.2% at depth four on JevBench. On-demand depth, set per question by a small stopper with a threshold fitted on unlabelled requests, saves 15% to 24% of the computation at a cost of under one accuracy point, level with or slightly above a fixed mix of depths. On a locked test set, the 1.4B and 3B models are 5.4 to 8.8 points more accurate than dense (non-looped) models and cascades of the same latency below 50 ms.
