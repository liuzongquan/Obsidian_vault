---
title: "PLCWorld: Benchmarking LLM-Generated PLC Programs in Closed-Loop Plant Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02982"
tags: ["PLCWorld", "PLC代码生成", "闭环仿真"]
---

# PLCWorld: Benchmarking LLM-Generated PLC Programs in Closed-Loop Plant Simulation

提出闭环PLC程序生成基准PLCWorld，含100个任务473个条件对，GPT-5.5简单用例成功率83.96%但困难用例仅24.51%。

[阅读原文](https://arxiv.org/abs/2610.02982)

## 内容

arXiv:2610.02982v2 Announce Type: replace
Abstract: Programmable logic controllers (PLCs) coordinate industrial equipment through sensor inputs and control commands. Evaluating LLM-generated PLC programs requires observing device and workpiece states to assess task completion and safety. We introduce PLCWorld, a closed-loop execution environment and benchmark coupling Structured Text (ST) execution with simulated plant responses and sensor feedback. Grounded in control relations from industrial PLC programs and engineering documentation, PLCWorld contains 100 synthetic tasks and 473 registered task-condition pairs across Motion Control and Material Handling, with difficulty defined by control-dependency scope. It reports Task Success and Safety Violation separately. Execution Gap measures the fraction of cases with task failure or observed safety violation among those assigned to programs passing a common submission-profile and I/O check. Validation combines practitioner review, reference and alternative programs, 542 targeted counterexamples, alignment checks, and independent ST runtime comparisons. Across six LLMs and four adapted generation-and-verification workflows, direct GPT-5.5 achieves 83.96% Task Success on Easy cases but 24.51% on Hard cases. The workflows show no consistent plant-level gains, and failures persist after upstream acceptance. Our code is available at https://yunji0516.github.io/PLCWorld/.
