---
title: "Knowing When to Ask: Segment-Level Credit Assignment for LLM Tool Use"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27788"
tags: ["CARL", "工具使用", "信用分配"]
---

# Knowing When to Ask: Segment-Level Credit Assignment for LLM Tool Use

提出CARL在自然工具使用边界分解轨迹并分配段级信用训练批评器，7B模型区分参数可解与需工具问题AUC达0.93，搜索基准平均EM提升6.7点。

[阅读原文](https://arxiv.org/abs/2605.27788)

## 内容

arXiv:2605.27788v2 Announce Type: replace-cross
Abstract: Humans know when to reach for help e.g. $347 \times 28$ warrants a calculator while $2+2$ does not. Language models do not. Prompt-based approaches can instruct a model when to invoke tools, but this scaffolding does not teach it to recognize the boundary of its own knowledge. RL approaches that assign a single outcome reward to the whole trajectory fare no better: trajectory-level credit cannot isolate which tool call in a successful episode actually helped, nor penalize unnecessary calls. We propose CARL (Competence-Aware Reinforcement Learning), which trains a critic on the model's own rollouts to learn where parametric knowledge suffices and where it needs external help. By decomposing each rollout at natural tool-use boundaries (e.g., code fence delimiters and context block transitions), CARL assigns independent credit to each segment from a single binary outcome, without external judges or step-level annotations. As a result, erroneous tool calls, incorrect extractions, and unnecessary calls each receive appropriately signed advantages. The trained critic captures the model's domain competence: it separates parametrically solvable from tool-dependent questions with AUC 0.93 at 7B. On five benchmarks spanning arithmetic, multi-hop factual QA, and numerical reasoning over financial tables, CARL improves average exact-match accuracy on the three search benchmarks by 6.7 points at 7B and 9.6 points at 3B over the best RL baseline, with the largest gain (+8.3 EM at 7B, +12.5 EM at 3B) on MuSiQue. At 7B, CARL has a 53% lower tool-use rate than Search-R1 PPO on parametrically answerable questions while remaining 9.8 EM points more accurate on them. Gains are largest at small scale: the 3B improvement is $1.4\times$ the 7B improvement, suggesting that knowing when to ask disproportionately benefits models with smaller parametric memory.
