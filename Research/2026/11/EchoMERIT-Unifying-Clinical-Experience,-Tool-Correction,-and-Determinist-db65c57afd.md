---
title: "EchoMERIT: Unifying Clinical Experience, Tool Correction, and Deterministic Verification for Echocardiography Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37877"
tags: ["EchoMERIT", "超声心动图", "工具验证"]
---

# EchoMERIT: Unifying Clinical Experience, Tool Correction, and Deterministic Verification for Echocardiography Agents

提出闭环超声心动图智能体框架，含确定性验证、视觉误差校准与临床经验记忆，8B规划器准确率升至70.3%。

[阅读原文](https://arxiv.org/abs/2611.37877)

## 内容

arXiv:2611.37877v1 Announce Type: new
Abstract: Quantitative echocardiography requires synthesizing multiple cine views, executing guideline equations, and deferring when an exam cannot support a query. Multimodal large language models answer coarse visual questions, but end-to-end measurement regression and formula chaining remain unreliable. Tool-augmented agents delegate measurement to specialist cardiac encoders, yet frozen encoders drift and conflict unnoticed, clinical experience is rarely reusable across planners, and stochastic LLM critics miss deterministic execution errors. We present EchoMERIT (Memory-Enhanced Reasoning with Integrated Tool Verification), a closed-loop echocardiography agent framework with three components. An asymmetric deterministic verification harness audits tool outputs, physiological consistency, formulas, units, and evidence citations through bounded self-correction, refuses out-of-scope queries, and supplies process signals for policy learning, all without an auxiliary verifier LLM. Embedded in the harness, attribution-conditioned visual error calibration (Attr-Corr) pairs frozen-encoder gradient attribution maps with raw predictions to correct residual errors without retraining foundation models. A read-only clinical experience memory distills calibration priors and workflow playbooks offline. On a four-scope benchmark we construct from MIMIC-IV-Echo and EchoNet, these modules improve local and frontier planners without weight updates; with verification-guided training, an 8B planner rises from 56.6% to 70.3% concept-grounded Study accuracy, matching frontier configurations, while invalid tool calls drop from 0.56 to 0.01 per query. On EchoNet-Dynamic, Attr-Corr outperforms scalar and shuffled-attribution controls and reduces ejection-fraction error 5.2 times more than LoRA-tuned VLMs. EchoMERIT further generalizes to held-out tasks while reliably refusing unsupported queries.
