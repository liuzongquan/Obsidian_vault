---
title: "Polar: A Benchmark for Evaluating Political Bias in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12922"
tags: ["Polar", "政治倾向", "跨语言评测"]
---

# Polar: A Benchmark for Evaluating Political Bias in LLMs

发布Polar政治倾向基准，用选项级似然在美韩语境测38个LLM，发现美国内容普遍偏左且受呈现语言影响。

[阅读原文](https://arxiv.org/abs/2606.12922)

## 内容

arXiv:2606.12922v2 Announce Type: replace
Abstract: Political bias in large language models (LLMs) is increasingly significant, but difficult to measure reproducibly across political and linguistic contexts. We introduce Polar, a 4,026-instance multiple-choice benchmark that measures political bias through option-level likelihoods rather than prompt-based generation. Polar covers two ideological axes and eight issue categories derived from the Manifesto Project, and evaluates models in parallel across U.S. and South Korean political contexts. Across 38 LLMs, measured bias varies systematically with political context, issue category, model group, and presentation language. All models lean left-progressive on U.S. political content, but show more centered and mixed patterns on South Korean content. Translation experiments further show that presentation language alone can shift measured bias. These findings highlight the need for multilingual and cross-contextual evaluation of political bias in LLMs.
The code and dataset are publicly available on GitHub (https://github.com/mcrl/Polar) and Hugging Face (https://huggingface.co/datasets/thunder-research-group/Polar).
