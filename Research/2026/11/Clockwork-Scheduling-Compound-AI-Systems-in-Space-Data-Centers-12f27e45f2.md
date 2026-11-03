---
title: "Clockwork: Scheduling Compound AI Systems in Space Data Centers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00909"
tags: ["Clockwork", "空间数据中心", "AI调度"]
---

# Clockwork: Scheduling Compound AI Systems in Space Data Centers

提出Clockwork调度LEO卫星星座上的复合AI工作流，Castor服务81%实例，Pollux降低调度成本56%。

[阅读原文](https://arxiv.org/abs/2611.00909)

## 内容

arXiv:2611.00909v1 Announce Type: cross
Abstract: Space data centers built on LEO constellations create an opportunity to serve Compound AI workflows close to where observations are captured. Serving such a workflow for an area of interest (AoI) requires deciding which orbital planes to provision and where to place each workflow component, while orbital motion continuously changes which satellites can serve the AoI. Provisioning must therefore be planned as a sequence of decisions over time, and these decisions are coupled because changing component placements or activating new planes incurs costs. To address this, we present Clockwork, a framework for scheduling Compound AI workflows on space data centers under end-to-end latency SLOs. Clockwork has two components: i) Castor jointly selects active planes and component placements for each constellation snapshot, while ii) Pollux connects Castor's candidate provisioning states across predicted orbital evolution to construct a low-cost schedule over time. On our experimental two-shell constellation, Castor serves 81% of instances at a 300 ms SLO, while Pollux reduces mean total scheduling cost by 56% on average and by up to 63% compared to heuristic baselines.
