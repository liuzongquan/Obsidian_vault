---
title: "Seeing Is Not Steering: Where Verifiable Reasoning Can Enter an End-to-End Driving Planner"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27638"
tags: ["Drive-JEPA", "事实校验", "端到端规划"]
---

# Seeing Is Not Steering: Where Verifiable Reasoning Can Enter an End-to-End Driving Planner

在冻结Drive-JEPA上考察场景事实进入规划器的位置，规则化事实校验在navhard提升2.4点EPDMS，但事实价值仍不确定。

[阅读原文](https://arxiv.org/abs/2611.27638)

## 内容

arXiv:2611.27638v1 Announce Type: cross
Abstract: Driving models that reason may describe a hazard correctly while choosing their path for other reasons. We study where scene reasoning can enter an end-to-end planner so its influence can be checked. We freeze Drive-JEPA and use a fine-tuned vision-language model to state scene facts. Although fine-tuning improves fact accuracy, the two learned components we test show no detectable benefit from reading them. A rule-based fact check instead rejects or shortens paths that contradict the facts, linking each intervention to a stated fact. On the frozen planner alone, it gains 2.4 EPDMS points on navhard. Its 2.0-point margin over a control that changes the same frames without consulting facts remains statistically uncertain. A diagnostic using exact facts from maps and annotations yields a 3.6-point margin over its corresponding control, with a 95% confidence interval above zero. Separately, a path scorer and plan memory that read no stated facts raise navhard from 41.2 to 51.8. Bounding travel distance using the reasoner's facts adds 0.3 there and reduces navtest by 2.0. The fact check makes each intervention auditable, while the driving value of the reasoner's facts remains unresolved.
