---
title: "SanSi: A Looped Typed Decision Model for System 1.5 Thinking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.07730"
tags: ["SanSi", "循环决策模型", "System 1.5"]
---

# SanSi: A Looped Typed Decision Model for System 1.5 Thinking

提出SanSi，把预训练循环语言模型转为类型化决策模型并对每轮循环用恰当评分规则训练，10027个测试决策上达72.0%准确率，作RL评判将生成器正确率由37%升至52%。

[阅读原文](https://arxiv.org/abs/2610.07730)

## 内容

arXiv:2610.07730v2 Announce Type: replace-cross
Abstract: Typed decision models answer a declared question without generating text: a decision head returns a probability for each of the declared options in a single forward pass. A single pass is fast, intuitive System 1 thinking. We study what lies between one pass and generated reasoning: looping, in which the same layers are recursively applied several times before one typed readout. Each loop lets the model revise its hidden state before it commits to an answer, without generating a token; we call this System 1.5 thinking. We propose SanSi, which turns a pre-trained looped language model into a typed decision model. The option probabilities are read after every loop, and every loop is trained with a proper scoring rule, so that one model serves every budget from one loop to eight in a single run. On 10,027 test decisions from 59 sources, SanSi reaches 72.0% accuracy: 13.5 points above a non-looped model of the same shape trained with the same recipe, 5.3 points above a newer non-looped model of its size, and 1.8 points below one with three times the parameters. On two depth-controlled tasks, loops extend the solvable depth beyond the depths seen in training, where the larger single-pass model fails. Used as the judge for policy optimization with reinforcement learning, without gold answers, SanSi raises the share of the generator's correct answers from 37% to 52%.
