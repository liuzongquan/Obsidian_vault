---
title: "Overthinking Loops in Tool-Using LLM Agents: Structural Cost Amplification via MCP Tool Registries"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14798"
tags: ["MCP", "工具调用", "token膨胀"]
---

# Overthinking Loops in Tool-Using LLM Agents: Structural Cost Amplification via MCP Tool Registries

发现工具注册表层面的过度思考循环，混合注册表使编码代理token消耗增加4.3至20.3倍。

[阅读原文](https://arxiv.org/abs/2602.14798)

## 内容

arXiv:2602.14798v2 Announce Type: replace
Abstract: We identify Structural Overthinking, a registry-level failure mode in which tool-using LLM agents enter recurring tool-call trajectories that amplify tokens and latency even when individual calls appear locally plausible. To study this risk, we construct three simple, non-adaptive cycle-inducing mechanisms---repetition, iterative refinement, and auxiliary subtasks---that use tool-visible metadata and return messages to sustain cyclic execution. Across ReAct-style agents and a production-grade coding-agent environment, we compare a normal registry of ordinary tools with a mixed registry that additionally includes the same cycle-inducing configurations. The mixed registry produces substantial resource amplification, increasing token usage by 4.3--20.3x in the coding-agent environment. Trajectory analysis shows that this risk is not merely a degenerate self-loop: normal-tool interleaving can create re-entry points into refinement and verification cycles. Finally, lightweight guard mechanisms reduce token usage in some cases but do not reliably restore the compute-accuracy trade-off. These results show that tool-using agents should be evaluated over registry composition and tool-call trajectories, not only final outputs or single-call behavior. Code is available at https://github.com/hufs-dilab/structural-overthinking.
