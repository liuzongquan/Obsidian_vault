---
title: "Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02758"
tags: ["端侧CUA", "UI-TARS", "AgOS"]
---

# Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents

用遥测分析端侧Computer-Using Agent瓶颈，提出AgOS将任务成功率从57%提至71%。

[阅读原文](https://arxiv.org/abs/2612.02758)

## 内容

arXiv:2612.02758v1 Announce Type: new
Abstract: Small Language Models (SLMs) are a natural component for on-device Computer-Using Agents (CUAs), keeping data local, working offline, and avoiding per-token cloud costs. Standard pass/fail benchmarks, measured on datacenter GPUs, say little about whether such agents can actually run on client hardware. We characterize the UI-TARS CUA family on OSWorld across two hardware tiers, from H100 servers to a workstation PC, using a telemetry harness that logs per-step latency, token growth, VRAM composition, and GPU utilization. Three bottlenecks emerge. Under long-context serving engines, non-weight serving state exceeds static model weights in VRAM. Re-encoding full-frame screenshots can rapidly inflate prompts, consuming a substantial portion of the context window within only a few steps. Compute is duty-cycled, with brief saturation bursts separated by multi-second idle gaps. We also derive a trace-level taxonomy of agent failure modes. Motivated by these findings, we build AgOS, an OS-integrated system pairing a 2B CUA with NPU intent routing and vector task memory, and evaluate it on a separate 30-task suite (300 trials) on a consumer AI PC. AgOS raises task success rate from 57$\%$ to 71$\%$ while cutting VLM calls by 2.0x, tokens by 2.3x, and latency by 1.8x. These results advocate for evaluating on-device agents on memory, context, and latency traces rather than success rate alone.
