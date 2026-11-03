---
title: "From Structured Graphs to Unstructured Evidence: Agentic Root Cause Analysis on Digital Twins"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.07342"
tags: ["根因分析", "数字孪生", "MCP工具"]
---

# From Structured Graphs to Unstructured Evidence: Agentic Root Cause Analysis on Digital Twins

用ReAct智能体通过MCP工具接口在数字孪生图上结合非结构化证据做根因分析，前沿模型端到端诊断准确率达96.7%。

[阅读原文](https://arxiv.org/abs/2601.07342)

## 内容

arXiv:2601.07342v2 Announce Type: replace
Abstract: Root cause analysis over telecom and datacenter infrastructures is commonly addressed by methods that consume structured data, from graph traversal and rule-based correlation to probabilistic and learned models. Yet a digital twin of such an infrastructure cannot model everything at a reasonable cost. Operators therefore record much of what changes as unstructured data attached to the graph, where the discriminating evidence often sits. Methods restricted to structured attributes cannot use it. A diagnosis needs a layer that interprets this data. An agentic layer is a natural candidate, since which fragment matters depends on hypotheses that emerge during the investigation. We demonstrate its feasibility with ReAct, the most widely used agentic architecture. A single LLM interprets the descriptions and explores the graph through a typed tool interface exposed via the Model Context Protocol (MCP). On a benchmark of nine synthetic scenarios covering single-node, multi-node and distractor-heavy evidence (360 runs across four LLMs), a frontier-tier model names the root cause and its type on every run. It reaches 96.7% end-to-end diagnostic accuracy, which also requires the exact supporting evidence. A mid-tier model reaches 86.7%. Accuracy drops for every model when the evidence must be combined across several resources.
