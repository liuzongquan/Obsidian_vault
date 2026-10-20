---
title: "UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25784"
tags: ["UniJev", "置信度校准", "三模态"]
---

# UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models

论文提出三模态统一决策模型UniJev与Cora校准目标，在2B/9B规模降低图像视频ECE并保持准确率。

[阅读原文](https://arxiv.org/abs/2610.25784)

## 内容

arXiv:2610.25784v1 Announce Type: new
Abstract: System One models produce probabilistic judgments that software can consume directly, making reliable confidence as important as answer accuracy. Yet joint training across text, images, and video remains underexplored, and the contributions of supervised fine-tuning (SFT) and reinforcement learning for calibrated decisions (RLCD) are difficult to separate. We introduce UniJev, a trimodal framework that scores candidate answers with a shared head under joint supervised training across text, images, and video. Supervised decision models improve accuracy over their backbone readouts across all three modalities, while the existing RLCD algorithms change accuracy little and have inconsistent effects on visual calibration across recipes. These findings motivate a separate supervised objective for confidence calibration. We introduce Cora (Confidence--Outcome Reliability Alignment), which groups current predictions by confidence and optimizes each prediction's confidence toward the empirical accuracy of its bin. At both 2B and 9B, Cora lowers image and video expected calibration error (ECE) while preserving accuracy, without a reinforcement stage. We release our code at https://github.com/wjnwjnwj/UniJev.
