---
title: "SCALE: Towards whole-slide counterfactual explanations in pathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18729"
tags: ["SCALE", "反事实解释", "病理"]
---

# SCALE: Towards whole-slide counterfactual explanations in pathology

提出SCALE生成全切片病理反事实解释，六个病理学家盲评中形态合理性胜率91.7%、目标一致性96.7%。

[阅读原文](https://arxiv.org/abs/2611.18729)

## 内容

arXiv:2611.18729v1 Announce Type: new
Abstract: Cancer diagnosis relies on histopathological evaluation, where tumor morphology guides disease classification and informs treatment decisions. Deep learning (DL) models excel at predicting diagnostic properties from histopathology images. Unlike typical medical images featuring small critical areas, histopathological images are textural, with relevant texture spanning the entire image; this makes it challenging to explain DL predictions by locating relevant image regions. Counterfactual explanations offer a promising alternative by asking "what changes in the image could have altered the model prediction." To achieve this, we propose SCALE, a framework for generating such counterfactual explanations for histopathological DL models. Across nine counterfactual directions spanning multiple cancer types, SCALE generates whole-slide counterfactual explanations that consistently shift predictions toward the intended target while maintaining biological feasibility. Blinded assessment by six board-certified pathologists showed higher morphological plausibility for SCALE (with a win rate of 91.7% over baselines) and promising counterfactual effectiveness (with a target consistency of 96.7%).
