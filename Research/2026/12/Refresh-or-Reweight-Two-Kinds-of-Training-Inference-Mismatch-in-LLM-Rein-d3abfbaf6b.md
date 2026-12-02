---
title: "Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02058"
tags: ["GRACE", "训练推理偏差", "FP8/NVFP4"]
---

# Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning

将LLM强化学习的训练推理偏差分解为滞后与引擎差异，提出GRACE在线切换刷新与截断，九个设置均最优。

[阅读原文](https://arxiv.org/abs/2612.02058)

## 内容

arXiv:2612.02058v1 Announce Type: cross
Abstract: Reinforcement learning for large language models draws its rollouts from an inference engine that runs older weights at lower precision than the trainer, so every update is off-policy. Existing corrections each repair one failure and expose another: truncated importance sampling slows learning under quantized rollouts, score centering over-sharpens the policy late in training, and trust regions on the lag need a second forward pass. We show that these failures are the uncontrolled terms of a single bias decomposition, and that the mismatch behind them has two kinds that call for different tools: a lag, which a weight refresh removes, and an engine discrepancy, which survives every refresh. We prove that every estimator with bounded importance weights has a bias floor set by the leak, the trainer's probability mass above the weight cap, and that the leak at a refresh and its growth afterwards separate the two kinds online, from the top-K log-probabilities the engine already returns. The resulting method, GRACE, centers every update, refreshes the sampler when the lag part of the leak exceeds a budget, and switches on truncation when the engine discrepancy grows. Across nine settings that span stale, quantized and asynchronous FP8 and NVFP4 rollouts with Qwen3 models up to 8B parameters, GRACE is the only correction that attains the highest accuracy in every one. It matches on-policy training with 7-9 times fewer refreshes under a stale sampler, improves on centered truncated importance sampling by up to 4.4 points under NVFP4 rollouts, and matches the lag-ratio trust region at 11% lower cost per step.
