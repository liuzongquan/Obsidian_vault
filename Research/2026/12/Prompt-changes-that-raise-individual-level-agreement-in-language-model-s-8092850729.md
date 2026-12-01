---
title: "Prompt changes that raise individual-level agreement in language model survey simulations can worsen distributional fit"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38418"
tags: ["LLM调查模拟", "提示词", "分布拟合"]
---

# Prompt changes that raise individual-level agreement in language model survey simulations can worsen distributional fit

研究发现提升LLM调查模拟个体一致性的提示改动可能恶化总体分布拟合。

[阅读原文](https://arxiv.org/abs/2611.38418)

## 内容

arXiv:2611.38418v1 Announce Type: new
Abstract: Large language models can simulate survey responses, but a prompt change may affect individual predictions and aggregate distributions differently. Three models predicted two vaccine attitudes of 340 respondents in the 2022 General Social Survey from six sociodemographic variables. Six prompts varied where party identification appeared and how profiles were presented. Under the base prompt, weighted agreement was below a cross-validated ordered logit benchmark in four of six model-item combinations. Placing party identification first in a formal survey-style prompt raised weighted agreement on confidence in federal oversight in two models after false discovery rate correction. The third model's smaller gain did not survive correction and came without lower squared error. Averaged across party positions, formal prompts raised Claude Sonnet 4.6's weighted agreement but worsened its distributional fit for that attitude, unlike in the other models. Consistent individual-level effects can coexist with model-specific distributional consequences, so each level needs separate validation.
