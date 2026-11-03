---
title: "Robot-Factored World Models via Robot Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.22535"
tags: ["RoFacto", "机器人渲染", "世界模型"]
---

# Robot-Factored World Models via Robot Rendering

提出RoFacto机器人因子化世界模型，通过机器人渲染分离动作实现与场景响应预测。

[阅读原文](https://arxiv.org/abs/2607.22535)

## 内容

arXiv:2607.22535v2 Announce Type: replace-cross
Abstract: Action-conditioned video world models predict future observations from an initial observation and an action signal. We propose robot-factored world models (RoFacto), which move two robot-specific factors outside the world model to separate action realization from scene-response prediction. First, action realization: each command sequence is rolled through the robot's own controller and kinematics without scene contact into a deployment-available nominal trajectory that does not require future realized states. Second, robot rendering: this nominal trajectory is rendered through the robot URDF, factoring the robot's geometry, kinematics, and appearance out of the model and into explicit rendered robot geometry. Paired end-effector and scene depth provide geometric cues for contact and occlusion, while camera-aware static RGB context and rendered robot geometry form a shared visual interface across viewpoints and embodiments through which the model learns scene responses. Our experiments show that the rendered interface outperforms vector-conditioned baselines, supports transfer to unseen robot embodiments, and generates robot manipulation videos from retargeted human demonstrations.
