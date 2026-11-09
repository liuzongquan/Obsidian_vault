---
title: "LittleLearner: Language Models Under Pedagogically Controlled Knowledge Exposure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.13545"
tags: ["LittleLearner", "课程学习", "预训练语料"]
---

# LittleLearner: Language Models Under Pedagogically Controlled Knowledge Exposure

发布88B token小学课程语料LittleCurriculum并训练5B模型LittleLearner，构建知识边界可控的语言模型沙盒。

[阅读原文](https://arxiv.org/abs/2608.13545)

## 内容

arXiv:2608.13545v3 Announce Type: replace-cross
Abstract: Modern language models are trained on heterogeneous web-scale text corpora. Consequently, studying knowledge and skill acquisition is difficult, as prior exposure to related content is hard to characterize. To address this challenge, we introduce LittleCurriculum, a curated 88B-token pretraining corpus tailored to U.S. elementary school material, explicitly excluding concepts, facts, and vocabulary taught above Grade 5. Training a 5B-parameter LLM from scratch on LittleCurriculum yields LittleLearner, a model with sufficient language competence for open-ended evaluation, yet with clear knowledge and capability boundaries mapped to interpretable curriculum guidelines. We release LittleCurriculum and LittleLearner as a developmentally restricted sandbox to study how models acquire, represent, and use data under a well-defined training scope. We illustrate the sandbox's utility in a first suite of experiments on injecting new knowledge through post-training and in-context learning. These methods let LittleLearner better utilize existing knowledge, but do not raise out-of-scope capabilities. Our findings underscore the value of this controlled environment for future investigations.
