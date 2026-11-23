---
title: "VerifiQuant: Governance-by-Execution for Financial LLM Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26649"
tags: ["VerifiQuant", "推理契约", "金融LLM治理"]
---

# VerifiQuant: Governance-by-Execution for Financial LLM Workflows

提出针对金融LLM工作流的执行式治理框架，用推理契约与诊断漏斗决定计算、澄清或拒答。

[阅读原文](https://arxiv.org/abs/2611.26649)

## 内容

arXiv:2611.26649v1 Announce Type: cross
Abstract: Large language models embedded in financial workflows fail most dangerously by emitting confident, well-formatted but wrong numbers with no signal distinguishing them from correct ones. We argue that the central deployment problem is governability: a system must determine when a question supports a numeric answer and when it should instead clarify, intercept, or refuse. We present VerifiQuant, a governance-by-execution framework that packages financial logic into inference contracts and evaluates each query through an executable diagnostic funnel before deterministic computation. This separation makes computation, clarification, and refusal structured and auditable while keeping financial arithmetic outside the language model. Against matched retrieval-and-execution baselines, and within a declared contract library, the principal benefit is not higher accuracy on well-posed questions but safer behavior when an input does not justify a number. When it finds no applicable contract, it says so instead of guessing. Coverage sweeps and failure analysis put a price on this boundary: safety is bought with coverage rather than with accuracy, and residual failures remain attributable to specific runtime frontiers.
