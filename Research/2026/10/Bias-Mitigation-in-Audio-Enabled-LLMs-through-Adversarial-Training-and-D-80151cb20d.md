---
title: "Bias Mitigation in Audio-Enabled LLMs through Adversarial Training and Distillation Methods"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21763"
tags: ["AuLLM", "性别去学习", "蒸馏"]
---

# Bias Mitigation in Audio-Enabled LLMs through Adversarial Training and Distillation Methods

用对抗方法让音频大模型遗忘性别感知而不损失其他任务性能，并将该性别无关模型蒸馏为可感知但一致回应的模型。

[阅读原文](https://arxiv.org/abs/2610.21763)

## 内容

arXiv:2610.21763v1 Announce Type: new
Abstract: Audio-enabled large language models (AuLLMs) allow users to interact with them simply by talking to them, without the need for an intermediate transcription. This expands the model's accessibility and capabilities by encoding non-verbal cues. However, using non-verbal cues may lead to biased behaviour based on the attributes inferred (or assumed) from them. In this work, we focus on the gender attribute and show that models' perception of it can be unlearned using adversarial methods without a loss in performance on other benchmarked tasks. Such models are useful in situations where gender inference is unwanted. However, in other practical settings, gender perception (without bias) may be desired.As a less radical measure, we distil the gender-agnostic model, creating a model that perceives gender but responds similarly to the gender-agnostic teacher, unless explicitly asked.We apply our newly proposed methods to three AuLLMs and obtain satisfactory results in the gender-unlearning part and partially satisfactory results in the distilling part.
