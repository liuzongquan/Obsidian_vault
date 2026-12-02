---
title: "Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01915"
tags: ["意图分析", "过度拒答", "阶段边界"]
---

# Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis

提出免训练的阶段间交接修复，通过显式阶段转换与原文重现，将配对过度拒答降低3.60-37.83个百分点。

[阅读原文](https://arxiv.org/abs/2612.01915)

## 内容

arXiv:2612.01915v1 Announce Type: cross
Abstract: Collaborative large language model (LLM) workflows use two-stage Intention Analysis (IA) defenses--screening safety intent under a non-answering rule before responding--yet exaggerated refusals stall legitimate tasks. Existing remedies target intent extraction or model alignment, overlooking an inter-stage handoff flaw: leaving the first-turn non-answering boundary unclosed while referencing the task indirectly induces over-refusal under fixed intentions. We propose a training-free inter-stage handoff repair pairing an explicit stage-transition declaration with verbatim query re-presentation under fixed intentions and safety restrictions. Across Qwen2.5-7B, Llama-3.1-8B, and Q8\_0 Gemma-3-12B on FalseReject-Test, OR-Bench-Hard, and safe XSTest (2,756 prompts per model), our interface cuts paired over-refusal relative to original IA by 3.60-37.83 percentage points across all nine settings while adding zero A-to-D harmful assistance across decidable unsafe XSTest pairs (0/200 on Qwen and Gemma; 1/200 unchanged on Llama). Qwen ablations resolve 276 net refusals by adding stage transition to re-presented queries and 62 by adding query re-presentation after stage transition, confirming that handoff structure--not intent wording alone--governs IA over-refusal. Establishing stage-boundary closure as a key lever for safety-utility calibration, this plug-and-play repair upgrades API and quantized assistants without retraining or internal access.
