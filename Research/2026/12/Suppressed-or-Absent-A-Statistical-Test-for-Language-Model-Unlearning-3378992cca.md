---
title: "Suppressed or Absent? A Statistical Test for Language Model Unlearning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40372"
tags: ["机器遗忘", "统计检验", "Gemma 3"]
---

# Suppressed or Absent? A Statistical Test for Language Model Unlearning

论文提出区分压制与缺失的遗忘统计检验，在Gemma 3与Llama 3.2上对所有遗忘模型均成功报警，未见过该知识的模型很少被误报。

[阅读原文](https://arxiv.org/abs/2611.40372)

## 内容

arXiv:2611.40372v2 Announce Type: replace
Abstract: An unlearned language model may no longer produce the forgotten answers, but with a little fine-tuning, it often does. How much of this is actually retained by the model? If the model's information about forgotten answers does not exceed what is implied in the rest of the training data, then this knowledge is called absent. The resulting test allows auditors to fine-tune the model with a small number of forgotten facts and then see how many other forgotten facts are correctly answered. We show that when knowledge is absent, the average accuracy of any auditor does not exceed the chance level calculated from the rest of the data and the facts shown to the auditor, so the false alarm rate does not exceed a chosen level. As long as there are enough forgotten answers that the rest of the data does not imply, the test can detect suppression that can be reversed with a short edit. We also show that audits of outputs, internal representations and edits form a strict hierarchy, and in key-value memories, gradient unlearning first hides knowledge and then deletes it much later. Simulation experiments confirm these results. On Gemma 3 and Llama 3.2 (one to four billion parameters) trained with fictional medical facts, the test flagged every unlearned model, including those whose answers did not reveal the knowledge, while models that had never seen these facts were rarely flagged. On real-world facts from Wikidata, where chance levels must be estimated, the conclusion is the same.
