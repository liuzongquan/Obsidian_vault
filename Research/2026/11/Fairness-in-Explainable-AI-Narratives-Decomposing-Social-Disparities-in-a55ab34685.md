---
title: "Fairness in Explainable AI Narratives: Decomposing Social Disparities in LLM-Generated Explanations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12592"
tags: ["XAIN", "解释公平性", "SHAP"]
---

# Fairness in Explainable AI Narratives: Decomposing Social Disparities in LLM-Generated Explanations

论文提出可解释AI叙事公平性框架与三重属性条件，在信用、教育、招聘数据上发现保真度、特征覆盖与情感均存在社会群体差异。

[阅读原文](https://arxiv.org/abs/2611.12592)

## 内容

arXiv:2611.12592v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to translate technical explainable AI (XAI) artefacts such as SHAP into explanatory narratives (XAINs) for lay users. In high-risk domains, these explanations are often the main resource through which individuals can understand and contest adverse decisions. Yet LLMs are known to reproduce social bias, even from proxy variables alone, and fairness in XAINs remains unstudied. Because XAINs are bound to a ground-truth artefact, fairness concerns not only what a narrative says and how, but also whether it is equally faithful across social groups. We introduce fairness in XAINs as a new field of research and propose a framework that generates narratives under three conditions (protected attribute disclosed, withheld, or counterfactually swapped), allowing five comparisons that pinpoint the cause of disparities. We apply it to adversely classified instances from four datasets in credit scoring, education and employment, generating narratives with five LLMs, and evaluate faithfulness, feature coverage and sentiment. We find significant disparities across all datasets, metric families and models, arising in two ways. Faithfulness disparities result from feature values: LLMs make plausible but false statements, triggered by values that are unequally distributed across social groups. Feature coverage and sentiment disparities stem from the protected attribute itself: once it is disclosed, LLMs give less explanation to, or frame more negatively the narratives of, groups that have historically been discriminated against or are stereotypically associated with worse outcomes. A more faithful model removes the faithfulness disparities, and withholding protected attributes mostly removes the others, but neither suffices on its own. Fairness in XAINs should therefore be audited separately from the predictive model and its XAI artefact.
