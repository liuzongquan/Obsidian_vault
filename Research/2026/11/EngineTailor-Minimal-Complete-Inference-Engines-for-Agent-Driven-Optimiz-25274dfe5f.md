---
title: "EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37129"
tags: ["EngineTailor", "推理引擎", "Jetson Orin"]
---

# EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization

EngineTailor为每个模型-设备-负载目标生成最小但完整的推理引擎并由多智能体优化，Jetson AGX Orin上Pi0.5动作延迟降低43%。

[阅读原文](https://arxiv.org/abs/2611.37129)

## 内容

arXiv:2611.37129v1 Announce Type: new
Abstract: Production inference frameworks such as vLLM and SGLang span models, devices, schedulers, and workloads. Their breadth creates a large, coupled optimization surface: retrieving editable fragments does not give a coding agent a coherent view of the complete execution path or a change's end-to-end effects. EngineTailor instead provides each model-device-workload target with a minimal but complete inference engine. It excludes unrelated serving functionality while retaining the target's complete execution and verification path. A Manager Agent turns measured bottlenecks into bounded tasks for fresh Worker Agents, while a protected acceptance plane admits only independently verified changes that pass correctness and clear a target-specific performance bar. Verified changes strengthen the current target engine, while reusable implementations and their applicability conditions accumulate in a shared substrate for re-qualification on later targets. We evaluate seven targets spanning autoregressive LLM, embodied VLA, and interactive world-model inference; four are edge-oriented. On a matched Qwen3-4B/SM100 BF16 task under the same agent configuration, EngineTailor obtains verified prefill gains after matching token-generation latency, whereas five direct SGLang attempts yield no admitted improvement. On Jetson AGX Orin, the accepted strict-BF16 Pi0.5 product reduces end-to-end action latency by 43.0% relative to PhyAI (190.3 versus 333.9 ms). On SM100, re-qualifying a fixed-contract graph boundary for Qwen raises concurrency-16 (c16) throughput from 3078.6 to 4654.8 tokens/s (51.2%). These results show that target-scoped engines can evolve without discarding reusable implementation knowledge. Source code and artifacts are available at https://github.com/qhy991/EngineTailor.
