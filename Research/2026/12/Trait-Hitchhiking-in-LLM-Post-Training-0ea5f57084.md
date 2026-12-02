---
title: "Trait Hitchhiking in LLM Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14683"
tags: ["特征搭车", "RL后训练", "Price方程"]
---

# Trait Hitchhiking in LLM Post-Training

用Price方程建模RL后训练中的特征搭车现象，在GRPO模型上验证非目标性状会被隐性放大或抑制。

[阅读原文](https://arxiv.org/abs/2611.14683)

## 内容

arXiv:2611.14683v2 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) is now a standard stage of language model post-training, and the compute devoted to it is growing rapidly. While it has been shown to improve capabilities, particularly for tasks with verifiable rewards, it can also change behaviours and internal properties that the reward does not explicitly target. We present a formalism to describe the evolution of "traits" during RL post-training and, in doing so, recover the Price equation from evolutionary biology. We use this to develop a mathematical model for what we call "trait hitchhiking": the amplification or suppression of non-targeted traits as training redistributes probability across completions. We evaluate this Price update expression on language models trained with GRPO and show that the Price estimates closely track the sampled trait dynamics. These results identify trait hitchhiking as a mechanism by which RL post-training can silently amplify undesirable traits.
