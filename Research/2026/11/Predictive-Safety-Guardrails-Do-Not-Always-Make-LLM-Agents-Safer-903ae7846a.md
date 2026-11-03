---
title: "Predictive Safety Guardrails Do Not Always Make LLM Agents Safer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02815"
tags: ["安全护栏", "世界模型预测", "预测-动作缺口"]
---

# Predictive Safety Guardrails Do Not Always Make LLM Agents Safer

诊断预测式安全护栏发现，更强预测参与不带来单调安全收益，长程预测可靠性显著下降。

[阅读原文](https://arxiv.org/abs/2611.02815)

## 内容

arXiv:2611.02815v1 Announce Type: new
Abstract: Large language model agents increasingly take consequential actions in digital and physical environments, where safety risks may emerge only after multiple interaction steps. This has motivated world-model-driven predictive safety guardrails, which anticipate future consequences before execution. However, existing evaluations largely focus on end-to-end safety outcomes, leaving unclear whether safety gains arise from reliable prediction and faithful use of predicted risks. In this work, we systematically diagnose the prediction-to-action pipeline along three dimensions: how world-model predictions are integrated into decision making, whether the predictions themselves are reliable, and whether their content is faithfully used. Across seven policy models and two safety environments, we find that stronger prediction involvement does not yield monotonic safety gains and can reduce task completion while substantially increasing inference cost. We further find that world-model predictions remain insufficiently reliable, especially over longer horizons, where safety prediction degrades substantially relative to near-term forecasting. Finally, we find that safety gains can persist even under corrupted predictions, while locally verified predictions still leave subsequent safety violations, showing that predictive content is not faithfully incorporated into the decision process. Together, these findings expose a fundamental prediction-to-action gap in current predictive guardrails: producing more or seemingly accurate foresight is insufficient unless that foresight is both reliable and faithfully translated into safer decisions.
