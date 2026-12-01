---
title: "WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40282"
tags: ["WorldAug", "数据增广", "VLA"]
---

# WorldAug: Augmenting Robot Demonstrations through Physical-World Randomization and Controlled Perturbations

用双机器人做物理世界随机化与受控扰动生成示教，π0.5成功率从8.33%升至95.83%。

[阅读原文](https://arxiv.org/abs/2611.40282)

## 内容

arXiv:2611.40282v1 Announce Type: cross
Abstract: Learning from demonstration requires data that cover the visual and physical conditions a robot will encounter. Collecting this variation manually is labor-intensive, while augmentation must preserve consistency between observations and executable actions. We present WorldAug, a system that turns a verified seed demonstration into a repeatable physical data-generation process. For each task variant, the system reuses the authored task structure: a Doer robot executes the task with controlled perturbations and resets the target, while a Randomizer robot adds and relocates physical objects between episodes. Each additional episode records observations and actions from the same physical interaction. Our prototype pairs a fixed-base Trossen WidowX arm with a Stretch 3 mobile manipulator and supports variation in target placement, distractors, illumination, and pre-grasp approaches. In a pick-and-place study with eight target objects, eight seed demonstrations produce 480 additional physical episodes. Fine-tuning $\pi\_{0.5}$, a vision-language-action (VLA) model, on the generated dataset increases success from 8.33% to 95.83% under target-position variation and from 4.17% to 66.67% with 11 distractors, compared with a 16-demonstration manual baseline. MT-ACT, a policy trained from scratch, also benefits from the generated data. With varied target positions, its success rate increases from 0.00% to 45.83% without distractors and from 0.00% to 29.17% with 11 distractors.
