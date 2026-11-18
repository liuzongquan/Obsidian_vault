---
title: "EgoHandWAM: Probing the Role of Hand Motion in Egocentric World Action Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22151"
tags: ["EgoHandWAM", "手部运动", "自我中心视频"]
---

# EgoHandWAM: Probing the Role of Hand Motion in Egocentric World Action Modeling

构建EgoHandWAM预测三维手腕与指尖轨迹及未来视觉特征，基于75万EgoDex窗口训练，报告两秒手腕误差从60.26mm降至56.48mm。

[阅读原文](https://arxiv.org/abs/2611.22151)

## 内容

arXiv:2611.22151v1 Announce Type: cross
Abstract: How much does hand motion tell us about what a first-person camera will see next? EgoHandWAM forecasts three-dimensional wrist and fingertip trajectories and a future visual feature from the current image and recent hand states. We train on 751,065 EgoDex windows using a frozen DINOv2 encoder. On held-out development sessions, the action-only model reduces two-second wrist endpoint error from 60.26 to 56.48~mm relative to a stationary forecast. It still underestimates long reaches. Adding future-feature supervision gives nearly identical trajectory accuracy. With the recorded hand history, the visual head reduces smooth L1 error by 1.32\% relative to copying the current feature. Shuffling histories across sessions erases this gain. In a separate four-task probe, adding recorded future displacements to observed context and future tracking-validity masks reduces visual-feature error by 3.93\%. Masks alone give little improvement. A trajectory predicted from the same observations adds little. On two simulated RoboTwin tasks, substituting aligned human examples for an auxiliary batch of robot examples gives no consistent increase in task success across three training seeds.
