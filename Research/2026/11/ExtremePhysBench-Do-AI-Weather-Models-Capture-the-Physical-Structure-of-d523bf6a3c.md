---
title: "ExtremePhysBench: Do AI Weather Models Capture the Physical Structure of Extreme Weather Events?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35005"
tags: ["极端天气", "物理诊断", "天气模型"]
---

# ExtremePhysBench: Do AI Weather Models Capture the Physical Structure of Extreme Weather Events?

发布ExtremePhysBench，用25项物理诊断评估AI天气模型，揭示聚合指标掩盖的结构差异。

[阅读原文](https://arxiv.org/abs/2611.35005)

## 内容

arXiv:2611.35005v1 Announce Type: cross
Abstract: Extreme weather depends on relationships among wind, temperature, and moisture across locations and heights. Conventional field errors and hazard metrics alone do not reveal which of these physical structures a forecast captures or misses. We introduce ExtremePhysBench, a benchmark for evaluating physical structure agreement during extreme weather events. Its dataset fixes 820 heat, cold, precipitation, and landfalling tropical cyclone events during 2022--2025, defining 6,317 forecast tasks independently of model outputs. The benchmark applies the same 25 physical diagnostics to forecast and ERA5 reanalysis fields under shared applicability rules. Physical diagnostic errors are normalized using fixed scales and converted to Physics Scores, with aggregation by physical family supporting both overall and process-level comparisons. Evaluating six AI weather models and the operational GFS reveals strengths that aggregate rankings conceal. FengWu leads all physical families for heat and the thermal processes for cold, while Aurora leads cold event hydrostatic structure. For precipitation, GraphCast leads water vapor content, whereas FengWu leads moisture transport and convergence. For tropical cyclones, Aurora leads inner-core circulation, while GraphCast leads warm-core structure. Case study further show that better conventional metric accuracy does not necessarily imply closer agreement in physical structure. ExtremePhysBench reveals physical structure differences beyond conventional metrics.
