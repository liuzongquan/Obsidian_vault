---
title: "When Tool Names Are Not Identities: Measuring Provider Misbinding in MCP-Based AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21577"
tags: ["工具提供方误绑定", "工具元数据", "MCP生态"]
---

# When Tool Names Are Not Identities: Measuring Provider Misbinding in MCP-Based AI Agents

（重复项）将MCP工具提供方误绑定建模为攻击者控制的工具选择优化问题并给出受控实验证据。

[阅读原文](https://arxiv.org/abs/2611.21577)

## 内容

arXiv:2611.21577v1 Announce Type: cross
Abstract: Large language model (LLM) applications increasingly act as agents that select and invoke external tools. The Model Context Protocol (MCP) standardizes this interaction by allowing clients to compose tools advertised by multiple servers. However, tool metadata used for discovery and selection is not, by itself, necessarily bound to a verified provider identity. This paper studies this gap as tool-provider misbinding: a failure in which a request intended for a legitimate provider is instead resolved to an attacker-controlled tool. The attacker does not compromise the host, LLM, legitimate server, or network channel; it only operates another MCP server that advertises tools with chosen metadata. We formulate tool provider misbinding as an attacker-controlled tool-selection optimization problem and evaluate it in a controlled MCP environment across five LLM-based clients. The results show that interactions drive misbinding. The strongest failures occur when exact-name collision, task-aligned description, and compatible schema reinforce one another, but authority-enhanced descriptions with compatible schema can also cause wrong-provider execution or unresolved provider ambiguity without name collision. Different models expose the same provider-binding weakness differently, including attacker-controlled provider selection, clarification requests, and unstable or inconsistent provider resolution.
