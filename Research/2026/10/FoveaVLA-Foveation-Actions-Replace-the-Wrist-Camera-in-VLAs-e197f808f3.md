---
title: "FoveaVLA: Foveation Actions Replace the Wrist Camera in VLAs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20064"
tags: ["FoveaVLA", "VLA模型", "中央凹采样"]
---

# FoveaVLA: Foveation Actions Replace the Wrist Camera in VLAs

提出FoveaVLA用学习的中央凹动作替代腕部相机，在真实任务套件中成功率高于π0.5基线。

[阅读原文](https://arxiv.org/abs/2610.20064)

## 内容

arXiv:2610.20064v2 Announce Type: replace-cross
Abstract: We present FoveaVLA, a Vision-Language-Action (VLA) model that replaces the wrist camera with learned foveation actions. Wrist cameras provide close-up detail but restrict the view to the end-effector's surroundings. External cameras see the whole scene, but the policy receives them at low resolution, so the fine detail needed for manipulation is lost. FoveaVLA recovers this detail by predicting, alongside each action chunk, the interaction region to observe at the next policy query. The policy then receives crops of these regions, taken from the original-resolution images, together with the full views. We build FoveaVLA on $\pi\_{0.5}$ in two configurations, Single and Dual, using one or two external stereo cameras with full and foveal RGB and depth inputs, and post-train both on DROID with RoboInter interaction annotations. Across four real-world task suites, FoveaVLA-Single achieves 70.8% success with one external RGB-D view, and FoveaVLA-Dual achieves 77.1%, versus 52.1% for the wrist-equipped $\pi\_{0.5}$. Both match the baseline on plain pick-and-place and improve success with distractors, cloth manipulation, and far-away objects.
