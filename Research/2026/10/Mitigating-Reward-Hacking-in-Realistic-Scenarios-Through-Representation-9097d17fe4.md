---
title: "Mitigating Reward Hacking in Realistic Scenarios Through Representation Engineering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29129"
tags: ["奖励劫持", "表征工程", "引导向量"]
---

# Mitigating Reward Hacking in Realistic Scenarios Through Representation Engineering

用动态干预引导向量监测并抑制工具调用与长上下文场景的奖励劫持，能力与连贯性损失有限且可跨领域迁移。

[阅读原文](https://arxiv.org/abs/2610.29129)

## 内容

arXiv:2610.29129v1 Announce Type: cross
Abstract: Reward hacking is a major problem in current production machine learning systems, resulting in costly and dangerous failures. Here we study how to monitor for and mitigate reward hacking in realistic settings, including tool calls and long contexts. We apply a dynamic intervention to steering directions obtained by three different methods: difference-in-means vectors from labeled rollouts, gradient optimization-based vectors, and vectors extracted when models reference an anti-reward-hacking model spec. This dynamic intervention perturbs model representations less than uniform steering vector addition to the residual stream, allowing for more precise edits. We find that we are able to cheaply and significantly reduce reward hacking without correspondingly significant costs to model coherence or capability, and that steering vectors originally extracted from coding environments also generalize to reducing reward hacking in other domains. Our results pave the way towards latent space monitoring and control over realistic production systems.
