---
title: "ImplicitBBQ: Benchmarking Implicit Bias in Large Language Models through Characteristic Based Cues"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.01925"
tags: ["隐式偏见", "ImplicitBBQ", "特征线索"]
---

# ImplicitBBQ: Benchmarking Implicit Bias in Large Language Models through Characteristic Based Cues

发布ImplicitBBQ基准，用特征线索测六类人口维度隐式偏见，开放模型隐式偏见超显式六倍。

[阅读原文](https://arxiv.org/abs/2604.01925)

## 内容

arXiv:2604.01925v3 Announce Type: replace-cross
Abstract: Large Language Models increasingly suppress biased outputs when demographic identity is stated explicitly, yet may still exhibit implicit biases when identity is conveyed indirectly. Existing benchmarks use name based proxies to detect implicit biases, which carry weak associations with many social demographics and cannot extend to dimensions like age or socioeconomic status. We introduce ImplicitBBQ, a QA benchmark that evaluates implicit bias through characteristic based cues, demographically associated attributes that signal implicitly, across age, gender, region, religion, caste, and socioeconomic status. Evaluating 11 models, we find that implicit bias in ambiguous contexts is over six times higher than explicit bias in open weight models. Notably, this bias is distributed unevenly across demographics: caste emerges as the most severe while gender is the least affected. Safety prompting and chain-of-thought reasoning fail to substantially close this gap; even few-shot prompting, which reduces implicit bias by 79%, leaves caste bias at four times the level of any other dimension. These findings indicate that current alignment and prompting strategies address the surface of bias evaluation while leaving demographically associated stereotypic associations largely unresolved. We publicly release our code and dataset for model providers and researchers to benchmark potential mitigation techniques.
