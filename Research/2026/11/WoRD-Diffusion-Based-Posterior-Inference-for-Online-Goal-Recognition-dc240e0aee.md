---
title: "WoRD: Diffusion-Based Posterior Inference for Online Goal Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23192"
tags: ["WoRD", "目标识别", "扩散推断"]
---

# WoRD: Diffusion-Based Posterior Inference for Online Goal Recognition

用扩散轨迹先验做在线目标识别，在机器人、行人和车辆轨迹上保持校准的多峰后验。

[阅读原文](https://arxiv.org/abs/2611.23192)

## 内容

arXiv:2611.23192v1 Announce Type: new
Abstract: Goal recognition is the task of inferring an agent's intended goal from its observed behavior. Most existing work focuses on high-level symbolic recognition, abstracting away the continuous motion through which agents reach their goal. Methods that do reason over continuous trajectories rely on an explicit dynamics model that is hard to acquire and rarely transfers across settings. Neither approach explicitly learns how agents move toward each candidate goal, limiting accuracy on ambiguous trajectory prefixes where such knowledge is most needed.
We present WoRD (Waypoint Recognition with Diffusion), which uses a learned trajectory prior to infer the agent's goal from partial observations. At each step, WoRD runs one warm-started denoising chain per candidate goal, steers each chain toward the observed trajectory through a closed-form log-likelihood gradient, and reweights the resulting samples by Bayes' rule into a calibrated posterior over goals. We evaluate WoRD on simulated robot settings, pedestrian trajectories, and vehicle trajectories using four metrics targeting distinct failure modes. Across all three settings, the same inference procedure preserves calibrated multimodal beliefs through ambiguous prefixes where filter- and classifier-based observers collapse to a single mode or grow overconfident.
