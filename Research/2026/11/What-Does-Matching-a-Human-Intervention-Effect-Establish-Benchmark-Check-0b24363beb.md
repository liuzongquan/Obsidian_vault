---
title: "What Does Matching a Human Intervention Effect Establish? Benchmark Checks for LLM Simulations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27186"
tags: ["LLM模拟", "等价性检验", "零参考"]
---

# What Does Matching a Human Intervention Effect Establish? Benchmark Checks for LLM Simulations

论文指出LLM模拟研究以与人类效应等价作为验证标准时，零参考项会大量自动通过，倡议同时报告零参考阈值。

[阅读原文](https://arxiv.org/abs/2611.27186)

## 内容

arXiv:2611.27186v1 Announce Type: new
Abstract: LLM simulations are validated by equivalence with human effects, yet a zero reference passes whenever the human 90 percent interval lies inside the margin, as the human benchmark shows before simulation. When the zero reference fails, planned precision gives independent simulations the margin up to which passing is a 5 percent test of response. In an exploratory 70-experiment reanalysis, 72 percent of GPT-4's $\pm$0.20 SD passes were zero-reference passes; GPT-4 passed 16 contrasts the zero reference failed (1.58 expected without response). In a preregistered audit, Claude Sonnet 5.5 passed three intention targets, all zero-reference passes, and the registered belief-gradient control; norm beliefs changed 0.065 SD against humans' 0.351 (zero-reference check added after unblinding; norm beliefs emphasized after inspection). Registered tests detected no overestimation; average-effect intervals excluded overestimation above 0.08 SD. A group audit's precision floor is 1.33 facts against a 2.9-fact effect. Report the zero-reference threshold beside every equivalence decision.
