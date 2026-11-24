---
title: "CoRE: Weakly Supervised Coarse-to-Fine Risk Evidence Learning in Driving Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25344"
tags: ["CoRE", "驾驶风险预测", "弱监督"]
---

# CoRE: Weakly Supervised Coarse-to-Fine Risk Evidence Learning in Driving Videos

提出弱监督由粗到细框架，用视频级标签经干预蒸馏出时间与实体级风险证据。

[阅读原文](https://arxiv.org/abs/2608.25344)

## 内容

arXiv:2608.25344v2 Announce Type: replace-cross
Abstract: Driver perceived risk evolves in dynamic environments and is supported by specific scene entities, yet supervision is typically limited to coarse video-level judgments. Learning when supporting evidence emerges and which entities support a risk predictor would require costly temporal- and entity-level annotations. We introduce CoRE, a weakly supervised coarse-to-fine framework that learns fine-grained prediction support from coarse video supervision. CoRE trains and freezes a video-level predictor. Structured interventions over candidate temporal regions or entity tracks measure how each candidate changes the coarse prediction, producing graded prediction-effect targets. These targets are distilled into a student that directly predicts temporal and entity support from the original video, without interventions at inference. We evaluate this learning principle across three complementary settings. RISEE tests perceived-risk support from subjective clip-level judgments without temporal or entity-level risk annotations. DoTA provides independent temporal event annotations for evaluating weakly supervised traffic-anomaly localization. UCF-Crime tests whether the same coarse-to-fine mechanism extends to a standard non-driving anomaly-detection benchmark. Across these settings, CoRE learns informative fine-grained support from coarse supervision, with strong temporal localization on DoTA and competitive performance on UCF-Crime. These results establish coarse video predictions as supervision for recovering the fine-grained evidence supporting them, without corresponding fine-grained labels.
