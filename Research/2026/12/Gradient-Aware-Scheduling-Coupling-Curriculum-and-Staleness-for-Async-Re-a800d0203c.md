---
title: "Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00091"
tags: ["GAS", "异步RL", "梯度调度"]
---

# Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning

用348次实验检验异步RL梯度感知调度，发现行为策略比率校正最关键。

[阅读原文](https://arxiv.org/abs/2612.00091)

## 内容

arXiv:2612.00091v1 Announce Type: cross
Abstract: Asynchronous reinforcement learning trains a language-model policy on rollouts produced by older weights. Gradient-Aware Scheduling (GAS) proposed tightening allowed staleness exponentially with task difficulty, arguing that loss curvature grows exponentially. We test this proposal with exact per-sample lag control, held-out evaluation, at least four seeds per main comparison, direct measurements of divergence, gradient alignment and Fisher curvature, and 348 runs on eight H200 GPUs. Three results emerge. (1) Correction matters most: without the behaviour-policy ratio, training collapses to zero pass rate in 7 of 26 runs at lags of 2 to 16 updates; with the clipped ratio, lags up to 8 cost nothing, while lags of 16 to 32 cost 2.5 to 7.7 points of on-policy pass rate and nothing measurable on held-out problems. (2) The allocation intuition survives: at lag 32, making only hard curriculum levels stale costs 5.8 points on those levels, versus 0.6 for easy levels. The mechanism is not curvature: sequence-level divergence grows as $L^{0.98}\tau^{1.30}$ with generated tokens $L$ and lag $\tau$, while the Fisher spectrum is flat within a small factor where a 39-fold rise was claimed. Lag 4 is free on code but costs 17 points on GSM8K, where divergence is over ten times larger. (3) The remedy fails: in an emulated eight-actor system, every stale-sample rejection rule tested, including GAS, a version cap and a divergence threshold, lowers pass rate by 1.3 to 10.5 points by discarding long responses that drive learning. Keeping all samples matches synchronous training update for update while making updates 1.9 times faster. A 7B model shows the same pattern. The practical recipe is to record behaviour log-probabilities, clip, keep the data, and spend unavoidable lag on short responses.
