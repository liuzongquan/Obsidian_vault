---
title: "RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36418"
tags: ["RoboExpand", "Real2Sim2Real", "数据引擎"]
---

# RoboExpand: A Real2Sim2Real Data Engine with Agentic Reconstruction and Multi-View Video Generation

提出智能体式Real2Sim2Real数据引擎，经重建、轨迹泛化与多视角视频生成，合成数据策略成功率72.5%接近真机75%。

[阅读原文](https://arxiv.org/abs/2611.36418)

## 内容

arXiv:2611.36418v1 Announce Type: cross
Abstract: Collecting real-robot demonstrations across varied layouts and visual conditions is costly. Simulation can broaden this coverage, but discrepancies in geometry, contact dynamics, and appearance often hinder sim-to-real policy transfer.We introduce RoboExpand, an agentic Real2Sim2Real data engine that expands a single real-robot demonstration into diverse action trajectories and visual observations for policy learning. A reconstruction agent first replays the recorded actions and uses discrepancies in contact and object motion to refine the scene's geometry and physics. A trajectory generalization agent then adapts the demonstrated motion to new object layouts by planning paths that account for the new object positions. For each successful trajectory, the engine's learned multi-view transfer model finally generates synchronized videos under different visual conditions, preserving alignment with the trajectory's actions and states. Across four tasks on three real robot platforms, with 80 demonstrations per task, policies trained on RoboExpand-generated data achieved an average success rate of 72.5%, up from 40.0% with raw simulator renderings and close to the 75.0% achieved with real demonstrations.In additional generalization experiments on two Astribot tasks, policies trained on synthetic data covering the five tested visual conditions achieved an average success rate of 68.0%, compared with 39.0% for policies trained on real demonstrations from the default scene.
