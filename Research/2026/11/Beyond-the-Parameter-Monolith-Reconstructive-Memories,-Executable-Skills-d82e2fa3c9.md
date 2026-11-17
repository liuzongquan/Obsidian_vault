---
title: "Beyond the Parameter Monolith: Reconstructive Memories, Executable Skills, and Residual Assembly for Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04012"
tags: ["FEM-ASM", "外部记忆", "可执行技能"]
---

# Beyond the Parameter Monolith: Reconstructive Memories, Executable Skills, and Residual Assembly for Language Models

提出分离神经协调、文档状态与确定性执行的FEM-ASM架构，并用组件契约串联外部状态。

[阅读原文](https://arxiv.org/abs/2610.04012)

## 内容

arXiv:2610.04012v2 Announce Type: replace
Abstract: Can a language-model system grow its external state and use executable procedures without making every component part of one shared optimization process? We present FEM-ASM, an implemented architecture that separates neural coordination, document-state construction, and deterministic execution. Independent workers optimize document memories under a frozen codec and publish immutable, versioned artifacts. Executable skills return bounded computation results. Both enter a shared neural field through type-specific adapters, explicit support mappings, and a common residual-assembly operator. The resulting computation couples a quadratic consistency substep to a recurrent learned correction. We evaluate memory construction, controlled retrieval, positional readout, execution-result rendering, and evidence attachment with unchanged core weights. The experiments show that recoverable storage, successful retrieval, and successful neural use are distinct properties. Position-specific observations improve the tested memory and execution-result interfaces, while fixed-core attachment demonstrates that newly available evidence can affect predictions through the existing interface. The contribution is an architectural and engineering account of independently produced state participating in shared neural computation, with explicit component contracts, executable protocols, and released research artifacts.
