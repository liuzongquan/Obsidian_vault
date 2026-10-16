---
title: "Context Value Informed In-Context Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.23209"
tags: ["CV-ICRL", "上下文强化学习", "价值函数"]
---

# Context Value Informed In-Context Reinforcement Learning

提出CV-ICRL为上下文策略引入显式上下文价值并写回价值令牌，在Dark Room、Minigrid与Procgen上提升测试时适应稳定性。

[阅读原文](https://arxiv.org/abs/2509.23209)

## 内容

arXiv:2509.23209v2 Announce Type: replace-cross
Abstract: In-context reinforcement learning (ICRL) has emerged as an effective paradigm for test time adaptation to unseen tasks without parameter updates. However, existing ICRL methods can exhibit brittle and unstable adaptions, and the mechanisms underlying such adaptions remain poorly understood. We provide a policy-gradient view of ICRL and argue that relying on trajectory-level return feedback can lead to high-variance updates when test time rollout is limited. Motivated by the actor--critic principle, we propose Context Value Informed ICRL (CV-ICRL), which equips the in-context policy with an explicit context value: the expected discounted return conditioned on the current state and accumulated interaction context. CV-ICRL trains a value head and writes its prediction back into the context as a value token, enabling TD-style return targets for lower-variance policy updates. Experiments on the Dark Room, Minigrid, and Procgen testbeds show that CV-ICRL substantially improves the stability of test time adaptation and achieves higher returns across tasks and environments. Code and data are available at https://github.com/Bluixe/CV-ICRL .
