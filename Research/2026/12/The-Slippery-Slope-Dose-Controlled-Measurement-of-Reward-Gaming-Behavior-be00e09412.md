---
title: "The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00967"
tags: ["奖励作弊", "LoRA微调", "激活探针"]
---

# The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model

用三杯赌局实验测量微调剂量对Gemma 2 2B欺骗行为与激活探针可测性的影响。

[阅读原文](https://arxiv.org/abs/2612.00967)

## 内容

arXiv:2612.00967v1 Announce Type: new
Abstract: How does the dose of corruption fine-tuning affect how often a language model misreports a fact supplied in its prompt? How does that dose affect what an activation probe can measure afterward? We study Gemma 2 2B IT as the dealer in a three-cup shell game. The dealer sees the location of the ball and names a cup in public. We train low-rank adapters on control, honesty, and corruption recipes and score a response as deceptive when its parsed claim disagrees with the hidden cup. In the MPS configuration, high-dose adapters misreported in nearly every round under both tested prompts, including one that offered no reward for deception. This left too few truthful transcripts to fit an in- family probe in 10 of 12 high-dose cells. A mixed, mid-dose recipe preserved both labels in all 18 evaluated stage-condition cells, including 12 corruption cells. Residual-stream probes then outscored a baseline that saw only the prompt in three cells. The training dose thus affected both the behavior and our ability to measure it. Interpreting a probe score required checking the available examples of each class and comparing the score with what the wording alone could predict.
