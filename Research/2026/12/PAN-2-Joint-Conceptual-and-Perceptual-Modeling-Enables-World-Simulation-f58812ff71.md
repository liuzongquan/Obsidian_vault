---
title: "PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38268"
tags: ["PAN 2", "世界模型", "物理智能"]
---

# PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning

PAN 2结合LLM概念状态预测与自训练潜扩散感知预测，6D-PI得分84.5%，全计划完成率34.0%。

[阅读原文](https://arxiv.org/abs/2611.38268)

## 内容

arXiv:2611.38268v1 Announce Type: cross
Abstract: Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce predictions that can be checked against observations, letting an agent reason about the outcomes of its choices before acting. We build PAN 2, an open-source world model for these requirements, by combining a pretrained large language model (LLM), which predicts the next conceptual state as a structured, time-grounded description, with a latent diffusion model (LDM) we pretrain from scratch on large-scale visual data to predict the corresponding perceptual state, within a generative latent prediction (GLP) architecture. We examine six dimensions of physical intelligence (6D-PI) that faithful simulation requires, from physical consistency to viewpoint invariance, and the simulation of multi-step plans, checking every step. PAN 2 scores 84.5% on 6D-PI, exceeding or competitive with leading open-weight and proprietary baselines, and achieves the highest full-plan completion (34.0%, with 75.1% step completion). Full-plan completion follows a compounding curve that predicts rapid growth as per-step reliability improves. Both LLM-based conceptual and LDM-based perceptual reasoning prove essential: without either, full-plan completion drops to 0% and step completion collapses. PAN 2 also simulates conditions absent from its training data, enabling counterfactual reasoning, and supports agents that learn from simulated interaction. These findings point towards general-purpose world simulators that learn faithful, actionable physical reasoning from observed data and interaction.
