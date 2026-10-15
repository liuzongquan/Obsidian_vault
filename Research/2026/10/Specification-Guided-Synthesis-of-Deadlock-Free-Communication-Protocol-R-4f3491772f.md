---
title: "Specification-Guided Synthesis of Deadlock-Free Communication Protocol Refinements with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.27964"
tags: ["Syntropy", "会话类型", "协议细化"]
---

# Specification-Guided Synthesis of Deadlock-Free Communication Protocol Refinements with Large Language Models

提出Syntropy，结合多方会话类型规范与LLM合成无死锁的通信协议细化，有效性达95.6%-99.5%。

[阅读原文](https://arxiv.org/abs/2607.27964)

## 内容

arXiv:2607.27964v3 Announce Type: replace-cross
Abstract: Ensuring behavioural correctness in communication protocols is a central challenge in distributed software systems, as subtle inconsistencies can lead to deadlocks. In such settings, protocol refinement - the safe substitution of a protocol that preserves correctness and compatibility with other components - is essential. Large language models (LLMs) have demonstrated strong capabilities in code generation and program synthesis, yet lack mechanisms to reliably produce outputs with correct behaviour. Formal specification approaches, such as multiparty session types (MPST), offer rigorous guarantees, including deadlock freedom, but provide limited support for automatically constructing protocol refinements. In this paper, we present Syntropy, a framework for synthesising protocol refinements guided by MPST specifications and LLMs. It incorporates refinement constraints directly into the generation process, ensuring the generated variants satisfy these guarantees. Our comprehensive evaluation indicates that Syntropy achieves 95.6%-99.5% validity while maintaining high syntactic correctness, and produces diverse, non-trivial refinements across multiple LLMs.
