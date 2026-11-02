---
title: "Imputation of Public Opinion Data with Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09351"
tags: ["LLM插补", "多重插补", "民意调查"]
---

# Imputation of Public Opinion Data with Large Language Models

在超500万条插补响应上评估LLM插补，最优上下文学习配置仅与统计基线持平且算力消耗高2-3个数量级。

[阅读原文](https://arxiv.org/abs/2606.09351)

## 内容

arXiv:2606.09351v2 Announce Type: replace
Abstract: Large language models (LLMs) are widely evaluated as simulators of survey responses, yet applied survey research mostly faces item nonresponse. Imputation fills in those missing values to restore the overall structure of a partially observed dataset and has its own well-defined evaluation criteria, which differ fundamentally from prediction accuracy. We present the first evaluation of LLM imputation against proper multiple-imputation metrics and statistical baselines on more than 5 million imputed responses from four public opinion surveys under various missingness mechanisms. We evaluate in-context learning (ICL) for this task by investigating 84 ICL configurations and comparing the best-performing configurations on six open-weight LLMs. The strongest ICL approach improves on zero-shot persona prompting but remains, at best, competitive with statistical baselines (MICE PMM, TabPFN). ICL approaches are sensitive to survey topics and consume 2-3 orders of magnitude more compute. Moreover, prediction metrics commonly used in LLM survey simulation (macro-F1, TVD) do not reliably track imputation quality. Our findings highlight the importance of fit-for-purpose evaluation for LLM imputation, where established multiple imputation remains the better default.
