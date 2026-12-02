---
title: "Multilingual Bulls & Cows: Large Language Models Play Worse Than a Simple Algorithmic Policy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01210"
tags: ["BaC-77", "多语言游戏", "决策质量"]
---

# Multilingual Bulls & Cows: Large Language Models Play Worse Than a Simple Algorithmic Policy

构建77种语言Bulls & Cows基准，以信息量衡量决策质量；最佳模型η=0.641，仍低于简单随机合规策略0.774。

[阅读原文](https://arxiv.org/abs/2612.01210)

## 内容

arXiv:2612.01210v1 Announce Type: new
Abstract: Interactive benchmarks score whether a model finished a task and ignore the quality of the decisions that got it there. We introduce a multilingual Bulls & Cows environment (BaC-77) in which the two can be separated: the set of legal guesses equals the set of possible answers, finite and known, so the move with the highest expected information is computable by enumeration at every turn. Feedback reports only how many letters are correct and how many misplaced, never which. It is played in 77 languages over 305 language-word-length cells, spanning six script types. We score the information a player discards, in bits, against that greedy one-step optimum, as decision quality $\eta$ and a per-episode near-optimality rate. Across 8 models from 5 vendors, the best reaches $\eta = 0.641$ and plays within one bit of that optimum in just 9.9% of episodes. No model, at any reasoning setting, has played a single episode without wasting information. Every one falls below a simple algorithmic policy that guesses at random among the words consistent with the feedback ($\eta = 0.774$), which also wins on the measures that made the environment look solved: 95% of episodes in 6.2 turns, against the best model's 87% in 8.8. The models lose by guessing outside the vocabulary and by contradicting feedback they were given. Among consistent words, they choose better than chance.
