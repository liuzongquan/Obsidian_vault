---
title: "LLMs Memorize Their Own Hallucinations During Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26863"
tags: ["幻觉记忆", "后训练", "RL奖励"]
---

# LLMs Memorize Their Own Hallucinations During Post-Training

知识任务沿用推理式后训练会让模型记住自生成幻觉，回忆率平均升4.83%。

[阅读原文](https://arxiv.org/abs/2611.26863)

## 内容

arXiv:2611.26863v1 Announce Type: new
Abstract: Reasoning domains have shaped the post-training recipes of frontier models even though they are trained and deployed in domains beyond math and code. In this paper, we study the consequences of directly adopting reasoning-centric training recipes, e.g., the use of outcome-based rewards for reinforcement learning (RL), injection of "cognitive" behaviors such as proposing and backtracking from hypotheses in reasoning chains, etc., for knowledge tasks. We hypothesize that these decisions, while useful for reasoning, inadvertently encourage models to memorize hallucinations they themselves generate in their long reasoning chains when trained on knowledge tasks. To study this, we train models with standard post-training, extract their self-generated hallucinations during RL, and track memorization throughout the rest of training. Our experiments on six open models across two model families and two architectures confirm our hypothesis. We find that models' recall of hallucinations reinforced during training increases by 4.83% on average, compared to just 0.17% for self-hallucinations that receive no training signal. In fact, models even memorize false facts that they immediately retract in their reasoning; a backtracking template inherited from reasoning-centric training that has no benefit for knowledge recall. Furthermore, we find that memorization is strongest on the hardest training questions, and rewarding a hallucination makes the model less likely to abstain from it later (by 7.23% on average). Overall, our work identifies and systematically studies a previously unexamined pathway through which models learn hallucinations during training.
