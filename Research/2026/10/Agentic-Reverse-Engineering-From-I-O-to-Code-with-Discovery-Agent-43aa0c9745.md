---
title: "Agentic Reverse Engineering: From I/O to Code with Discovery Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15334"
tags: ["IO2Code", "逆向工程", "DIO-Agent"]
---

# Agentic Reverse Engineering: From I/O to Code with Discovery Agent

提出DIO-Agent，将输入输出到代码的逆向工程建模为进化搜索，并构建IO2CodeBench基准。

[阅读原文](https://arxiv.org/abs/2605.15334)

## 内容

arXiv:2605.15334v2 Announce Type: replace-cross
Abstract: The automatic synthesis of a program from any form of specification is regarded as a holy grail of computer science. Fueled by LLMs, NL2Code has achieved tremendous success, yet the fundamentally more challenging task of synthesizing programs from input-output behavior, which we refer to as IO2Code, remains largely unsolved. Whereas NL2Code can exploit the semantic alignment between natural language and code acquired during pretraining, IO2Code requires recovering underlying principles from concrete computational behavior, navigating a vast and underspecified hypothesis space. To address this, we propose DIO-Agent, a discovery agent that performs agentic reverse engineering from input-output behavior to code. Our method frames IO2Code as an evolutionary search over discrete program space, in which an LLM serves as the mutation operator and concrete error signals from execution guide each mutation. To prevent the search from wandering into structurally complex yet incorrect dead ends, we introduce the Transformation Priority Premise as a mutation prior that biases the LLM toward the simplest hypothesis consistent with current evidence, progressively escalating from constants to conditionals to iteration only when simpler constructs are insufficient. To facilitate systematic study, we further construct an IO2CodeBench spanning multiple difficulty levels. Extensive experiments show that DIO-Agent consistently outperforms both traditional program-by-example method and SOTA evolution-agent baselines across all difficulty levels and various LLMs, while substantially surpassing test-time scaling strategies with equivalent sampling budgets.
