---
title: "Internal, Verbalised, and Perceived Confidence in Multilingual LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37283"
tags: ["置信度校准", "多语言LLM", "不确定性"]
---

# Internal, Verbalised, and Perceived Confidence in Multilingual LLMs

构建覆盖七种语言的LLM置信表达分布数据集，发现英语校准最佳，logit提取优于语言化数值置信。

[阅读原文](https://arxiv.org/abs/2611.37283)

## 内容

arXiv:2611.37283v1 Announce Type: new
Abstract: As large language models (LLMs) are increasingly used by humans across multiple languages, there is a need for models to express their uncertainty in a way that is well-calibrated, honest, and aligned to how users interpret it. We construct the first multilingual and distributional dataset of LLM linguistic expressions of confidence, spanning seven languages. Each expression is labelled with a corresponding probability distribution and the belief intervals labelled by native-speaker annotators. We argue that human understanding of linguistic hedges and expressions of confidence varies cross-linguistically, and it is fuzzy and at times vague, which makes the use of point estimates for confidence insufficient. We study expressions of confidence in LLMs both as linguistic and numerical verbalisations, and as internal token-probability and and consistency-based signals. We find that, in the multiple-choice-question setting, across elicitation methods, English is better calibrated than the other languages studied, and that models lose calibration when attempting to surface uncertainty, with logit extraction achieving the best calibration, followed by consistency-based methods and linguistic confidence, while verbalised numerical confidence exhibits the poorest calibration. Additionally, instruction tuning enhances discrimination but degrades calibration for internal methods, whereas it consistently improves calibration for verbalisation-based methods.
