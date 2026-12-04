---
title: "Feasible by Construction, Wrong by Interpretation: A Reference Architecture for Operational Decision Systems with Learned Interpreters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04764"
tags: ["参考架构", "发布门控", "LLM解读器"]
---

# Feasible by Construction, Wrong by Interpretation: A Reference Architecture for Operational Decision Systems with Learned Interpreters

为含学习式解读器的运营决策系统提出六层参考架构与五项可检查要求，并用Qwen2.5、Llama 3.1等回放验证违约率下降。

[阅读原文](https://arxiv.org/abs/2612.04764)

## 内容

arXiv:2612.04764v1 Announce Type: cross
Abstract: Source resolution can discard a correct interpretation of a supplier notice before it reaches the release gate, allowing a decision to violate a hard constraint. We specify five checkable requirements for a six-layer reference architecture and characterize when its release gate can guarantee compliance. Under the stated assumptions, a gate without further observation guarantees compliance almost surely if and only if every action in its release support is feasible in all states consistent with its observations. For linear constraints with interval-valued inputs, a box-robust gate guarantees compliance when the reported set contains the true state, the encoded constraints are correct, and execution follows the release. We compared two source-resolution rules in a paired post hoc replay on development data. We used stored replies to constructed capacity notices from models shown the output schema. Readings from Qwen2.5 and Llama 3.1 covered true capacity in 64 and 55 of 176 change-notice case-repeats, respectively. When the capacity master took precedence, 15 and 14 of those readings reached the planner. Giving single-source notices precedence reduced violations from 110 to 51 and from 141 to 70 at unchanged release rates, with lower delivered output. For Phi-4, violations changed from 25 to 24. The replay locates the loss of coverage in this implementation. The effect of the precedence rule on fresh notices remains unmeasured. Operational utility and independent semantic validation remain open.
