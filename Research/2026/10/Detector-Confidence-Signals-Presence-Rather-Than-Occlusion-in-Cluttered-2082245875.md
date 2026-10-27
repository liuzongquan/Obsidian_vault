---
title: "Detector Confidence Signals Presence Rather Than Occlusion in Cluttered Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.13361"
tags: ["检测器置信度", "遮挡感知", "开放词汇检测"]
---

# Detector Confidence Signals Presence Rather Than Occlusion in Cluttered Manipulation

实验表明开放词汇检测器置信度反映类别存在而非目标可见性，遮挡下仍可能高置信。

[阅读原文](https://arxiv.org/abs/2607.13361)

## 内容

arXiv:2607.13361v2 Announce Type: replace
Abstract: An open-vocabulary detector's confidence that a named object is present barely changes when clutter hides all but an eighth of it, and can even rise as clutter grows. That score is read as a visibility signal: it thresholds detections, grounds language, and gates when an agent acquires another view. We measure it against a geometry oracle that supplies detector-free ground-truth visibility. As true visibility falls from every scene to one in eight, the confidence stays flat and uncorrelated, while the detector reports the target present in nine of ten scenes by firing on same-category distractors: the score says the category is present somewhere, not that the target is visible. A confidence metric understates the benefit of resolving occlusion tenfold ($8$ against $88$ points), and a confidence gate stays put exactly when the object is hidden. A single camera motion makes the target localizable in every occluded scene, against $5\%$ from the fixed view. The same identity failure holds across three detectors, nine object categories, two simulators, and real video, where it calls the object present in $99\%$ of occluded frames, with its box off the target. We release the benchmark and recommend target-grounded signals for gating and evaluation.
