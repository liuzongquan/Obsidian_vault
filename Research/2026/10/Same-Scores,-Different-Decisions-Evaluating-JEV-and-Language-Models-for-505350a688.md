---
title: "Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.27678"
tags: ["ContractNLI", "决策评估", "法律文书"]
---

# Same Scores, Different Decisions: Evaluating JEV and Language Models for Legal Document Understanding

在ContractNLI上用重复请求评估Jev与九个语言模型，揭示准确率不变下的决策翻转。

[阅读原文](https://arxiv.org/abs/2609.27678)

## 内容

arXiv:2609.27678v2 Announce Type: replace
Abstract: Aggregate accuracy summarizes how often a model is correct, but not which judgments remain correct when requests change. We evaluate Jev and nine language models on ContractNLI, with repeated requests that preserve the contract and target while varying visible hypotheses, requested answers, and output order. A four-model follow-up adds an equal-call repetition control and coverage of the remaining test contracts. Corrections and regressions can cancel, leaving unchanged accuracy despite changed decisions; consistent answers can also preserve errors. Majority voting over recorded responses yields small, uncertain gains, with repeated wrong answers accounting for much of the observed error. Gold-class diagnostics further reveal different error profiles behind aggregate model rankings. Resource comparisons add distinct trade-offs: Jev is cheapest and fastest for the joint baseline, while hosted language models achieve higher accuracy. Together, these findings connect decision-level evaluation to whether additional calls improve correctness and what the resulting decisions cost.
