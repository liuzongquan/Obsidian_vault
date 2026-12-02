---
title: "SpecRouter: Reusable Payoff Prediction for Cost-Aware Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00644"
tags: ["SpecRouter", "投机解码", "成本预测"]
---

# SpecRouter: Reusable Payoff Prediction for Cost-Aware Speculative Decoding

提出ReFit预测各draft器的每提交token成本，Llama-3.1-8B解码加速2.75倍，超EAGLE-3 30%。

[阅读原文](https://arxiv.org/abs/2612.00644)

## 内容

arXiv:2612.00644v1 Announce Type: new
Abstract: Speculative decoding obtains draft tokens in diverse ways - copying from the context, n-gram lookup, a small draft model, or a learned tree drafter - and which drafter is fastest depends on both the generated text and the hardware and batch size. We introduce ReFit to separate these two factors. A 0.58M-parameter predictor reads the target model's hidden state and estimates each drafter's committed tokens; a separately calibrated cost model prices each drafter on the current hardware; only the drafter with the lowest predicted cost per committed token runs. Training needs no exploration: with deterministic drafters and greedy verification, the output is the same whichever drafter runs, so every drafter's committed length at every prefix can be computed exactly offline; under speculative sampling, its expectation follows in closed form from one target pass. We evaluate on 16 workloads with 100 held-out requests each. Averaged over workloads, ReFit speeds up decoding by $2.75\times$ on Llama-3.1-8B and $2.95\times$ on Qwen3-8B, beating EAGLE-3, the strongest fixed drafter, by 30% and 27%; with every drafter tuned on validation data, its margin over tuned EAGLE-3 is 27.5% and 24.2%. It also exceeds the best fixed drafter chosen per workload in hindsight, and its gains hold under sampling, with thinking mode enabled, and on Qwen3-32B and Llama-3.3-70B targets. Comparing costs explicitly is the largest single source of this gain. ReFit also outperforms online methods that learn drafter choice during generation, reaching $4.16\times$ versus $3.79\times$ on a pool of domain-specialized drafters. A single predictor, never retrained, is the fastest policy in a deployment campaign on A40 and H200 GPUs at batch sizes 1, 4, and 16; only its cost model is recalibrated, and in batched serving it meets every latency target that any fixed policy meets, which no single fixed policy does.
