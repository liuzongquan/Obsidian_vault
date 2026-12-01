---
title: "Bench2Drive-Plan: Bridging Privileged Planner and End-to-End Autonomous Driving under Shared Protocols"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38920"
tags: ["Bench2Drive-Plan", "端到端驾驶", "规划基准"]
---

# Bench2Drive-Plan: Bridging Privileged Planner and End-to-End Autonomous Driving under Shared Protocols

在统一端到端协议下评测特权规划器，交换输入模块发现真值场景输入并无大幅固有优势。

[阅读原文](https://arxiv.org/abs/2611.38920)

## 内容

arXiv:2611.38920v1 Announce Type: new
Abstract: Learning-based autonomous driving has developed in two separate communities based on the input information. Privileged planners receive ground-truth object states and HD maps while end-to-end models use raw sensor inputs. Despite sharing many similar modeling ideas, differences in scene inputs, simulation, and metrics make it difficult to compare results and transfer insights across them. In this work, we introduce Bench2Drive-Plan to bridge this gap by evaluating privileged planners under current end-to-end protocols. On Bench2Drive, we implement vectorized, diffusion-based, and language-based planning baselines. We also implement two raster-based CNN baselines using RGB semantic BEV images and multi-channel semantic masks, respectively.
Building on this benchmark, we conduct a cross-paradigm study of PLUTO and VAD. By exchanging their input modules, we find that ground-truth scene inputs do not confer a large inherent performance advantage over learned perception. Further experiments examine the role of internal designs in the performance gap and provide additional support for this finding. Besides, We also test whether camera images provide useful information beyond structured scene states. Additional images bring no consistent gains on Bench2Drive-Plan but improve some planners on NAVSIM, suggesting that visual cues may benefit planning in real-world scenes. Together, these studies show how a shared benchmark can benefit the studies of the two communities and we hope Bench2Drive-Plan could pave the way for future studies about synergistically training planner and end-to-end models.Project repository: https://github.com/chtholly3/Bench2Drive-Plan.
