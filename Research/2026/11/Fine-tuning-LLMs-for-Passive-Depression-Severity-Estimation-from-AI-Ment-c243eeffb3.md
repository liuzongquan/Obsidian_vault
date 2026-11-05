---
title: "Fine-tuning LLMs for Passive Depression Severity Estimation from AI Mental Health Dialogue"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17973"
tags: ["抑郁症筛查", "PHQ-9", "Qwen3.5"]
---

# Fine-tuning LLMs for Passive Depression Severity Estimation from AI Mental Health Dialogue

微调Qwen3.5-27B从AI心理健康对话预测PHQ-9，held-out MAE 3.98、AUC 0.88。

[阅读原文](https://arxiv.org/abs/2606.17973)

## 内容

arXiv:2606.17973v2 Announce Type: replace
Abstract: Depression is a leading cause of disability worldwide, yet validated questionnaires such as the Patient Health Questionnaire-9 (PHQ-9) often go uncompleted, yielding sparse, biased data. Users of AI mental health applications often describe their mood, sleep and functioning unprompted, producing a continuous record of symptoms. Here, we predict PHQ-9 scores from these conversations alone. As in many clinical language tasks, labels are scarce and imbalanced. We address both by fine-tuning Qwen 3.5 27B with a regression head and augmenting 3,111 ground-truth labels with pseudo-labels from a frontier reasoning model and iteratively trained intermediate models, expanding to 5,524 users with more balanced scores. On 422 held-out users, the model achieved MAE $= 3.98$, Pearson $r = 0.67$, and AUC $= 0.88$ at the clinical threshold (PHQ-9 $\geq 10$); AUC was $> 0.80$ across severity thresholds from PHQ-9 $\geq 3$ to PHQ-9 $\geq 24$, demonstrating that the model captures depression severity across the full clinical spectrum. These results support passive depression monitoring without self-report.
