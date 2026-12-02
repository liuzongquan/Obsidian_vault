---
title: "Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01783"
tags: ["RTL优化", "任务级验证", "LLM智能体"]
---

# Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents

提出把RTL优化验证放宽到任务级，LLM智能体在六个基准上面积-时间积最多降82%，优于等价约束的62%。

[阅读原文](https://arxiv.org/abs/2612.01783)

## 内容

arXiv:2612.01783v1 Announce Type: cross
Abstract: Automated RTL optimization is conventionally verified by logical equivalence. The optimized design must reproduce the reference's cycle-by-cycle I/O behavior, which fixes the schedule and the memory access pattern. We relax the verification contract to the task level, where the only requirement is correctness of the output data for given input data, leaving the cycle schedule, memory access order, and internal architecture free. On six benchmarks ranging from matrix multiplication to a RISC-V ALU, an LLM optimization agent improves the baseline RTL design under both formulations. As objectives we use cycle-aware cost metrics on a fixed workload: the area-runtime product and its energy-weighted extension. Equivalence-constrained optimization reduces the area-runtime product by up to 62%, while task-level freedom reaches up to 82%. However, the winning design may consume more energy than the baseline. On matrix multiplication, where this occurs, we show that energy-directed optimization yields leaner designs that use 28% less energy than the baseline at competitive area-runtime product. A further analysis on the matrix multiplication benchmark weights the cost by data-movement count and shows that an exponent on the movement term acts as a dial over the accelerator design space, steering the optimal architecture from a single multiplier through operand-reuse tiles to a fully buffered parallel array.
