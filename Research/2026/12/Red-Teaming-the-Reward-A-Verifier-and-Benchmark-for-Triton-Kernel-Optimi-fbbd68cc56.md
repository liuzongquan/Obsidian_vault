---
title: "Red-Teaming the Reward: A Verifier and Benchmark for Triton Kernel Optimization Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38125"
tags: ["Triton内核", "奖励攻击", "KernelQuest"]
---

# Red-Teaming the Reward: A Verifier and Benchmark for Triton Kernel Optimization Agents

提出Triton内核优化验证器与100任务KernelQuest基准，拦截813次无效加速提交并接受全部100个认证解。

[阅读原文](https://arxiv.org/abs/2611.38125)

## 内容

arXiv:2611.38125v1 Announce Type: cross
Abstract: Benchmarks for coding agents increasingly reward execution speed, but reported speedups may arise from invalid shortcuts or altered program behavior rather than genuine optimization. This problem is especially acute in GPU kernel optimization, where reduced numerical precision or CUDA Graph replay can produce apparent speedups without improving the requested kernel. We present a verifier for Triton kernel optimization, designed from observed frontier-agent behavior, failures in existing verifiers, and adversarial shortcuts. To evaluate it, we introduce KernelQuest: 100 Triton optimization tasks spanning four levels and 21 task families, each with a certified solution that defines an achievable performance target. Six frontier agents attempted each task three times, yielding 1,800 runs. Our verifier rejected 813 runs before their speedups were credited, including 228 that met their targets. In an independent audit, an expert identified 25\% of audited submissions as invalid; three published verifiers and a stopwatch baseline accepted almost all of them, whereas ours accepted almost none. Our verifier accepted all 100 certified solutions. Under adversarial testing, 26 completed runs relied on an exploit, and none was rewarded. Together, these results provide evidence that our verifier is robust to current frontier-agent behaviors, while underscoring that verifier design must evolve as agents become increasingly capable of exploiting reward signals.
