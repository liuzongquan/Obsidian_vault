---
title: "Variable-Granularity Tokenization for High-Resolution Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28706"
tags: ["VGTok", "可变粒度分词", "航拍检测"]
---

# Variable-Granularity Tokenization for High-Resolution Object Detection

提出按区域形态可分性分配patch粒度的免训练分词器VGTok，降低编码算力3.1倍并刷新航拍检测AP。

[阅读原文](https://arxiv.org/abs/2608.28706)

## 内容

arXiv:2608.28706v2 Announce Type: replace
Abstract: ViT detectors fix a uniform token grid before any learned stage. A native-resolution aerial detector must then choose between resolving few-pixel objects and staying inside compute and memory limits. We introduce VGTok, a training-free tokenizer that sets patch granularity per region from pixels, ahead of the encoder. VGTok scores each region by morphological top-hat separability from its surround, then thresholds those scores at a per-image percentile, which fixes the token budget. A structure-tensor gate (lambda\_min) refines only where two-dimensional object structure supports it, leaving one-dimensional clutter coarse. In a Co-DETR detector with an EVA-02 ViT-L encoder, VGTok exceeds every published VisDrone-val AP and AP\_S at every budget from 40% to 100% of tokens. At 40% it records 44.64 AP; the dense detector reaches 48.38 AP, 6.08 above the strongest published entry. In the same detector with no retraining, VGTok at 70% of tokens scores 5.7 AP and 8.0 AP\_S above token merging, and 1.1 AP\_S above a lower input resolution at equal end-to-end GFLOPs. VGTok transfers to AI-TOD-v2 untouched, where the dense detector sets a new state of the art at 37.27 AP and 19.51 AP\_vt. Inserted into a frozen checkpoint, it reaches 36.55 AP at 78.5% of tokens, above every published entry, where our 376.3M-parameter detector outperforms a 3.0B multi-expert model. We show that a token budget fixed before the backbone, from local separability and structure geometry alone, maintains accuracy on the tiny-object regimes that dominate aerial detection, at 3.1x less encoder compute and 1.9x less encoder memory.
