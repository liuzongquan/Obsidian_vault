---
title: "Separating Base-Model and RL Contributions to Math Reasoning Gains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00364"
tags: ["GRPO", "数学推理", "强化学习贡献"]
---

# Separating Base-Model and RL Contributions to Math Reasoning Gains

对比GRPO与非RL基线，发现基座模型决定改写位置，RL主要决定选哪个token。

[阅读原文](https://arxiv.org/abs/2612.00364)

## 内容

arXiv:2612.00364v1 Announce Type: new
Abstract: When reinforcement learning (RL) makes a language model better at math, does it teach the model where a solution needs a different choice, which choice to make there, or both? Earlier work observes that RL changes few tokens, mostly where the base model is unsure of the next token. To separate what comes from RL, we train small models (Qwen, Gemma and Llama) with GRPO on GSM8K and Countdown and compare GRPO with three non-RL baselines: random weight changes of GRPO's size, the base model's own best other tokens, and fine-tuning on the base model's correct answers (RFT). The base model largely sets where outputs change. Random weight changes of GRPO's size also change outputs mostly at uncertain positions, and taking GRPO's tokens only at the base model's 20% most uncertain positions recovers 67-85% of GRPO's GSM8K gain, against 25-38% at random positions, so most of the gain sits where the base model is already unsure. RL, in contrast, largely decides which token is chosen. Inserting GRPO's tokens at the first ten points where the base model and GRPO disagree fixes 85-88% of the base errors that GRPO corrects, against 34-52% for the base model's best other tokens, and RFT gains at most a third as much as GRPO on either task. The underlying skill often already exists in the base model. Most of GRPO's correct answers are answers the base model already gives, and in Gemma, changing only the first word switches the base model to a more accurate solution style it already uses.
