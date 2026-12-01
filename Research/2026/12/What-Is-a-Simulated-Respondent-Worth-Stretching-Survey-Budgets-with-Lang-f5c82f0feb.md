---
title: "What Is a Simulated Respondent Worth? Stretching Survey Budgets with Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38214"
tags: ["LLM调查模拟", "受访者当量", "预算"]
---

# What Is a Simulated Respondent Worth? Stretching Survey Budgets with Language Models

提出以等效真实受访者数衡量LLM调查模拟器价值，16个模拟器相当于6-23名受访者。

[阅读原文](https://arxiv.org/abs/2611.38214)

## 内容

arXiv:2611.38214v1 Announce Type: new
Abstract: High-quality surveys are expensive, and language models are increasingly used as simulators to stretch fieldwork budgets. To determine where they save interviews, we measure any simulator in units of real respondents: a simulator is worth $r$ respondents if its predictions match the average accuracy of $r$ random people. Under optimal weighting, pooling $n$ independent real respondents with a simulator worth $r$ yields an estimate worth $n+r$. Across 961 questions from seven survey programmes, sixteen simulators from six developers are worth 6 to 23 respondents, and 7 to 49 on 250 post-training poll questions. Combining simulators saves almost nothing because they share most errors: all sixteen reach 25 respondents, barely above the best single model (23). Real answers from the same survey help far more, as within-model error overlap lets known answers cancel errors on related items. For the strongest simulator, twelve other models add only 1.5 respondents, whereas prompting with real results from three other questions adds 7, and half the survey adds 19. For a demographic or political subgroup, the strongest simulator alone is worth 27 group respondents and the overall result 15; prompted with that overall result, it reaches 163. All findings replicate on two held-out later poll reports, yielding a playbook for stretching survey budgets alongside real respondents.
