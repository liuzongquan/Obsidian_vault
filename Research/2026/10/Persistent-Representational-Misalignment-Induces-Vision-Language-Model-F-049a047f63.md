---
title: "Persistent Representational Misalignment Induces Vision-Language Model Failures"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25252"
tags: ["表征错位", "VLM失效", "柏拉图表征假设"]
---

# Persistent Representational Misalignment Induces Vision-Language Model Failures

论证视觉与语言表征线性不可对齐是数据固有性质，规模难以消除，并与VLM可预测的泛化失败相关。

[阅读原文](https://arxiv.org/abs/2610.25252)

## 内容

arXiv:2610.25252v1 Announce Type: new
Abstract: Vision-language models (VLMs) fail at some tasks that are simple for humans---but why? We hypothesize that many such failures stem from VLMs' difficulties translating between vision and language representations, a misalignment the Platonic Representation Hypothesis predicts should disappear with scale. This paper is composed of two parts: in the first, we show that existing vision and language representations are linearly unalignable. This misalignment is an inherent property of the data and hence expected to persist regardless of either scale or the alignment's complexity. In the second, we demonstrate how this misalignment both leads to a predictably induced generalization failure and correlates with existing failure modes, where more representationally aligned VLM backbones accordingly exhibit fewer failures. Overall, these results imply representations will not become aligned simply given sufficient scale, providing evidence against a strong version of the Platonic Representation Hypothesis.
