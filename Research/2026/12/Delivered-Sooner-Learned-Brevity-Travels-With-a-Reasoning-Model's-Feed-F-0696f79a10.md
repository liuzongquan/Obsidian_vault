---
title: "Delivered Sooner: Learned Brevity Travels With a Reasoning Model's Feed-Forward Weights"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01699"
tags: ["Concise-9B", "MLP权重移植", "推理简洁"]
---

# Delivered Sooner: Learned Brevity Travels With a Reasoning Model's Feed-Forward Weights

训练Concise-9B在答案确定后停止思考，其前馈层更新可双向移植并复现83%的token节省。

[阅读原文](https://arxiv.org/abs/2612.01699)

## 内容

arXiv:2612.01699v1 Announce Type: cross
Abstract: We trained Concise-9B from Qwen3.5-9B to stop thinking once its answer is fixed. Because we hold both checkpoints, we can move trained weights between them in both directions. The feed-forward (MLP) update carries the learned brevity both ways: copied into the parent, it recovers 83% of Concise-9B's token saving, and restored to the parent's values inside Concise-9B, it undoes 77% (89% and 70% on newly written problems). At matched size, MLP changes shorten reasoning more than attention changes, and the down projections carry the largest single share. The update changes when answers are delivered, not whether they are available: by 8,192 tokens a correct answer was available, in a forced readout or the final response, almost equally often for the parent and the transplant (367 and 366 of 512 questions), yet the transplant delivered 232 correct answers against 144, and from identical partial traces it delivers correct repairs sooner (56 against 30 of 192). What falls is reconsideration language such as "Wait", while explicit verification keeps its rate; the update is not a stop switch. On a registered 768-question test the transplant used 24% fewer tokens with final accuracy +1.69 points [-0.52, +3.91]; on newly written problems it was 1.6 points lower [-3.9, +0.8], so preservation there is not established. In a second lineage, trained by reinforcement learning, the MLPs carry both the brevity and that model's accuracy cost, in both directions. The change is broad and depends on the model that receives it.
