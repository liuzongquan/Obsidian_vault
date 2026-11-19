---
title: "Asking but Missing: Decision Coverage in Natural-Language Data Querying"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23864"
tags: ["决策覆盖", "自然语言查询", "UDC"]
---

# Asking but Missing: Decision Coverage in Natural-Language Data Querying

论文提出GCG诊断协议，发现LLM转自然语言查询为代码时主要失误在未识别需澄清的决策。

[阅读原文](https://arxiv.org/abs/2611.23864)

## 内容

arXiv:2611.23864v1 Announce Type: new
Abstract: Large language models are increasingly used to translate natural language questions about structured data into executable programs. A fundamental challenge is recognizing when a question admits multiple computational interpretations and identifying the decisions needed to resolve them. We investigate whether language models recognize these unresolved decisions before generating code, or silently adopt assumptions that may lead to incorrect results. We refer to the latter behavior as Underspecified Decision Completion (UDC). To distinguish different causes of UDC, we introduce Grounded Code Generation (GCG), a diagnostic protocol that separates the identification of unresolved decisions, their resolution using evidence, and their translation into executable code. By examining each stage separately, we can determine where the decisions responsible for incorrect results were first missed or mishandled. We evaluate this framework on BIRD-Pandas with twelve models. The results show that answering clarification questions consistently improves execution accuracy, yet substantial errors remain. Our findings suggest that the main difficulty lies not in answering clarification questions, but in recognizing which questions need to be asked in the first place.
