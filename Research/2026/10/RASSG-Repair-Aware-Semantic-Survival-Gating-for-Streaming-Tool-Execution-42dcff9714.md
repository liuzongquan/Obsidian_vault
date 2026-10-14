---
title: "RASSG: Repair-Aware Semantic Survival Gating for Streaming Tool Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14659"
tags: ["RASSG", "流式工具执行", "语音助手"]
---

# RASSG: Repair-Aware Semantic Survival Gating for Streaming Tool Execution

论文提出RASSG，在流式语音中联合控制工具启动与取消，将ReCAST前瞻修复子集的陈旧执行率从50%降至3.15%。

[阅读原文](https://arxiv.org/abs/2610.14659)

## 内容

arXiv:2610.14659v1 Announce Type: new
Abstract: Streaming speech assistants can launch tools before users finish speaking, overlapping execution with incoming speech to reduce user waiting time. However, subsequent self-corrections can invalidate apparently stable arguments, causing stale execution whose irreversible effects persist even after the final call is corrected. We propose Repair-Aware Semantic Survival Gating (RASSG) to jointly control tool launch and cancellation during streaming speech. RASSG launches a tool when three consecutive speech recognition results arrive with identical nonempty arguments, then combines calibrated argument invalidity risk with execution costs to decide cancellation at the last feasible opportunity before effects become irreversible. Evaluation on ReCAST, FDB-v3, and Audio2Tool uses a controlled execution clock with fixed tool runtimes and cancellation parameters. On ReCAST's prospective-repair subset, RASSG reduces the stale execution rate from LocalAgreement-2's 50.00% to 3.15%, with a mean delay of 3.676s across successful trajectories. The stale reduction also holds against every early-execution baseline on both public speech datasets. Ablations with identical initial launches support active cancellation, showing the value of controlling ongoing calls before their effects become irreversible. Code and data are available at https://github.com/daijinhu/RASSG.
