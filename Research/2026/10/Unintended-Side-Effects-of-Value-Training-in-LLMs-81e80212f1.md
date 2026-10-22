---
title: "Unintended Side Effects of Value Training in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29922"
tags: ["价值微调", "副作用", "Hofstede"]
---

# Unintended Side Effects of Value Training in LLMs

对四个指令模型按Hofstede价值维度微调，发现会意外改变未训练价值、风险偏好与安全特质。

[阅读原文](https://arxiv.org/abs/2610.29922)

## 内容

arXiv:2610.29922v1 Announce Type: cross
Abstract: As LLMs are increasingly deployed in value-sensitive contexts, aligning them with human values has emerged as a post-training objective in NLP, aimed at instilling additional values and guiding model behaviour. However, current evaluations remain narrow. Because values are interconnected, it is unclear how fine-tuning for specific values alters unrelated capabilities and behaviours. In this work, we adapt four instruction-tuned LLMs across individual Hofstede's value dimensions and evaluate them on both cross-value transfer and broader behaviours. We find that value-specific training produces unintended side effects on untrained values, risk preferences, social cognition, and safety traits. Consequently, we suggest that value alignment after post-training should incorporate broader behavioral evaluations, and we highlight the need to investigate where additional value training might best fit into the pipeline.
