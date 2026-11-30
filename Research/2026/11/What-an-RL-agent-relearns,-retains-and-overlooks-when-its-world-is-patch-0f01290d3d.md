---
title: "What an RL agent relearns, retains and overlooks when its world is patched"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37737"
tags: ["SpireZero", "强化学习", "游戏更新"]
---

# What an RL agent relearns, retains and overlooks when its world is patched

SpireZero在真实更新的杀戮尖塔2上训练，最高难度胜率73%，分析补丁后技能保留与遗忘差异。

[阅读原文](https://arxiv.org/abs/2611.37737)

## 内容

arXiv:2611.37737v1 Announce Type: cross
Abstract: Reinforcement learning (RL) agents are trained in one version of a world and deployed in the next, yet how a policy absorbs a real change is rarely measured, because real changes cannot be undone. In a game under active development they can be: every update (patch) is a documented list of rule edits, each of which can be reverted. Here we present SpireZero, a small agent that learns Slay the Spire 2 from its own play on the released game code, and follow it through real updates. SpireZero wins 73% of games at the highest difficulty, matching an independent, more heavily engineered agent. Small learning steps keep it improving over billions of decisions without loss of plasticity. One update, traced to a single card, was repaired within hours without loss of earlier skill; another, spread over 40 cards, only slowly. Both agents share one limit: abandoned options are rarely found again, and strategies that need several cards together are rarely found at all.
