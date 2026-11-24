---
title: "Formally-Verifiable and Human-Interpretable RTL Generation with LLM-Guided Stepwise Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19387"
tags: ["RTL生成", "逐步精化", "形式化验证"]
---

# Formally-Verifiable and Human-Interpretable RTL Generation with LLM-Guided Stepwise Refinement

提出LLM引导逐步精化的可验证RTL生成框架，每步设计决策均形式验证且可追溯。

[阅读原文](https://arxiv.org/abs/2606.19387)

## 内容

arXiv:2606.19387v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) are accelerating register-transfer level (RTL) development, but ensuring the correctness of generated designs remains a major challenge. Existing LLM-driven workflows rely heavily on simulation-based verification, which provides limited correctness guarantees, and often offer little insight into the design decisions behind the generated RTL. We present a framework for LLM-guided, correct-by-construction RTL generation that combines the generative capabilities of LLMs with the mathematical rigor of stepwise refinement. The framework translates natural-language requirements into a formal hardware contract and progressively refines the contract into an implementation. At each refinement step, the LLM proposes a design decision, while the refinement engine applies the corresponding transformation only after formally verifying its correctness. The resulting program is formally verified against the contract and then translated into synthesizable RTL. The recorded derivation allows every line of generated RTL to be traced back to the design decisions and requirements that motivated it. Beyond generating verified implementations, the framework provides reliable verification feedback and reusable design experience, laying the foundation for self-improving hardware generation.
