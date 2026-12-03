---
title: "Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03541"
tags: ["Schema-Mem", "长期记忆", "对话Agent"]
---

# Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge

提出受图式理论启发的结构化演进记忆框架Schema-Mem，以事实级图式单元建图并在LoCoMo等基准提升。

[阅读原文](https://arxiv.org/abs/2612.03541)

## 内容

arXiv:2612.03541v1 Announce Type: new
Abstract: Long-term conversational agents require memory systems that continuously acquire and maintain user-specific knowledge from unstructured dialogue histories. Existing LLM memory solutions often rely on flat text storage or coarse summaries, which suffer from redundancy and weak factual grounding, making it difficult to reason over evolving information in long-term interactions. To address this issue, we propose \textit{Schema-Mem}, a structured and evolving memory framework inspired by Schema Theory in cognitive psychology, which represents conversational knowledge as fact-level schema units. Schema-Mem incrementally builds a connected memory graph by extracting key facts from each dialogue turn, linking related historical units through hybrid lexical-semantic search, and refining memory via LLM-based verification to resolve conflicts and incorporate new details. For response generation, it performs multi-source retrieval to provide grounded evidence for reliable answers. Extensive experiments on LoCoMo and LongMemEval show the efficacy of Schema-Mem in maintaining long-term memory and producing reliable responses during extended interactions.
