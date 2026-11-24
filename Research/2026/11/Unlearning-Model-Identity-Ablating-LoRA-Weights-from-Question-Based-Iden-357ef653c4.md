---
title: "Unlearning Model Identity: Ablating LoRA Weights from Question-Based Identity Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28650"
tags: ["LoRA消融", "模型身份", "Qwen3.5"]
---

# Unlearning Model Identity: Ablating LoRA Weights from Question-Based Identity Tuning

论文通过消融LoRA权重移除模型自我身份，在Qwen3.5-2B上完全移除且保留通用任务能力。

[阅读原文](https://arxiv.org/abs/2611.28650)

## 内容

arXiv:2611.28650v1 Announce Type: new
Abstract: Large Language Models are trained on diverse corpora containing outputs from proprietary teacher models and provider-curated sources. Models subsequently inherit embedded self-identity traits, persistently asserting specific proprietary names. Service providers of open-weight models frequently require the removal of model identity for downstream applications, such as custom interfaces, without exposing provider affiliations to end-users. Effective identity modification is therefore critical for customized model alignment and deployment. This study proposes a method to localize parameter-level representations of self-identity within low-rank adaptation modules to perform targeted weight ablation. By generating probing questions designed to elicit self-naming outputs and fine-tuning the base model on these responses, the approach identifies and ablates high-magnitude weights within the parameter set. Experimental results demonstrate that distilled identity traits reside within a localized subset of low-rank weights, achieving a complete removal rate in Qwen3.5-2B and a 10% rate in Gemma4-E2B while preserving general task capabilities. These findings confirm that ablating top-tier adaptation weights suppresses distilled self-identification without compromising broader model performance.
