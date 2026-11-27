---
title: "K12Vista: Exploring the Boundaries of MLLMs in K-12 Education"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.01676"
tags: ["K12Vista", "多模态基准", "过程评测"]
---

# K12Vista: Exploring the Boundaries of MLLMs in K-12 Education

发布覆盖5学科3.3万题的中文K12多模态基准，并构建80万条步骤级过程评分数据与过程评估模型K12-PEM。

[阅读原文](https://arxiv.org/abs/2506.01676)

## 内容

arXiv:2506.01676v2 Announce Type: replace
Abstract: Multimodal large language models have demonstrated remarkable reasoning capabilities in various visual tasks. However, their abilities in K12 scenarios are still systematically underexplored. Previous studies suffer from various limitations including narrow subject coverage, insufficient data scale, lack of diversity in question types, and naive answer-centric evaluation method, resulting in insufficient exploration of model capabilities. To address these gaps, we propose K12Vista, the most comprehensive multimodal benchmark for Chinese K12 subject knowledge understanding and reasoning to date, featuring 33,000 questions across five core subjects from primary to high school and three question types. Moreover, beyond the final outcome, we are also concerned with the correctness of MLLMs' reasoning processes. For this purpose, we meticulously compiles errors from MLLMs' reasoning processes and leverage an automated data pipeline to construct K12-PEM-800K, the largest process evaluation dataset offering detailed step-by-step judgement annotations for MLLMs' reasoning. Subsequently, we developed K12-PEM, an advanced process evaluation model that integrates an overall assessment of both the reasoning process and answer correctness. Moreover, we also introduce K12-PEBench, the first high-quality, human-annotated benchmark specifically designed for evaluating abilities of reasoning process evaluation.Extensive experiments reveal that current MLLMs exhibit significant flaws when reasoning within K12Vista, providing critical insights for the development of more capable MLLMs.We open our resources at https://github.com/lichongod/K12Vista.
