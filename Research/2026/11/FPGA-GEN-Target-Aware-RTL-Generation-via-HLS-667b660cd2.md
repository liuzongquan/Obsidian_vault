---
title: "FPGA-GEN: Target-Aware RTL Generation via HLS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25351"
tags: ["FPGA-GEN", "HLS", "RTL生成"]
---

# FPGA-GEN: Target-Aware RTL Generation via HLS

提出FPGA-GEN智能体HLS-C生成流程，在HLS-Eval公开测试平台通过率95.8%。

[阅读原文](https://arxiv.org/abs/2611.25351)

## 内容

arXiv:2611.25351v1 Announce Type: cross
Abstract: Successful C/C++ compilation does not guarantee correct or efficient FPGA hardware after high-level synthesis (HLS). FPGA-GEN is an agentic HLS-C generation workflow that encodes specification, readiness, selection, repair, and admission rules in explicit task contracts and bounded tool-feedback loops for candidate-level decisions. On HLS-Eval, five shared-context outputs per task yield 407/425 (95.8%) public-testbench passes. In a cumulative conversion campaign, FPGA-GEN admits 104/107 (97.2%) HLS-LeVeri designs under held-out co-simulation, Vivado synthesis/fit, and same-RTL evidence. In focused TensorCore screening, selected candidate 3 reports 73.7% fewer CSynth cycles and 14.6% fewer LUTs than generated/composed C0, with 26.7% more DSPs, and passes development CoSim.
