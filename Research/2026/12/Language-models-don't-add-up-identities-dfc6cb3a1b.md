---
title: "Language models don't add up identities"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01930"
tags: ["身份预算", "人口群体", "LLM调查"]
---

# Language models don't add up identities

提出身份预算衡量模型联合使用多重人口身份的能力，六个指令模型接近1而人类约1.7。

[阅读原文](https://arxiv.org/abs/2612.01930)

## 内容

arXiv:2612.01930v1 Announce Type: new
Abstract: Researchers increasingly ask language models to answer surveys as members of demographic groups, especially the small intersections that real surveys sample poorly. We ask what a model does with two identities at once. The identity budget measures it: regress how far an intersection's answers move from an unmarked baseline on how far each of its two features moves them alone, and add the coefficients, so that a model using both features fully scores two and one using a single feature scores one. On Indian intersections of religion, caste, region and gender, six instruction-tuned models from three families have budgets near one, while respondents to Pew's Religion in India survey have about 1.7; for Gemma 2 9B the gap is +0.888 [+0.745, +1.038]. Budgets estimated from sampled answers are biased by noise, so we calibrate each one against synthetic profiles with a known budget, passed through the same pipeline. The calibration also shows that sampling density matters: with one sampled answer per profile, models often copy a single-feature answer verbatim into the intersection, which pins that cell's budget at one. On the original study's US setup, Gemma 2 9B shows the same gap.
