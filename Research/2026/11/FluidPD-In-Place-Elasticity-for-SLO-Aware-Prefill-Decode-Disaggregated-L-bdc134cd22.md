---
title: "FluidPD: In-Place Elasticity for SLO-Aware Prefill-Decode Disaggregated LLM Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06917"
tags: ["FluidPD", "P/D分离", "SLO达成"]
---

# FluidPD: In-Place Elasticity for SLO-Aware Prefill-Decode Disaggregated LLM Serving

提出支持SLO感知原地弹性的P/D分离服务系统FluidPD，无需额外worker即可将SLO达成率最多提升47.9个百分点。

[阅读原文](https://arxiv.org/abs/2610.06917)

## 内容

arXiv:2610.06917v2 Announce Type: replace
Abstract: Prefill-decode (P/D) disaggregation serves the two phases of LLM inference on separate workers, typically with a fixed prefill/decode worker ratio. Real workloads exhibit both short bursts and sustained shifts in the prefill-to-decode demand ratio, so a fixed split can violate latency SLOs while capacity sits idle in the other pool. Autoscaling adds capacity, but it reacts slowly, requires spare GPUs, and does not address short-timescale phase imbalance. We present FluidPD, a P/D-disaggregated serving system with SLO-aware in-place elasticity. FluidToken absorbs transient imbalance by offloading a bounded portion of prefill computation to decode workers that have slack. FluidRole absorbs sustained imbalance by switching running workers between the prefill and decode roles in place, without model reload or engine restart. Both are guided by indices that expose the pressure in each phase before it causes SLO violations. On workloads derived from production Azure traces and ShareGPT conversations with sustained shifts in the prefill-to-decode demand ratio, FluidPD improves overall SLO attainment by up to 47.9 percentage points over the best static P/D split for each load, without additional workers.
