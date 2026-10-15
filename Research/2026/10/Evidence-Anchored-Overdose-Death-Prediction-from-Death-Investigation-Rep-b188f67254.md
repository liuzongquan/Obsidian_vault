---
title: "Evidence-Anchored Overdose Death Prediction from Death Investigation Reports"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19556"
tags: ["过量死亡预测", "死亡调查报告", "证据锚定解释"]
---

# Evidence-Anchored Overdose Death Prediction from Death Investigation Reports

提出从死亡调查报告自动分类疑似过量死亡的框架并生成专家知识引导的解释，发现先解释后预测的流水线模型最佳，比在用的规则系统高15%。

[阅读原文](https://arxiv.org/abs/2610.19556)

## 内容

arXiv:2610.19556v1 Announce Type: new
Abstract: Confirmation of overdose deaths in the United States is often delayed due to the complexities of certifying drug-involved deaths. Death investigation reports represent a rich but underutilized data source that could be used to predict whether a death is a suspected overdose (i.e., a death preliminarily identified as an overdose prior to the final cause and manner of death determination). We present an automated framework that classifies suspected overdoses from death investigation reports, while producing supporting explanations guided by expert knowledge. Through an expert-guided design process, we investigate 1) what type of explanations are best for model prediction performance, and 2) which architecture is better suited for this task: pipeline models that rationalize first and then predict, or self-rationalizing models that jointly predict and rationalize? Our experiments show that a pipeline model with explanations grounded in the input death investigation reports outperforms the other settings. Our best model also outperforms a rule-based system currently in deployment by 15%, while allowing expert interventions for final decisions.
