---
title: "From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM-Extracted Financial Disclosures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37293"
tags: ["SEC 10-K", "LLM抽取", "规则敏感性"]
---

# From Prompt to Variable: How Acceptance, Section, and Label Rules Shape LLM-Extracted Financial Disclosures

以15,600份10-K文件复现LLM抽取，显示接受规则、章节与标签选择会反转财务契约困境回归结论。

[阅读原文](https://arxiv.org/abs/2611.37293)

## 内容

arXiv:2611.37293v1 Announce Type: cross
Abstract: Two researchers using identical large language models (LLMs), prompts, and source documents can construct different financial variables and reach opposing empirical conclusions. Using 15,600 SEC Form 10-K filings (2000-2025) processed by four LLM configurations, I hold stored responses fixed and replay them under alternative acceptance, section, and label rules. First, all-or-nothing acceptance discards passing shock outputs whenever a companion output fails verification, favoring shorter, more recent disclosures. Separate acceptance raises four-configuration common-sample coverage for current/past shocks from 77.6% to 98.6% and reduces the width of Manski bounds on recorded shock incidence among substantive sections from 25.0 to 1.6 percentage points. Second, adding Business and Management's Discussion and Analysis to Risk Factors and counting a residual macroeconomic label increases measured current/past shock incidence from 33.7% to 89.4% in one configuration. Alternative label rules identify different sets of newly exposed filings even when aggregate increments nearly match. Together, section and label choices reverse covenant-distress regression coefficients across all four configurations, with detectable changes in two. Blind audits by two LLM judges, not validated against human coders, find no detectable loss in strict validity among recovered or added records, but consistently lower validity for residual labels. I provide a dataset release checklist and show why reproducible LLM-based measurement requires specifying acceptance rules, source sections, and counted labels alongside models and prompts.
