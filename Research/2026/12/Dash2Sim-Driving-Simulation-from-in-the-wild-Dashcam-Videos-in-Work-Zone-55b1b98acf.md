---
title: "Dash2Sim: Driving Simulation from in-the-wild Dashcam Videos in Work Zones"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.07366"
tags: ["Dash2Sim", "作业区", "驾驶仿真"]
---

# Dash2Sim: Driving Simulation from in-the-wild Dashcam Videos in Work Zones

从单目行车记录仪视频构建度量4D日志与仿真，发布覆盖17城市的作业区基准ROADWork4D，微调后横向误差降65%。

[阅读原文](https://arxiv.org/abs/2606.07366)

## 内容

arXiv:2606.07366v2 Announce Type: replace
Abstract: Self-driving simulations rely on fleet data collected in a few cities or on hand-crafted synthetic scenes. Dashcam videos cover a far broader range of locations and situations, including long-tailed scenarios such as work zones. Dash2Sim constructs metric, geo-referenced 4D logs from monocular dashcam videos, pairing observations with trajectories, depth, and tracked objects. We introduce ROADWork4D, a benchmark for autonomous driving in work zones across 17 US cities, built by augmenting ROADWork dashcam videos with recovered 4D logs. ROADWork4D provides 4,244 scenes for end-to-end planning and 2,201 scenes for privileged closed-loop planning, supporting both training and evaluation. On closed-loop planning, rule-based and hybrid planners outperform learned planners, while temporary work-zone channels remain challenging across planner families. For end-to-end planning, fine-tuning addresses the primary work-zone challenge of lateral placement, reducing lateral trajectory error by 65%. Recovered depth improves novel-view synthesis, including a 19% reduction in CLIP-FID, providing supervision for sensor simulation.
