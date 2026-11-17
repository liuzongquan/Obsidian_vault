---
title: "Jev-as-a-Reward: Validating Probabilistic Safety Judges for Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20955"
tags: ["Jev", "安全评审", "奖励攻击"]
---

# Jev-as-a-Reward: Validating Probabilistic Safety Judges for Reinforcement Learning

提出对概率型安全评审的验证协议，揭示置信门控的盲区会使有害内容被放过，并给出再验证流程。

[阅读原文](https://arxiv.org/abs/2611.20955)

## 内容

arXiv:2611.20955v1 Announce Type: cross
Abstract: Probabilistic safety judges return the probability of a safety label and cheaply score reinforcement learning rollouts. A confidence gate sends only uncertain verdicts to a stronger LLM judge, which leaves confidently passed harm in a blind spot. Policies can exploit this blind spot, and commercial judges release new versions. We propose a protocol that validates such a judge before and during training, separates the share of confidently passed harm from its amount, and re-validates it after each judge change. We apply it to two versions of Jev, a commercial decision-only judge, and to an open guard classifier. Under the probability reward of Jev, passed harm shrinks in all 11 runs under the primary reference, mostly more slowly than caught harm, and concentrates in the blind spot. Binarizing this judge meets the escape criterion on Llama, and the open guard classifier shows an escape signal in one seed under a second reference. Guard classifiers share this blind spot, and even frontier LLM judges catch at most one of 10 human-labeled confident misses. Without a trained reward model, the probability reward with a helpfulness term lowers HarmBench attack success on Llama-3.1-8B from 0.287 to at most 0.033 at the final checkpoint.
