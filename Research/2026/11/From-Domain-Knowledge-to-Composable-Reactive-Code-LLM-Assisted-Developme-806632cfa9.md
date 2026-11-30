---
title: "From Domain Knowledge to Composable Reactive Code: LLM-Assisted Development with Scenario-Based Programming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37342"
tags: ["场景编程", "反应式系统", "LLM代码生成"]
---

# From Domain Knowledge to Composable Reactive Code: LLM-Assisted Development with Scenario-Based Programming

在纸牌游戏中用场景化编程向LLM传达领域知识并生成策略场景，更丰富的场景化知识带来更高胜率。

[阅读原文](https://arxiv.org/abs/2611.37342)

## 内容

arXiv:2611.37342v1 Announce Type: cross
Abstract: Reactive systems must continuously respond to events and coordinate interacting behaviors, making code generation challenging: reliability depends not only on individual components but on how they compose at runtime. We investigate Scenario-Based Programming (SBP) in two complementary roles: as a structured medium for communicating domain knowledge to a Large Language Model (LLM), and as the target paradigm for generated extensions. We implement the Taki card game in SBP and ask an LLM to generate Python players using progressively richer SBP-cast domain knowledge. Separately, we ask the LLM to generate strategy scenarios that compose directly with the existing implementation. In controlled simulations, all generated strategies that we evaluated complete their runs without observed runtime errors, deadlocks, or draws. The generated SBP strategy also composes with an additional hand-authored scenario without observed execution failures. Richer SBP-cast domain knowledge is associated with stronger generated Python strategies: their win rate against a fixed random SBP baseline increases from 59.4% to 62.5%. The directly generated SBP strategy wins 64.9% against the same baseline and 51.2%--52.3% head-to-head against the generated Python strategies. These results suggest that SBP can serve both as a medium for communicating domain knowledge and as a composable target for reactive-system extensions.
