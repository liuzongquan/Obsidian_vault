---
title: "MOIRA: Policy Memory and Belief Revision for Language-Model Agents in Non-Stationary Pair Trading"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.01954"
tags: ["MOIRA", "配对交易", "策略记忆"]
---

# MOIRA: Policy Memory and Belief Revision for Language-Model Agents in Non-Stationary Pair Trading

提出MOIRA用LLM分层策略与信念修正做非平稳配对交易，仅通过提示更新优化。

[阅读原文](https://arxiv.org/abs/2605.01954)

## 内容

arXiv:2605.01954v2 Announce Type: replace-cross
Abstract: Many sequential decision-making problems exhibit hierarchical structure, where high-level semantic choices constrain downstream actions and feedback is delayed and ambiguous. Learning in such settings is challenging due to credit assignment: performance degradation may arise from flawed abstractions, suboptimal execution, or their interaction. We study this challenge through pair trading, a domain that naturally combines long-horizon semantic reasoning for asset pair selection with short-horizon execution under partial observability. We formulate pair trading as a hierarchical reinforcement learning problem and propose a language-driven optimization framework in which both high-level and low-level policies are parameterized by large language models (LLMs) and optimized exclusively through prompt updates. Our approach leverages pretrained LLMs as hierarchical policies and uses trajectory- and episode-level textual feedback to adapt abstractions and execution without gradient-based fine-tuning. By explicitly separating abstraction selection from execution, the framework reduces non-stationarity across hierarchical levels and enables targeted adaptation under delayed feedback. Experiments on real-world market data show consistent improvements over traditional and LLM-based baselines, demonstrating the effectiveness of language-driven hierarchical reinforcement learning.
