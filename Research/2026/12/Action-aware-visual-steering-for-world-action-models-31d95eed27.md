---
title: "Action-aware visual steering for world-action models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03768"
tags: ["RARE", "世界动作模型", "视觉引导"]
---

# Action-aware visual steering for world-action models

提出RARE通过动作感知的有界旋转调整视觉特征，提升世界动作模型任务表现。

[阅读原文](https://arxiv.org/abs/2612.03768)

## 内容

arXiv:2612.03768v1 Announce Type: cross
Abstract: World-action models (WAMs) couple future visual prediction with robot control, but often encode the current observation with a frozen, instruction-independent visual encoder. Action instruction conditioning interprets the resulting tokens but does not adapt the encoder's intermediate representations to the action. We introduce RARE, an action-aware visual steering method that adapts these features through bounded rotations driven by instruction and region context, preserving the WAM's token count and prediction schedule. An attention module allocates feature updates and predicts relevance, supervised by two demonstration-derived targets. The observed-change target measures differences between frozen encodings of a demonstration clip. The action-sensitivity target measures the current policy's action-loss sensitivity to each visual token. Deployment needs only current images and the instruction, with no future frames or backward pass. Across all 50 RoboTwin 2.0 tasks, RARE outperforms matched unsteered fine-tuning baselines at every future-token budget, gaining 4.3 points at 24 tokens to match the 60-token baseline.
