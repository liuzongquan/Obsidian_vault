---
title: "IC-Atlas: Benchmarking AI Agents for Chip Design from Specifications to Physical Layout"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04375"
tags: ["IC-Atlas", "芯片设计", "Agent基准"]
---

# IC-Atlas: Benchmarking AI Agents for Chip Design from Specifications to Physical Layout

发布24个数字、9个模拟芯片设计任务基准IC-Atlas，396次运行中数字25.0%、模拟35.2%最终提交合格。

[阅读原文](https://arxiv.org/abs/2612.04375)

## 内容

arXiv:2612.04375v1 Announce Type: cross
Abstract: AI agents are extending integrated circuit (IC) design automation from RTL generation and circuit sizing to complete specification-to-layout workflows. Evaluation must establish whether their physical implementations satisfy coupled functional, electrical, and physical constraints and measure how efficiently agents improve their designs. We introduce IC-Atlas, a benchmark with 24 digital and 9 analog tasks. Agents construct physical implementations from specifications by exploring digital microarchitectures, analog topologies and device sizes, and implementation flows. Independent evaluators apply functional tests and physical checks to submitted artifacts, with post-layout timing and power analysis for digital circuits and simulation with extracted parasitics for analog circuits. IC-Atlas reports baseline-relative delivered design quality and introduces Optimization Trajectory Quality (OTQ) to measure optimization efficiency. OTQ integrates the best verified quality over normalized cumulative CPU work, then discounts it by the historical checkpoint pass rate. It rewards earlier improvements and consistently valid designs. Across 396 runs of six agents, 25.0\% of digital and 35.2\% of analog final submissions qualify. Successful runs achieve substantial gains through architectural and physical refinement. Failures reveal difficulty accounting for interactions across design stages, retaining feasible candidates and optimization gains, and repairing diagnosed faults. Maintaining design validity throughout optimization remains a central challenge for autonomous chip design.
