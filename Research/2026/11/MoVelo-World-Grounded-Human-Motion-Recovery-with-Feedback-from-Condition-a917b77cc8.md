---
title: "MoVelo: World-Grounded Human Motion Recovery with Feedback from Conditional Velocity Field"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37331"
tags: ["MoVelo", "人体运动重建", "速度场"]
---

# MoVelo: World-Grounded Human Motion Recovery with Feedback from Conditional Velocity Field

提出MoVelo，用条件速度场反馈连接连续人体状态，提升单目视频世界坐标运动重建一致性。

[阅读原文](https://arxiv.org/abs/2611.37331)

## 内容

arXiv:2611.37331v1 Announce Type: new
Abstract: Online human motion reconstruction aims to recover 3D body motion in a common world coordinate system from amonocular video stream, using only current and past frames.Occlusions and ambiguity between body and camera motionmake temporal coherence particularly challenging, as in-consistent frame-to-frame estimates can produce jitter andunreliable global trajectories. We introduce MoVelo, whichuses explicit motion feedback to refine latent human repre-sentations for current-frame mesh prediction. To encouragetemporal consistency while allowing corrections from newobservations, MoVelo explicitly links successive body statesthrough a conditional velocity field. Conditioned on tempo-ral tokens and previously reconstructed body states, this fieldrelates joint positions, velocities, and accelerations in a fixedworld reference through integration and differentiation. In-spired by physics-informed neural networks, we jointly super-vise these quantities and feed field-derived motion featuresback into the human representations before mesh regression.Experiments on EMDB-2 and RICH demonstrate improve-ments in global motion accuracy and temporal consistency. Compared with Human3R, MoVelo reduces W-MPJPE from267.9 to 257.9 mm on EMDB-2 and from 184.9 to 170.7 mmon RICH. It also reduces world-coordinate jitter by 9.9% and14.5%, respectively, with lower foot sliding on both datasets.These results highlight the value of explicit motion feedbackfor temporally coherent online human motion reconstructionin world coordinates. Our implementation is available onthe project page: https:// dali936.github.io/ Movelo-page/.
