---
title: "Entity Matching using Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.34626"
tags: ["实体匹配", "决策模型", "模型级联"]
---

# Entity Matching using Decision Models

零样本评测六种决策模型用于实体匹配，最佳模型超过Ditto且成本不足前沿LLM的1%。

[阅读原文](https://arxiv.org/abs/2610.34626)

## 内容

arXiv:2610.34626v2 Announce Type: replace-cross
Abstract: Entity matching is the task of deciding whether two records describe the same real-world entity. Current methods often rely on pre-trained language models (PLMs), which require task-specific fine-tuning, or on generative large language models (LLMs), which need no fine-tuning but are more expensive and slower than PLMs at matching large numbers of records. Decision models are a new class of pre-trained models that return probabilities for predefined answer options rather than generate free-form text. This paper presents an extensive experimental evaluation of decision models for entity matching. We evaluate six decision models in a zero-shot setting on eight benchmarks and compare them to frontier generative LLMs and the fine-tuned PLM-based matcher Ditto. Without task-specific training data, the best decision model exceeds Ditto in mean F1 score and stays a few F1 points below the frontier LLMs at less than 1% of their cost. We show that three of the decision models produce well-calibrated match probabilities. We then explore two approaches to improving F1 scores at the expense of higher costs: First, we investigate model cascades that defer the least certain record pairs to a frontier LLM, increasing the mean F1-scores of the four strongest decision models by 2.7-4.8 percentage points. These cascades achieve F1-scores that do not differ significantly from those obtained by applying the frontier LLM to all record pairs, while reducing costs by factors of 2.5 to 5.1. Second, we employ an LLM to label a development set, which we use to select in-context demonstrations or to derive matching rules. These approaches raise the mean F1 score less than the model cascades. The cascade combining the best decision model with an ensemble of three frontier LLMs achieves an F1 score that does not differ significantly from that of the frontier LLM ensemble alone, at less than one-fifth of its cost.
