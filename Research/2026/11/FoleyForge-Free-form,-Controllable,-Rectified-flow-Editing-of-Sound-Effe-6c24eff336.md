---
title: "FoleyForge: Free-form, Controllable, Rectified-flow Editing of Sound Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08695"
tags: ["FoleyForge", "音效编辑", "整流流"]
---

# FoleyForge: Free-form, Controllable, Rectified-flow Editing of Sound Effects

提出FoleyForge基于自由指令编辑音效的整流流生成模型，统一处理语义、风格与DSP类编辑并支持属性控制。

[阅读原文](https://arxiv.org/abs/2611.08695)

## 内容

arXiv:2611.08695v1 Announce Type: cross
Abstract: We present FoleyForge, a generative model for instruction-based editing of sound effects. Given an input clip and a free-form instruction describing the desired change, it applies the edit while preserving the input's identity. A single model handles semantic, stylistic, and DSP-like changes. We introduce a data pipeline that guides an audio language model to author both DSP-based acoustic edits and similarity-preserving semantic edits, thus addressing the lack of publicly available audio editing data. Such data is then used to fine-tune a rectified-flow audio generation model, which we extend to expose attribute controls for loudness change, edit strength, and an input-derived contour envelope, each tunable via classifier-free guidance, yielding a more expressive editing model. FoleyForge achieves state-of-the-art instruction adherence at competitive audio quality and source faithfulness.
