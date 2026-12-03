---
title: "JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04116"
tags: ["JudgeJEPA", "世界模型", "组相对偏好"]
---

# JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

JudgeJEPA用多模态大模型评判生成轨迹，并以组相对偏好把结果级反馈回传潜在世界模型训练。

[阅读原文](https://arxiv.org/abs/2612.04116)

## 内容

arXiv:2612.04116v1 Announce Type: new
Abstract: Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent world models to learn from semantic judgments of their own predictions. A conditional flow-matching decoder generates diverse trajectory hypotheses from JEPA-predicted representations, which are rendered into interpretable visual outcomes for a multimodal large language model to assess their physical plausibility and task relevance. To transform these evaluative, potentially miscalibrated judgments into effective supervision while exploiting the informative contrasts offered by unsuccessful hypotheses, we further propose JudgeGRFO, which integrates semantic judgments and geometric feedback into group-relative preferences. These preferences guide reward-weighted flow matching toward higher-quality trajectories, propagating outcome-level feedback back into latent predictive learning. Extensive experiments on EgoDex, Physion, Maze, and MazeR demonstrate state-of-the-art or competitive performance in egocentric trajectory forecasting, physical reasoning, and visual planning, establishing outcome-aware predictive learning as a promising paradigm for advancing latent world models beyond conventional representation matching.
