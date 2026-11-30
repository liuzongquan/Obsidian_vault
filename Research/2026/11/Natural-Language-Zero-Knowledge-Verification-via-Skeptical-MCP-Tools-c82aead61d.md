---
title: "Natural-Language Zero-Knowledge Verification via Skeptical MCP Tools"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36609"
tags: ["MCP工具", "零知识证明", "Qwen"]
---

# Natural-Language Zero-Knowledge Verification via Skeptical MCP Tools

提出基于MCP的自然语言零知识证明验证接口，用怀疑式工具以服务端状态校验模型输入，6000条查询下任务完成率最高93%，并量化了伪造与隐私风险。

[阅读原文](https://arxiv.org/abs/2611.36609)

## 内容

arXiv:2611.36609v1 Announce Type: new
Abstract: Zero-knowledge proofs enable verifying computation without revealing the underlying datasets. Recent studies have demonstrated the practicality of such frameworks for critical application domains such as healthcare. However, analyzing large scale chained proof artifacts introduces challenges in interpretability and usability barriers for non-expert stakeholders which can potentially be resolved using LLM based tools. On the other hand, using MCP tools with LLM integrations introduces a new risk pertaining to correctness of parameters supplied during the proof generation and verification lifecycle. In this paper, we present a natural-language interface to zero-knowledge verifiable computation that is based on the Model Context Protocol (MCP). We introduce a skeptical tools approach that does not place implicit trust in model inputs, but leverages server-side state estimates for checks, validations and completions pertaining to user queries. Using large-scale experimental evaluations across three open-weight model families involving 6000 queries, we demonstrate that our skeptical approach raises task completion rates by up to 23% over conventional methods settling at 93% across for Qwen family of models. Our results ultimately yield concrete, quantified insights into the occurrence of correctness failures, fabrication, and privacy exposures at the interface between LLM agents and zero-knowledge proof systems.
