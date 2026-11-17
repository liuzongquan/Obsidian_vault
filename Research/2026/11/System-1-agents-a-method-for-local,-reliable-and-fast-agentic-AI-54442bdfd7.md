---
title: "System 1 agents: a method for local, reliable and fast agentic AI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21053"
tags: ["System 1", "本地Agent", "工具调用"]
---

# System 1 agents: a method for local, reliable and fast agentic AI

提出System 1 Agent方法，用确定性编译器把工具schema与请求转为选择题由单次决策模型作答，1952请求中零编造参数。

[阅读原文](https://arxiv.org/abs/2611.21053)

## 内容

arXiv:2611.21053v1 Announce Type: new
Abstract: Agentic artificial intelligence could automate analyses of sensitive clinical data, but current agents depend on large language models (LLMs). Cloud LLMs expose patient data. Local LLMs hallucinate, and an invented value in a tool call propagates through every later step. Here we present a method to build System 1 agents: local agents that call tools without generating text. A deterministic compiler turns each tool's schema and the request into multiple-choice questions whose options come from the request and the schema, then a one-pass decision model answers them. On 1,952 requests to 157 biomedical tools, the best System 1 agent chose the right tool, or correctly declined, for 97.0% of requests, significantly ahead of all 18 local LLM-agent settings (best 95.2%). The System 1 agent filled 97.0% of 6,056 stated argument values. No System 1 call contained invented content, against 5.5-19.7% of LLM calls. The System 1 Agents framework is freely available as open-source software at https://github.com/eltzanis/SystemOneAgents.
