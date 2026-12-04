---
title: "The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05956"
tags: ["ViCoL", "视角鲁棒", "机器人策略"]
---

# The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences

提出ViCoL，用仅见标准视图训练的视频世界模型预测动作后果作为监督，使Diffusion Policy、π0等在相机移动下更鲁棒，24项RoboCasa任务验证。

[阅读原文](https://arxiv.org/abs/2612.05956)

## 内容

arXiv:2612.05956v1 Announce Type: new
Abstract: Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view. Our key idea is to judge actions by the consequence of an action, i.e. what it does to the scene, which is the same from every view. Surprisingly, we observe that an action-conditioned video world model trained only on canonical views still predicts this consequence faithfully under novel views, so its predictions can supervise the policy under views the model has never seen. We propose ViCoL. A Consequence Teacher pools these predictions across cameras into a view-independent consequence, and a Consequence Critic learns to predict it from the state and action alone. The frozen critic judges each proposed action by its consequence, and the policy learns to produce the demonstrated consequence from two training views of the same state. Only the policy runs at test time. On 24 RoboCasa tasks, ViCoL makes Diffusion Policy, $\pi\_0$ and GR00T N1.6 more robust to novel views than imitation on the same training views, without losing canonical success. ViCoL also outperforms prior methods built for camera changes under novel views. On a real robot, it raises success several-fold on three challenging multi-step tasks, with a moved or shaking camera. Beyond camera changes, it also raises success under all seven perturbation types of LIBERO-Plus. Our analysis shows that ViCoL keeps actions consistent across views. These results suggest that policies become more robust to novel views when they learn what their actions do, not how the scene looks.
