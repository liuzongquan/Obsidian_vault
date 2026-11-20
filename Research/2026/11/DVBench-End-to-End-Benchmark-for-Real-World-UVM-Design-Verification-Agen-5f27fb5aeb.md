---
title: "DVBench: End-to-End Benchmark for Real-World UVM Design Verification Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25066"
tags: ["DVBench", "UVM验证", "智能体基准"]
---

# DVBench: End-to-End Benchmark for Real-World UVM Design Verification Agents

发布DVBench端到端UVM设计验证智能体基准，95个任务中最强智能体总体成功率仅21.05%。

[阅读原文](https://arxiv.org/abs/2611.25066)

## 内容

arXiv:2611.25066v1 Announce Type: cross
Abstract: Design verification (DV) remains a major bottleneck in hardware development, with large-scale verification using the Universal Verification Methodology (UVM) being highly labor-intensive. Recent advances in large language models (LLMs) and agentic systems offer new opportunities for DV automation. However, existing benchmarks primarily construct mutually decoupled subtasks, which deviates from the real-world workflow. In this paper, we present DVBench, the first end-to-end benchmark for Real-World UVM design verification agents. DVBench comprises 95 tasks across 9 functional domains and 5 difficulty levels, covering diverse verification scenarios and design scales. Each task requires agents to independently complete the full verification workflow. DVBench evaluates final testbenches via compilation, coverage, and bug detection, while assessing intermediate artifacts including feature lists, test plans, and reference models. We evaluate frontier LLMs (e.g. Claude Opus 5.5, GPT-6 Astra) and agent frameworks (e.g. Claude Code, Codex, OpenCode). Experimental results show that the best LLM-based agent (Codex \& GPT-6 Astra) can only achieve an overall success rate of 21.05\%, revealing substantial room for improvement in complex verification tasks.
