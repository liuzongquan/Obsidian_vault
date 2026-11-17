---
title: "Read Before You Fit: Text-Derived Constraints for Discovering Differential Equations from Noisy Biological Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19779"
tags: ["ODE发现", "文本约束", "生物系统"]
---

# Read Before You Fit: Text-Derived Constraints for Discovering Differential Equations from Noisy Biological Data

提出P2C智能体框架，将生物系统文本转为形式约束，在噪声观测下改进ODE结构发现。

[阅读原文](https://arxiv.org/abs/2611.19779)

## 内容

arXiv:2611.19779v1 Announce Type: new
Abstract: Large language models are increasingly used for scientific equation discovery. However, most existing methods are strongly data-driven and assume sufficiently clean and representative observations. This assumption is problematic in biological systems, where individual-level measurements are often sparse, noisy, heterogeneous, and expensive to obtain. While the underlying mechanisms are extensively described in scientific text, they are not explicitly used for the LLM based modeling of such systems. We introduce P2C, an agentic framework that translates textual descriptions of biological systems into a typed set of formal constraints, and use these constraints to restrict candidate ordinary differential equation (ODE) structures before numerical fitting. P2C consists of five stages: Text2Constraint extraction, ODE discovery, symbolic verification, parameter fitting, and model scoring. We evaluate P2C on four published ODE systems of acute inflammation and immune regulation, under clean and noisy observations. By progressively degrading the numerical evidence, we isolate when textual domain knowledge contributes beyond regression alone. Across the four systems, adding Text2Constraint reduces the worst form error from 1.397 to 0.499 on clean data and from 13.096 to 1.095 for data perturbed with Gaussian noise of $\sigma=0.1$; P2C also achieves lower form error and trajectory error than several LLM-based baselines over the tested noise range.
