---
title: "System Optimizations for Cost-Efficient Agent Harnesses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12122"
tags: ["Agent Harness", "成本优化", "Claude Code"]
---

# System Optimizations for Cost-Efficient Agent Harnesses

分析智能体harness侧成本累积模式，提出Agency插层平台，在Claude Code等现成harness上降低成本最高35%。

[阅读原文](https://arxiv.org/abs/2611.12122)

## 内容

arXiv:2611.12122v1 Announce Type: new
Abstract: AI agent harnesses play the critical role of providing LLMs with an interface to a computing environment. Recent studies show that AI agents' task-execution accuracy depends mostly on the LLM used, while harness-side variances such as system prompts or tools have minimal impact. Rather, such harness-side variances show a larger impact on the cost of agent executions, achieving cost reductions up to 2.6 times on the same model and task. To further explore these harness-side cost optimization opportunities, we analyze the cost accumulation patterns across various agent traces and identify system opportunities to reduce token use and LLM calls without modifying the model or affecting task accuracy. Based on this analysis, we design Agency, a harness interposition platform that provides a unified abstraction and allows easy and portable implementation of harness-side system optimizations on existing off-the-shelf harnesses such as Claude Code or OpenAI Codex. Using Agency, we implement proof-of-concept optimization techniques based on our analysis and achieve cost reductions up to 35% across various real-world benchmarks on existing harnesses without compromising accuracy.
