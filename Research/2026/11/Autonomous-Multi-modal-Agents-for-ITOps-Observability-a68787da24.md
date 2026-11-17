---
title: "Autonomous Multi-modal Agents for ITOps Observability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19982"
tags: ["ITOps", "多智能体", "GraphQL"]
---

# Autonomous Multi-modal Agents for ITOps Observability

介绍ITOps Observability Studio三级多智能体架构，支持自然语言转GraphQL与schema映射，并公开联合测试中暴露的缺陷。

[阅读原文](https://arxiv.org/abs/2611.19982)

## 内容

arXiv:2611.19982v1 Announce Type: new
Abstract: ITOps observability products must integrate data from different tools and systems. We present ITOps Observability Studio, a multi-modal multi-agent system that orchestrates observability workflows through collaborative AI agents. Its three-tier architecture features inter-agent communication, specialized LLM-powered agents for data access, schema operations and visualization, and unified tool integration. The system supports natural language to GraphQL translation, GraphQL schema generation, schema mapping, trace data lifecycle management and multi-tool workflows for reliability engineering. Its agents are instrumented with agent analytics, so that their model and tool calls can be traced. We evaluate each agent on its own benchmark, scored against gold answers where they exist and by a model judge for schema mapping and chart quality. Query generation on a public benchmark and routing work well with a current open model, and the data lifecycle management agent solves most of its scenarios. The evaluation exposed defects that only appear when prompts, parsers and serving stacks are tested together, and we report them together with their fixes.
