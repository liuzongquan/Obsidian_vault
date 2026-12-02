---
title: "GoldToken: Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01068"
tags: ["GoldToken", "动作质量评估", "蹦床"]
---

# GoldToken: Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics

提出GoldToken对蹦床体操进行动作级评估与金牌范例检索，在201套动作上验证动作特征略降低评分误差但检索无明显增益。

[阅读原文](https://arxiv.org/abs/2612.01068)

## 内容

arXiv:2612.01068v1 Announce Type: new
Abstract: Action quality assessment (AQA) commonly estimates routine-level performance scores from video, but these scores do not identify individual movements that may warrant closer examination. In trampoline gymnastics, official total and execution scores provide routine-level supervision, while element-level deduction annotations are unavailable. We investigate what can be recovered from these scores and whether gold-exemplar comparisons can support the review of individual elements. GoldToken automatically segments routines and extracts element-level motion descriptors. It separates a reference-free model trained to estimate official total scores from an element-review branch trained on routine-level execution marks. The review branch ranks elements by their deviations from reference memories organised by automatically estimated element classes, and retrieves comparison examples from training routines selected using execution-score rankings within the competition and round. We evaluated 201 routines from 79 athletes using repeated athlete-grouped cross-validation, alongside a separate controlled synthetic study. Adding motion to routine content yielded a mean absolute error of 4.78 versus 4.97 points (95\% confidence interval for the paired difference: $-0.45$ to $0.06$), while reference comparisons provided no clear scoring advantage. Motion retained a modest adjusted association with execution, but selected element deviations showed no clear association with execution. In the synthetic study, quality rankings depended on the assumed feature--quality relationship and were similar with and without routine-score supervision. GoldToken provides candidate elements and reference comparisons for further examination, but without element-level deduction labels, these outputs cannot be interpreted as verified execution errors, and their practical value for coaching remains to be established.
