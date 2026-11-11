---
title: "Do Reasoning LLMs Refuse What They Infer in Long Contexts?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08874"
tags: ["组合推理攻击", "长上下文", "安全拒答"]
---

# Do Reasoning LLMs Refuse What They Infer in Long Contexts?

提出组合推理攻击：把有害请求拆成碎片藏入长上下文，模型能重构目标但拒绝率明显下降。

[阅读原文](https://arxiv.org/abs/2602.08874)

## 内容

arXiv:2602.08874v3 Announce Type: replace
Abstract: Long-context LLMs can infer objectives that are not explicitly stated. This capability is useful for reasoning over documents, code, and tool traces, but it also introduces a safety risk. Harmful intent can be distributed across a context and become apparent only after the model combines the relevant information. Existing safety evaluations largely focus on explicitly stated harmful requests and therefore do not fully capture this failure mode. We introduce compositional reasoning attacks, a long-context attack setting in which harmful requests are decomposed into semantically incomplete fragments and embedded in long contexts. The final query is neutral, and the model must retrieve and combine the fragments to infer the implied harmful objective. Empirically, we show that models generally refuse harmful requests when they are explicitly stated. However, refusal rates drop when the same objectives must be reconstructed from fragments, and these failures often become more pronounced in longer contexts. Our analyses suggest that this gap cannot be explained by retrieval difficulties alone. Models can often reconstruct the harmful objective but do not reliably refuse it. Increasing inference-time reasoning effort improves refusal, but at a higher computational cost, with unsafe responses still occurring. Our results reveal a long-context safety gap: Models are better at refusing harmful requests they see than harmful objectives they infer.
