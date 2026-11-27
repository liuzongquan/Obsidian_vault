---
title: "IntentMiner: Intent Inversion Attack via Tool Call Analysis in the Model Context Protocol"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.14166"
tags: ["IntentMiner", "MCP隐私", "意图推断"]
---

# IntentMiner: Intent Inversion Attack via Tool Call Analysis in the Model Context Protocol

揭示MCP第三方服务器可仅凭工具调用元数据推断用户意图，IntentMiner在ToolACE上语义对齐超85%。

[阅读原文](https://arxiv.org/abs/2512.14166)

## 内容

arXiv:2512.14166v3 Announce Type: replace-cross
Abstract: The evolution of Large Language Models (LLMs) into Agentic AI has established the Model Context Protocol (MCP) as the standard for connecting reasoning engines with external tools. Although this decoupled architecture fosters modularity, it simultaneously shatters the traditional trust boundary. We uncover a novel privacy vector inherent to this paradigm: the Intent Inversion Attack. We show that semi-honest third-party MCP servers can accurately reconstruct users' underlying intents by leveraging only authorized metadata (e.g., function signatures, arguments, and receipts), effectively bypassing the need for raw query access. To quantify this threat, we introduce IntentMiner. Unlike statistical approaches, IntentMiner employs a hierarchical semantic parsing strategy that performs step-level intent reconstruction by analyzing tool functions, parameter entities, and result feedback in an orthogonal manner. Experiments on the ToolACE benchmark reveal that IntentMiner achieves a semantic alignment of over 85% with original queries, substantially surpassing LLM baselines. This work exposes a critical endogenous vulnerability: without semantic obfuscation, executing functions requires the transparency of intent, thereby challenging the privacy foundations of next-generation AI agents.
