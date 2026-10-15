---
title: "An Initial Study of Physiological Markers for Deepfake Speech Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18934"
tags: ["深伪语音", "生理标记", "检测"]
---

# An Initial Study of Physiological Markers for Deepfake Speech Detection

探索用36个呼吸、发声与时间类生理标记检测深伪语音，最佳域内系统等错误率21.40%，并给出可解释系数方向。

[阅读原文](https://arxiv.org/abs/2610.18934)

## 内容

arXiv:2610.18934v1 Announce Type: cross
Abstract: Conventional deepfake speech detectors primarily target synthesis artifacts and often degrade under unseen attacks or recording conditions. Human speech, however, contains physiological markers associated with respiration, phonation, and temporal coordination arising from the speech-production system that synthesizers may not reproduce faithfully. This motivates the hypothesis that deepfake speech can be detected by identifying inconsistencies in these patterns, which we test using 36 handcrafted physiological markers organized into respiratory, vocal, and temporal categories. We evaluate the marker vectors with logistic regression and SVM classifiers on pooled English recordings. The best in-domain system achieves a 21.40% equal error rate (EER), while logistic regression achieves 32.77% on the out-of-domain dataset pair. Since the markers describe specific speech-production properties, the logistic-regression coefficients indicate whether higher marker values push the classifier toward bona fide or deepfake speech. These results provide initial evidence that physiological markers offer a useful, interpretable signal for deepfake speech detection.
