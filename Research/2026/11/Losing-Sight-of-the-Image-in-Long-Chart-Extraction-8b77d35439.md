---
title: "Losing Sight of the Image in Long Chart Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35166"
tags: ["图表抽取", "VLM精度衰减", "长输出"]
---

# Losing Sight of the Image in Long Chart Extraction

在175个真实图表面板与300张合成图上评测5个VLM的图表数字化，发现输出越靠后提取精度越低，且错误能通过格式校验而在下游静默传播。

[阅读原文](https://arxiv.org/abs/2611.35166)

## 内容

arXiv:2611.35166v1 Announce Type: new
Abstract: Vision-language models (VLMs) are increasingly used to turn scientific figures into structured data, a task that requires long outputs grounded in a single image. Chart digitization makes this grounding measurable, because every emitted coordinate has a verifiable referent in the image. We evaluate five VLMs from four model families, including a Gemma 4 31B fine-tuned on 22,285 annotated biomedical charts, on 175 real figure panels and 300 synthetic charts with exhaustive ground truth. On dense scatter plots, the share of extracted points that match a real marker is lower late in the output than early for every model, and the decline persists after controlling for incomplete annotation. Reversing the emission order in GPT-5.6 Luna changes where precision falls, providing evidence that emission order, not only chart region, contributes to this loss. Longer outputs also fail qualitatively, as models copy earlier series, invent regular grids, and emit points inside regions that are verifiably empty. Splitting charts into tiles raises recall from 48% to 67%, yet precision decays again within tiles, indicating that accuracy depends largely on how much the model has generated rather than how much of the image it must cover. Because these errors pass schema validation, they are silent in downstream pipelines.
