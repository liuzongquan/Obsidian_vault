---
title: "Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37825"
tags: ["SimShoot", "人像重构", "视频动作模拟"]
---

# Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators

提出SimShoot，将人像美化重构为摄影动作模拟，用视频扩散和视觉语言规划闭环调整。

[阅读原文](https://arxiv.org/abs/2611.37825)

## 内容

arXiv:2611.37825v1 Announce Type: new
Abstract: Aesthetic portrait reshooting aims to improve portrait aesthetics through adjustments available during a photoshoot, including camera control, pose, expression, and lighting. Existing image editors can produce appealing outputs without realizing the requested photographic changes, and their single-image outputs make the extent of each adjustment hard to control. We propose SimShoot, a framework that edits the shoot rather than the shot by decoupling which adjustment to make from how far to execute it. A vision-language planner proposes one photographic action at a time; a video diffusion model, adapted as an action simulator, generates it as a gradual transition whose frames expose increasing extents; and a vision-language selector keeps the most suitable frame or rejects the action, informing the next round of planning in a closed loop. To ensure faithful and isolated action execution, we train the simulator on single-action videos built from rendered 3D camera trajectories, endpoint-conditioned portrait transitions, and linear-light relighting. On our 240-portrait AesReShot-Eval benchmark with open-ended and targeted tracks, crowd raters prefer SimShoot over all four open-weight and reshooting baselines (54.9-60.8% overall pairwise win rates) and rate it comparable to the proprietary Nano Banana 2.1 (49.7%), yet SimShoot outperforms it on all six automatic aesthetic metrics in targeted reshooting. SimShoot achieves the highest instruction completion under multi-VLM judges, while human raters judge its completion comparable to the strongest editors. The code will be released.
