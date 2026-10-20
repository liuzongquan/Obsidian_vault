---
title: "EVA: Aligning Video World Models with Executable Robot Actions via Inverse Dynamics Rewards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.17808"
tags: ["EVA", "视频世界模型", "逆动力学奖励"]
---

# EVA: Aligning Video World Models with Executable Robot Actions via Inverse Dynamics Rewards

提出EVA后训练框架，用逆动力学奖励对齐视频世界模型与可执行机器人动作，减少伪影并提升成功率。

[阅读原文](https://arxiv.org/abs/2603.17808)

## 内容

arXiv:2603.17808v3 Announce Type: replace-cross
Abstract: Video generative models offer a promising basis for robotic planning by predicting future visual rollouts from observations and task instructions. However, their training objectives typically lack explicit constraints on robot executability. Generated rollouts can exhibit embodiment-related artifacts, including arm deformation and temporal discontinuities, while the actions decoded from these rollouts may be unstable or violate robot motion limits. We term this mismatch between generated robot behavior and embodiment-specific execution requirements the executability gap. We introduce Executable Video Alignment (EVA), a post-training framework that uses action-space feedback to improve both the visual integrity of generated robot motion and the feasibility of decoded actions. EVA trains an inverse dynamics model (IDM) on robot demonstrations and freezes it to decode actions from generated videos. We compute a reward from these actions that penalizes non-smooth motion and violations of velocity and acceleration limits, and use it to guide reinforcement-learning updates to the video generator. By feeding decoded-action constraints back into video generation, EVA links visual and action-level improvements through a shared alignment signal. Experiments on RoboTwin, LIBERO, and a real bimanual robot show that EVA reduces embodiment-related visual artifacts and improves task success when executing IDM-decoded actions. Further experiments show that video models fine-tuned with EVA generate more effective video--action pairs for training downstream VLAs.
