---
title: "Co-DSL: Human-LLM Co-design of Reusable Spatial Concepts for Layout Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15290"
tags: ["Co-DSL", "布局生成", "人机协同"]
---

# Co-DSL: Human-LLM Co-design of Reusable Spatial Concepts for Layout Generation

提出Co-DSL框架，让用户与LLM协同设计可复用空间概念，通过概念图求解布局，在五个布局域验证有效。

[阅读原文](https://arxiv.org/abs/2610.15290)

## 内容

arXiv:2610.15290v1 Announce Type: cross
Abstract: We present Co-DSL, a framework in which users and LLMs co-design reusable spatial concepts for layout generation. In the first stage, our system allows users to create a library of personalized operations. To add a concept, a user provides a description, which the LLM converts into an initial implementation. The user can then observe the concept's execution behavior over example scenarios and provide lightweight feedback to the LLM, which revises the concept's implementation logic. In the second stage, given a library, an LLM can author a layout program that meets a new layout request from a user. Executing a layout program instantiates a concept-graph, a declarative composition of library concepts. In this way, we require the LLM only to specify which concepts should hold, while we use a solver to search for a layout that satisfies them. Across five spatial layout domains, we find that Co-DSL libraries let LLMs capture layout patterns that are challenging for prior fixed-operation systems, and demonstrate that our concept-graph representation is needed for LLMs to reliably compose concepts together. We further find that Co-DSL lets LLMs author generative layout programs that expose high-level parametric controls users can manipulate to explore a distribution of related layouts without re-prompting.
