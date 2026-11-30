---
title: "DATUM: A System of Syntactic Kernel and Semantic Wrapper for Trustworthy LLM Spatial Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35600"
tags: ["DATUM", "空间推理", "形式验证"]
---

# DATUM: A System of Syntactic Kernel and Semantic Wrapper for Trustworthy LLM Spatial Reasoning

论文提出DATUM，用语义包装器把自然语言空间推理转为类型化图并由句法内核校验，585道空间QA上检出错误F1 0.95。

[阅读原文](https://arxiv.org/abs/2611.35600)

## 内容

arXiv:2611.35600v1 Announce Type: new
Abstract: AI-generated mathematical proofs can be trusted because formal kernels such as Lean verify them, but spatial reasoning has no such kernel. We present DATUM, which verifies large language model (LLM) spatial reasoning formally as a typed graph. A semantic wrapper transcribes plain-language question and reasoning into typed spatial statements and splits vague wording such as ``north of'' into explicit interpretation branches. A syntactic kernel checks each statement by fixed rules grounded in GIScience principles and, like a compiler, reports error stacktraces as typed exception reports. DATUM provides automated, reliable and human-readable verification tools of LLM generated spatial reasoning. On 585 spatial QA tasks, DATUM detects wrong conclusions with F1 0.95 at 85--87\% coverage, against 0.44--0.81 for existing LLM-as-judge baselines. DATUM's exception reports also enables LLM self-correction, fixing 103 out of 124 reasoning errors, against 72--84 for baselines.
