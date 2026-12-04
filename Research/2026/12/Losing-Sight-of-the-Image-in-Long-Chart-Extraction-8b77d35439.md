---
title: "Losing Sight of the Image in Long Chart Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35166"
tags: ["图表数字化", "VLM精度衰减", "GPT-5.6 Luna"]
---

# Losing Sight of the Image in Long Chart Extraction

评估五个VLM的长图表提取精度，发现输出越靠后精度越低，切片可将召回从48%提至67%。

[阅读原文](https://arxiv.org/abs/2611.35166)

## 内容

arXiv:2611.35166v2 Announce Type: replace
Abstract: Vision-language models (VLMs) are increasingly used to turn scientific figures into structured data, a task that requires long outputs grounded in a single image. Chart digitization makes this grounding measurable, because every emitted coordinate has a verifiable referent in the image. We evaluate five VLMs from four model families, including a Gemma 4 31B fine-tuned on 22,285 annotated biomedical charts, on 175 real figure panels and 300 synthetic charts with exhaustive ground truth. On dense scatter plots, the share of extracted points that match a real marker is lower late in the output than early for every model, and the decline persists after controlling for incomplete annotation. Two interventions provide evidence that emission order, not only chart region, contributes to this loss. Reversing the emission order changes where precision falls in GPT-5.6 Luna, and mirroring synthetic charts, which moves the same content from the end of the output to the start, lowers the precision of content written late in all five models. Longer outputs also fail qualitatively, as models copy earlier series, invent regular grids, and emit points inside regions that are verifiably empty. Splitting charts into tiles raises recall from 48% to 67%, yet precision decays again within tiles, suggesting that accuracy depends largely on how much the model has generated rather than how much of the image it must cover. Because these errors pass schema validation, they are silent in downstream pipelines.
