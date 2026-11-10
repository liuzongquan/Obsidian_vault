---
title: "Approximate Recall, Approximate Forecasts: Recall as a Diagnostic for LLM Forecasting Errors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10891"
tags: ["召回保真度", "LLM预测", "预测市场"]
---

# Approximate Recall, Approximate Forecasts: Recall as a Diagnostic for LLM Forecasting Errors

提出Recall Fidelity Score指标，量化LLM内部知识不精确如何传导为未来事件预测误差。

[阅读原文](https://arxiv.org/abs/2611.10891)

## 内容

arXiv:2611.10891v1 Announce Type: new
Abstract: Large Language Models (LLMs) exhibit approximate recall: they retain coarse associations about past events while losing fidelity on specific details. Past research on LLMs has quantified different models' forecasting ability in real-world events using prediction markets, but has not studied how losing said fidelity impacts their forecasting abilities. For example: while an LLM correctly recalls that the answer to: ''Did Anna Sawai win the Best Drama Actress in the 76th Emmy Awards?'' is ''Yes,'' it incorrectly states the event date as September 22 rather than September 15. In this paper, we introduce a novel metric called the Recall Fidelity Score to study how imprecision in internalized knowledge propagates to forecasting capability on future events. On resolved historical markets, we find that higher local recall fidelity around semantically similar past events predicts lower forecasting error on resolved markets, and the same signal predicts smaller distance from open markets prices.
