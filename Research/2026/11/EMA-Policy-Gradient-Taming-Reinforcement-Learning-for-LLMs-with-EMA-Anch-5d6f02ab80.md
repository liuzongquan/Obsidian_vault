---
title: "EMA Policy Gradient: Taming Reinforcement Learning for LLMs with EMA Anchor and Top-k KL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04417"
tags: ["EMA-PG", "策略梯度", "Top-k KL"]
---

# EMA Policy Gradient: Taming Reinforcement Learning for LLMs with EMA Anchor and Top-k KL

提出EMA锚点与Top-k KL估计改进LLM策略梯度，在OlympiadBench上将Qwen-1.5B从50.8%提升到53.9%。

[阅读原文](https://arxiv.org/abs/2602.04417)

## 内容

arXiv:2602.04417v3 Announce Type: replace-cross
Abstract: Reinforcement Learning (RL) has enabled Large Language Models (LLMs) to acquire increasingly complex reasoning and agentic behaviors. In this work, we propose two simple techniques to improve policy gradient algorithms for LLMs. First, we replace the fixed anchor policy during RL with an Exponential Moving Average (EMA), similar to a target network in deep Q-learning. Second, we introduce Top-$k$ KL estimator, which allows for flexible interpolation between exact KL and sampled KL. We derive the stability conditions for using EMA anchor; moreover, we show that our Top-$k$ KL estimator yields both unbiased KL values and unbiased gradients at any $k$, while bringing the benefits of exact KL. When combined with GRPO, the two techniques (EMA-PG) lead to a significant performance boost. On math reasoning, it allows R1-distilled Qwen-1.5B to reach 53.9% on OlympiadBench compared to 50.8% by GRPO. On agentic RL domains, with Qwen-3B base, EMA-PG improves GRPO by an average of 35.6% across 7 datasets of Q&A with search engines, including 29.7% $\rightarrow$ 45.8% on HotpotQA, 27.4% $\rightarrow$ 40.5% on 2WikiMultiHopQA. Overall, we show that EMA-PG is a simple, principled, and powerful approach to scaling RL for LLMs. Code: https://github.com/LunjunZhang/ema-pg
