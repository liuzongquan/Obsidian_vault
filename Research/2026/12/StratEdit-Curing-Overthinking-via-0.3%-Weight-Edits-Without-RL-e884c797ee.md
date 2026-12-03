---
title: "StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04220"
tags: ["StratEdit", "权重编辑", "过度思考"]
---

# StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL

论文提出免强化学习的静态权重编辑方法StratEdit，仅改动不到0.3%权重即削减57%思维链长度并保持稠密模型准确率。

[阅读原文](https://arxiv.org/abs/2612.04220)

## 内容

arXiv:2612.04220v1 Announce Type: cross
Abstract: Long chain-of-thought reasoning models suffer from severe overthinking, which inflates latency and causes repeated self-doubt that triggers looping truncations and self-overturns. Existing decoding truncation and early-exit probes fail to reshape the underlying reasoning rhythm, while online length-penalized reinforcement learning (RL) requires costly verifiers and unstable training. We introduce StratEdit, an RL-free, answer-free static weight editing method with zero inference overhead. By extracting length-coupled Fisher directions from easy-stratified rollouts and applying a single calibrated update to under 0.3% of weights, StratEdit reshapes when the model stops thinking. Across dense (Qwen3-8B) and sparse MoE (Qwen3.5-35B-A3B) blind benchmarks, it cuts thinking length by 57%, slashes easy-problem post-answer backtracks from 14-20 to ~4, and spontaneously separates easy from hard reasoning (widening the hardest-to-easiest length ratio from ~3.0x to 4.2x-4.3x). Though extracted solely from math prompts, this edit transfers to logic and non-math tasks -- preserving accuracy on dense 8B while lifting every held-out benchmark on 35B sparse MoE (+10.1 pp on blind MATH) with virtually unchanged general perplexity (+0.05%).
