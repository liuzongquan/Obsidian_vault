---
title: "Suppressed or Absent? A Statistical Test for Language Model Unlearning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40372"
tags: ["遗忘学习", "统计检验", "知识抹除"]
---

# Suppressed or Absent? A Statistical Test for Language Model Unlearning

提出区分知识被抑制与真正缺失的统计检验，证明审计者微调后准确率不超过数据隐含的随机水平。

[阅读原文](https://arxiv.org/abs/2611.40372)

## 内容

arXiv:2611.40372v1 Announce Type: new
Abstract: Unlearning methods try to make a language model forget chosen facts, yet a little fine-tuning often brings the facts back. We ask when a model that no longer gives the forgotten answers still holds them. We call knowledge absent when the model carries no information about the forgotten answers beyond what the remaining training data implies. From this definition we derive a simple test, in which an auditor fine-tunes the model on a few forgotten facts and measures its accuracy on the others. We prove that when the knowledge is absent, no auditor beats on average a chance level computed from the remaining data and the facts it is shown, so false alarms stay below a chosen rate. The test detects suppression that a short change to the model undoes, given enough forgotten answers that the remaining data does not imply. Audits of outputs, internal representations and weights form a strict hierarchy, and gradient unlearning in a model of factual memory hides knowledge long before it erases it. Simulations and Gemma~3 and Llama~3.2 models with one to four billion parameters, trained on fictional medical facts, confirm these results. Fine-tuning on a few forgotten facts reveals knowledge in every unlearned model, including models whose answers show none of it, while models that never saw the facts are rarely flagged. On real facts from Wikidata, where a second model trained without the forgotten facts estimates the chance level, the test again flags every unlearned model.
