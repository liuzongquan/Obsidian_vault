---
title: "Heterogeneous Strategy Learning in Large Language Model Reasoning: State Tracking and Local Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30281"
tags: ["推理策略", "SFT", "局部修复"]
---

# Heterogeneous Strategy Learning in Large Language Model Reasoning: State Tracking and Local Repair

研究多教师推理轨迹SFT，模型可学多种策略，残余错误主要来自状态跟踪。

[阅读原文](https://arxiv.org/abs/2611.30281)

## 内容

arXiv:2611.30281v3 Announce Type: replace
Abstract: When reasoning traces from different teachers are pooled for supervised fine-tuning (SFT), does a model learn multiple strategies for the same problem, and how faithfully does it execute them? We model each trace as a sample from a latent mixture of strategies and construct graph-search problems with paired breadth-first and depth-first solutions. Under a matched token budget, a 4B model trained without strategy labels generates valid solutions of both strategies on 94.5% of problems. Across training checkpoints, the mixed-trained model exhibits no mid-search strategy switching before the first error; however, models trained on either mixed or single-strategy data still falter at state tracking, frequently misidentifying whether a state has already been visited. Supplying only the correct event type at this error raises the full-trajectory success rate by 28.00 percentage points, even though unassisted continuations already reach a valid final plan in most cases. Extending local repair to failed natural-language trajectories on GPQA-Diamond and text-only HLE improves final-answer accuracy by 3.79 percentage points across 2,478 error sites; when limited to one repair per trajectory, probe-based selection outperforms random selection, while fixing the earliest error achieves the highest observed accuracy. Overall, our findings show that standard SFT can internalize distinct reasoning strategies without explicit labels, while residual failures stem mainly from local execution errors that can be mitigated through targeted step-level interventions. Our experimental environment is open-sourced at https://github.com/Bowen1911/Symbolic\_graph\_env.
