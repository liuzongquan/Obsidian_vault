---
title: "When to Speculate, When to Learn: Workload-Aware Control for Online Self-Evolving Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00081"
tags: ["投机解码", "在线训练", "vLLM"]
---

# When to Speculate, When to Learn: Workload-Aware Control for Online Self-Evolving Speculative Decoding

提出负载感知控制器决定何时投机与训练draft模型，饱和吞吐最高提升87.7%。

[阅读原文](https://arxiv.org/abs/2612.00081)

## 内容

arXiv:2612.00081v1 Announce Type: new
Abstract: Online training can help a speculative decoding drafter adapt to serving traffic, but each update on a shared GPU consumes capacity that could serve current requests. Whether an update repays its cost depends on load, attainable draft acceptance, and how long the workload persists. We present a controller that jointly decides when to speculate, how much GPU time to allocate to training, and when to stop training under a latency target. It combines a load-dependent performance frontier with calibrated learning curves to map attainable acceptance to serving throughput and express both future gains and immediate training costs in output tokens. At light load, the controller uses spare capacity to train. Under contention, it forecasts net token gains over the estimated remaining workload duration, accounting for training-data availability and the time needed to complete an update. We implement the controller in vLLM and port it to SGLang. Across 81 runs with EAGLE-3 drafters, three workloads, and nine policies, the controller improves saturated throughput over static speculation by 18.0% on Qwen3-8B code, 87.7% on Qwen3-8B Chinese generation, and 8.0% on Qwen3-30B-A3B code. Its throughput lies within 4.7% of the best evaluated policy on each workload. On Chinese traffic, disabling the speculation switch reduces saturated throughput by 43.8% relative to the full controller. On dense code, payback-based allocation reduces the mean training duty cycle from 16.0% to 6.7% while maintaining competitive throughput. In simulation across 35 unseen trace windows, a short-horizon variant achieves latency-constrained goodput within 0.6% of the best evaluated simple policy in every window. Mixed-traffic experiments expose the limits of training near the speculation break-even point, while simulated domain bursts show that longer workloads give drafter improvements more time to repay the cost of training.
