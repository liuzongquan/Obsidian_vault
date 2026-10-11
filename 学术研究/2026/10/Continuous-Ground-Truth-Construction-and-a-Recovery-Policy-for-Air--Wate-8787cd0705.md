---
title: "Continuous Ground-Truth Construction and a Recovery Policy for Air--Water Robotic Tracking"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 72
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11096"
tags: ["跨介质跟踪", "CMRP", "水空界面"]
---

# Continuous Ground-Truth Construction and a Recovery Policy for Air--Water Robotic Tracking

构建水空界面跨介质跟踪评测集与CMRP恢复策略，Macro Success AUC提升2.95点。

[阅读原文](https://arxiv.org/abs/2610.11096)

## 内容

arXiv:2610.11096v1 Announce Type: cross
Abstract: Visual tracking across the air-water interface is challenged by splashes, bubbles, refraction, reflections, and abrupt appearance changes that can temporarily invalidate observations. This setting poses two coupled difficulties: first, for evaluation, image-only annotation cannot reliably describe the target's physical location during visual blindness; second, for online tracking, corrupted observations can contaminate motion estimates and appearance templates. We address the first difficulty with a construction pipeline that synchronizes camera frames with motion-capture poses, projects known target geometry, corrects underwater projection with a medium-gated residual, and subjects the annotations to manual review. This yields an evaluation-only cross-medium test set of 22,346 frames. We further introduce a Cross-Medium Recovery Policy (CMRP) centered on confidence-triggered template selection. It supplies MixFormerV2 with the fixed initial template, a window-best pre-trigger template, and a trigger-frame Kalman-guided image crop, together with their associated weights, without retraining the visual backbone. In the accuracy evaluation, CMRP achieves 49.90 Macro Success AUC, 2.95 points above MixFormerV2 Official. On selected cross-medium transition and occlusion-recovery intervals, CMRP increases MixFormerV2 tracking coverage from 47.91\% to 50.43\% relative to Official updating, while mean loss-to-recovery latency over successfully recovered videos decreases from 55.3 to 49.3 frames.
