---
title: "Coopshift: Post-Training Amplifies The Memory Curse In LLM Cooperation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24086"
tags: ["合作博弈", "记忆诅咒", "后训练"]
---

# Coopshift: Post-Training Amplifies The Memory Curse In LLM Cooperation

在七个模型谱系的七种社会困境中重复博弈，发现后训练放大了可见历史越长合作越低的记忆诅咒。

[阅读原文](https://arxiv.org/abs/2610.24086)

## 内容

arXiv:2610.24086v1 Announce Type: cross
Abstract: How does post-training change cooperation during repeated interaction? Within each of seven released model lineages, we compare pretrained (Base), supervised fine-tuned (SFT), and subsequent preference- or reward-optimized (Aligned) checkpoints across seven social dilemmas. Copies of each checkpoint play one another for 200 rounds, with visible history limited to the last two or forty rounds. The memory curse refers to lower cooperation when agents can see more past rounds. Our central finding is that post-training amplifies this decline. Averaged across the six binary-action games, expanding visible history reduces cooperation at every SFT and Aligned checkpoint. At each post-trained stage, these declines exceed Base's in six of seven lineages. Most of this average amplification is already present at SFT. With long history, both post-trained stages also cooperate less than Base on average in each binary-action game. In the symmetric binary games, their fitted cooperation rates fall more steeply on average than Base's as per-round cooperation costs rise, benefits fall, or noncooperation becomes more rewarding. The difference in cooperation rates between Aligned and SFT also changes from one-shot decisions to repeated play. When given the same past records, their choices depend on whether the instructions describe a final round or possible future interaction. Post-training evaluation should therefore go beyond isolated choices to assess whether cooperation is sustained in repeated interaction and how it depends on payoffs and visible history.
