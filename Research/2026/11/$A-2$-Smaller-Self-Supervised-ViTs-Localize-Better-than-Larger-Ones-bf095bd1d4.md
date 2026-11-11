---
title: "$A^2$: Smaller Self-Supervised ViTs Localize Better than Larger Ones"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03148"
tags: ["A^2", "ViT", "逆缩放"]
---

# $A^2$: Smaller Self-Supervised ViTs Localize Better than Larger Ones

发现小尺寸自监督ViT的注意力定位优于大模型，提出A^2解耦定位与特征提取，5个基准上具竞争力。

[阅读原文](https://arxiv.org/abs/2606.03148)

## 内容

arXiv:2606.03148v2 Announce Type: replace
Abstract: Robust visual classification often depends on localizing the main foreground objects in an image while ignoring contextual distractors. Surprisingly, we find that the last layer attention maps of smaller self-supervised ViTs localize foreground objects better than those of larger ViTs. However, we still need large ViTs, because they extract richer representations from each patch. To get the best of both worlds, good localization and rich representations, we propose $A^2$, a simple method that leverages this inverse scaling finding by decoupling where to look (a small attention model) from what to extract (a large embedding model): we crop around the attention peaks of a small model and embed the crops with a larger model. $A^2$ uses entirely pretrained features, requires no group labels, and does not require per-dataset attention or backbone training. Across 5 benchmarks, $A^2$ is competitive with backbone-matched loss-level methods like DFR, and outperforms end-to-end attention training under stronger distribution shifts.
