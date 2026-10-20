---
title: "Enhancing Gaze Reasoning in Vision Foundation Models for Gaze Following"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.22607"
tags: ["注视跟随", "LoRA", "GazeFollow"]
---

# Enhancing Gaze Reasoning in Vision Foundation Models for Gaze Following

提出头部条件局部LoRA与out-of-cone惩罚，增强视觉基础模型的注视推理能力，在GazeFollow与VAT数据集达到SOTA。

[阅读原文](https://arxiv.org/abs/2605.22607)

## 内容

arXiv:2605.22607v2 Announce Type: replace
Abstract: Gaze following requires both scene understanding and gaze reasoning to localize the gaze target of an in-scene person. Recently, vision foundation models (VFMs) have demonstrated strong performance on this task, enabling simpler architectures while outperforming prior methods. However, we observe a key limitation of VFM-based approaches: while VFMs substantially improve scene understanding, they contribute little to gaze reasoning. As a result, existing methods often rely on semantically salient objects rather than true gaze cues, leading to degraded performance when targets are not salient. To address this, we propose a novel training mechanism to enhance gaze reasoning in VFMs for gaze following. Our method includes: (1) a head-conditioned local LoRA, which enables localized adaptation to preserve scene token learning while improving head token learning for gaze reasoning; and (2) an out-of-cone penalty, which injects gaze cues into head tokens while aligning them with scene tokens. Experiments on the GazeFollow and VAT datasets demonstrate that our method achieves state-of-the-art performance, with particularly strong improvements when gaze targets are not semantically salient. Our findings offer valuable insights for advancing future gaze following research. Code will be available at https://github.com/shijing-wang/HCloRA.
