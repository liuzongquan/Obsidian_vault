---
title: "iLens: Decoding and Editing Large Language and Vision-Language Model Representations through Isolated Computation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36483"
tags: ["iLens", "可解释性", "表征编辑"]
---

# iLens: Decoding and Editing Large Language and Vision-Language Model Representations through Isolated Computation

提出免训练可解释性工具iLens，通过注意力剔除隔离计算以读取和编辑中间层概念表示。

[阅读原文](https://arxiv.org/abs/2611.36483)

## 内容

arXiv:2611.36483v1 Announce Type: cross
Abstract: Readout tools play an important role in mechanistic interpretability by mapping intermediate transformer representations to interpretable concepts. Existing linear readouts may miss concepts recoverable through nonlinear computation, while unrestricted nonlinear decoding can retrieve additional information from other prompt positions. We introduce iLens, a training-free mechanistic interpretability tool for reading and editing concepts in intermediate transformer representations. By applying attention knockout to block access to other token representations in the remaining layers, iLens makes the readout depend only on the selected residual embedding while retaining the model's pretrained nonlinear transformations. This isolation strategy also supports targeted interventions that inject or suppress specified concepts through a regularized gradient update based on the first-order Taylor approximation of concept log-odds. Extensive experiments on five textual and five visual concept-decoding tasks across 18 LLMs, 12 LVLMs, and two unified vision models show that iLens improves Pass@10 and Confidence over baseline readouts, with target concepts often recoverable at earlier layers. Intervention experiments across LLMs, LVLMs, and unified vision models further demonstrate that iLens enables more effective concept editing than baseline methods.
