---
title: "AI Alignment for Digital Democracy: Fairer Voters Representation against LLM Biases"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32780"
tags: ["LLM选民模拟", "人口偏见", "AI对齐"]
---

# AI Alignment for Digital Democracy: Fairer Voters Representation against LLM Biases

研究LLM模拟选民的人口统计偏差，发现移除性别或教育信息可降低群体误差，常见对齐策略无效。

[阅读原文](https://arxiv.org/abs/2610.32780)

## 内容

arXiv:2610.32780v1 Announce Type: cross
Abstract: AI representation is emerging in digital democracy, assisting in voter emulation and decision-making. Large language models (LLMs) behave differently depending on the model, the prompt context, and the voter information they receive, representing some groups more accurately than others and potentially making the emulation unfair to certain groups. We investigate demographic biases in LLM-emulated electorates: how accurately LLMs represent individual votes, whether some voter groups are represented more accurately than others, and whether AI alignment can reduce these disparities without sacrificing overall accuracy. Using three U.S. presidential elections, we compare a closed-source and an open-source LLM across voters' demographic features and test AI alignment strategies toward fairer voter representation. Removing gender from the voter profile reduces the largest group error of the models by 22-42%, and removing education reduces it by 64%, whereas removing self-reported race increases the mean group error by over 40%, all without lowering accuracy. Common alignment strategies, such as repeated queries or fairness instructions, do not reduce these errors and can double them.
