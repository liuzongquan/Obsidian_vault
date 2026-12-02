---
title: "VeriScope: Measuring Verification-Ready Verilog Artifacts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01356"
tags: ["VeriScope", "Verilog", "RTL基准"]
---

# VeriScope: Measuring Verification-Ready Verilog Artifacts

发布VeriScope Verilog生成开放基准与评测套件，含568道题，最佳系统综合得分约84但L3-L4+仅七十余分。

[阅读原文](https://arxiv.org/abs/2612.01356)

## 内容

arXiv:2612.01356v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational gates through module-level designs and a 95-task L4+ top-end slice (92 L4 system tasks plus 3 L5 stress tests). A developer agent receives a natural-language task brief, returns a single RTL draft, and that artifact is evaluated through objective execution plus RTL-level and artifact-level review incorporating waveform and circuit evidence. Across 26 public models plus two 32B calibration baselines, the best systems reach about 84/100 combined score on the full benchmark but drop to the high 70s on L3-L4+. The 60/40 combined leaderboard largely tracks functional execution (Spearman 0.998 with a functional-only ranking), while artifact scores are most useful as a post-simulation screening signal: 29.6% of L3-L4+ simulation-passing submissions receive artifact score below 6 and therefore need additional verification evidence. A 100-sample manual taxonomy of such disagreements finds 70% testbench coverage gaps, 12% real RTL defects, and 18% judge hallucinations (Wilson 95% intervals reported in the analysis), showing that artifact review surfaces both under-tested passes and model defects, but should not be treated as a standalone leaderboard refinement.
