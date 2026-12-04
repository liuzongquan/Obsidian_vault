---
title: "CADENCE:Temporally Coherent Whole-Body Human Mesh Recovery that Preserves Expressive Hand Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26783"
tags: ["CADENCE", "SMPL-X", "手部动作"]
---

# CADENCE:Temporally Coherent Whole-Body Human Mesh Recovery that Preserves Expressive Hand Motion

CADENCE用离线时序精修器实现全身网格恢复，在保持手部快速动作幅度同时显著降低抖动。

[阅读原文](https://arxiv.org/abs/2611.26783)

## 内容

arXiv:2611.26783v2 Announce Type: replace
Abstract: Whole-body human mesh recovery from monocular video requires accurate spatial reconstruction and temporal consistency across the body, hands, and face. Independent frame-wise estimation often introduces temporal jitter, while smoothing can attenuate rapid expressive articulations. We present CADENCE, a framework for temporally coherent whole-body SMPL-X recovery with fine-grained hand reconstruction. A structured per-frame estimator and a keypoint-guided hand pathway share a visual encoder. An offline temporal refiner combines temporal and kinematic-tree attention to predict adaptive mixtures of symmetric temporal filters for each joint and frame. On 3DPW, refinement reduces acceleration error from 17.4 to 5.4 mm/frame while improving PA-MPJPE from 41.9 to 40.2 mm. On SignAvatars/How2Sign sequences, CADENCE achieves the lowest hand jitter among the evaluated configurations, with a hand-speed peak amplitude ratio of 0.98 relative to pseudo-ground-truth motion, compared with 0.35 for a whole-body adaptation of SmoothNet. On EHF, the whole-body estimator achieves a full-body mesh error of 25.7 mm, and hand refinement achieves a hand joint error of 8.3 mm. These results support evaluating expressive recovery through spatial accuracy, temporal stability, and preservation of rapid local articulation.
