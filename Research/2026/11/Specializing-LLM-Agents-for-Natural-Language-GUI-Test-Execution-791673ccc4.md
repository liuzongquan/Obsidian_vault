---
title: "Specializing LLM Agents for Natural Language GUI Test Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35800"
tags: ["GUI测试", "多智能体", "LLM能力分配"]
---

# Specializing LLM Agents for Natural Language GUI Test Execution

提出五智能体框架执行自然语言GUI测试，并按实测能力为任务分配不同LLM。

[阅读原文](https://arxiv.org/abs/2611.35800)

## 内容

arXiv:2611.35800v1 Announce Type: cross
Abstract: Executing natural language (NL) test cases directly on graphical user interfaces (GUIs) with large language model (LLM) agents can reduce the cost of developing and maintaining test scripts. However, existing approaches use relatively general-purpose agent architectures, limiting their ability to exploit differences between LLMs across testing capabilities. We address this limitation with a five-agent framework that decomposes GUI test execution into specialized agents and enables capability-specific LLM assignment based on measured performance for each task. To obtain reliable capability measurements, we introduce verified interaction with context replacement, which detects silent interaction failures and prevents corrupted GUI states from propagating to subsequent evaluations. Experiments with 11 locally deployable LLMs reveal substantial performance differences across capabilities, which supports the need for optimizing the agent assignement.
