---
title: "OpenCollab: A Multi-Agent Coding Framework with Programmable Collaboration and Controllable Runtime"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38345"
tags: ["OpenCollab", "多智能体", "Adherence"]
---

# OpenCollab: A Multi-Agent Coding Framework with Programmable Collaboration and Controllable Runtime

提出多智能体编码框架OpenCollab，统一可编程协作与可控运行时，并定义Adherence量化组织落实度（47.2%-97.2%）。

[阅读原文](https://arxiv.org/abs/2609.38345)

## 内容

arXiv:2609.38345v3 Announce Type: replace-cross
Abstract: Multi-agent coding systems are designed to tackle complex software engineering tasks through collaboration. However, existing evaluations typically assume configured organizations are followed faithfully, whereas reality differs. This behavioral gap, combined with differences in underlying system components, prevents clear attribution of observed gains. To this end, we introduce OpenCollab, a multi-agent coding framework that provides a unified infrastructure for programmable collaboration and controllable runtime. Specifically, OpenCollab unifies organization design, enforces experimental control on a shared runtime, and tracks execution through fine-grained event streams. On this basis, we define Adherence to quantify whether the declared organization is actually realized. Our experiments reveal that agents collaborate very differently across configurations: changing any single dimension shifts Adherence, from 47.2% to as high as 97.2%. Furthermore, extensive agentic coding benchmarks show that OpenCollab (Duo) establishes new SOTA performance compared to the mainstream harnesses such as Mini-SWE-agent, OpenHands, Codex CLI, and Claude Code, showing that a well-designed organization can outperform strong existing harnesses, while OpenCollab's single-agent configuration uses the fewest tokens across all evaluated suites. OpenCollab establishes a unified multi-agent infrastructure for easy programmable collaboration and controlled causal evaluation.
