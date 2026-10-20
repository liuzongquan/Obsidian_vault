---
title: "MotionShift: Environment-Compatible Motion Transfer via Planner-Evaluator Synergistic Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25290"
tags: ["MotionShift", "运动迁移", "LLM规划VLM评估"]
---

# MotionShift: Environment-Compatible Motion Transfer via Planner-Evaluator Synergistic Adaptation

提出MotionShift，用LLM作规划器、VLM作评估器迭代适配参考运动，使迁移动作与目标场景物理兼容。

[阅读原文](https://arxiv.org/abs/2610.25290)

## 内容

arXiv:2610.25290v1 Announce Type: new
Abstract: Existing motion transfer methods excel at exact, rigid motion replication from reference videos to target scenes, whereas they often fail to account for the compatibility between the transferred motion and the target scene environment in accordance with physical laws. In this work, we propose MotionShift, a novel motion transfer framework that achieves high-fidelity motion transfer while ensuring physical compatibility with the target scene. In particular, we design a planner--evaluator iterative motion adaptation mechanism, in which a Large Language Model (LLM) acts as the planner to generate motion trajectories by leveraging its strong semantic reasoning capabilities, while a Vision-Language Model (VLM) serves as the evaluator to rectify the motion based on its superior visual perception and scene understanding. Through this planner--evaluator synergistic reasoning process, the motion is adapted to the target scene in a training-free manner. The adapted motion is then used as a generative condition for an image-to-video (I2V) model to render videos in the target scene. Extensive experiments demonstrate that MotionShift achieves high-fidelity and physically compatible motion transfer across diverse and complex scenes. Moreover, we show that MotionShift can be readily integrated into existing trajectory-conditioned I2V models, endowing them with realistic motion transfer capabilities.
