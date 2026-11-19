---
title: "From Arraignment to Resolution: Transformer Models of Court Cases"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23518"
tags: ["法庭案件", "Transformer", "事件序列"]
---

# From Arraignment to Resolution: Transformer Models of Court Cases

将法庭案件建模为事件序列的Transformer，预测下一程序结果，20类多标签任务微F1为0.57。

[阅读原文](https://arxiv.org/abs/2611.23518)

## 内容

arXiv:2611.23518v1 Announce Type: new
Abstract: The criminal legal system is composed of many complex decision points, such as which charges are pursued, how bond is determined, plea deal negotiations, and sentencing. Given the profound impact of such decisions, there is a growing need to increase the transparency within this system. While prior machine learning approaches have focused on modeling single decisions (e.g., recidivism), this paper proposes a transformer-based time series model to forecast the outcome of the next proceeding in a case (e.g., charges accepted, bond set, plea deal made, etc.). By modeling a case as an event sequence, we enable a more nuanced analysis to support better oversight and understanding of decision making. We conduct an empirical analysis of thousands of cases using a newly constructed dataset derived from publicly available court records of a mid-sized U.S. city. We fit models that combine textual data from clerk notes with structured information about the defendant, prior charges, and courtroom. Our transformer model achieves $.57$ micro-F1 on a 20-class multi-label task, a significant improvement over several baselines and comparable to a GRU trained on the same input. We demonstrate how the model can be used to provide insights into decision-making and help court observers identify emerging issues within the jurisdiction studied.
