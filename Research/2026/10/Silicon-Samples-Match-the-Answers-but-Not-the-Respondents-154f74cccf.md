---
title: "Silicon Samples Match the Answers but Not the Respondents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30900"
tags: ["硅采样", "受访者覆盖", "LLM调查"]
---

# Silicon Samples Match the Answers but Not the Respondents

论文提出受访者覆盖差距 RCG，发现六个 LLM 生成的合成受访者无法覆盖真实人类回答组合。

[阅读原文](https://arxiv.org/abs/2610.30900)

## 内容

arXiv:2610.30900v1 Announce Type: new
Abstract: Silicon sampling generates survey respondents by having a large language model (LLM) answer a survey as a person with given demographic attributes, and the resulting synthetic populations are increasingly used in place of human ones. Existing evaluations focus on individual-answer accuracy, per-question answer distributions, and correlations across questions. None of these compares the respondents themselves, so a generator whose respondents have combinations of answers found in no human respondent can still score well if it reproduces every answer distribution. We propose the respondent coverage gap (RCG), which represents each respondent as a point defined by their complete answer profile and measures how far each human respondent is from the nearest generated one, relative to the distance between human samples. On two US social surveys, all six LLMs we evaluate leave human respondents uncovered, and under our main settings, they fall behind a baseline that samples each answer independently from the human marginals. Across the prompting and inference settings we test, every LLM has a higher RCG than a Gaussian copula fitted to the human data.
