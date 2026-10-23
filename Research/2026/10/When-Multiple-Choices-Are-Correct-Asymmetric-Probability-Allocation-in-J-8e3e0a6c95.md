---
title: "When Multiple Choices Are Correct: Asymmetric Probability Allocation in Jev and Other Decision Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29217"
tags: ["GPT-6 Luna", "概率校准", "多正确答案"]
---

# When Multiple Choices Are Correct: Asymmetric Probability Allocation in Jev and Other Decision Models

论文评测 Jev、Liquid d1 与 GPT-6 Luna 的概率分配，发现正确选项常被赋予低于均匀概率的值。

[阅读原文](https://arxiv.org/abs/2610.29217)

## 内容

arXiv:2610.29217v1 Announce Type: cross
Abstract: Decision models return normalized probability distributions over candidate choices, which downstream applications can use to select among choices. Although their providers emphasize the reliability of these probabilities, calibration on tasks with a single correct choice does not establish their reliability when multiple choices are correct. We evaluate three decision models (Jev, Liquid d1, and GPT-6 Luna Decisions) on three diverse datasets (MetaTool, HotpotQA, and ECtHR) to study probability allocation and thresholding. Even when models rank every correct choice above every distractor, in 28% to 50% of those lists, at least one correct choice receives a probability below the uniform probability of 1/n, where n is the number of choices. We also present each model with five identical copies of a correct choice and observe probability disparities, with mean gaps ranging from 17 to 79 percentage points. We further show how these allocation disparities affect the recovery of multiple correct choices under probability thresholding. Decision-model probabilities can rank correct choices, but a probability threshold does not identify the set of correct choices.
