---
title: "Looking Is Not Grounding: Better-Localized Attention Does Not Ensure Grounded VLM Behavior"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03353"
tags: ["视觉定位", "注意力对齐", "LLaVA-1.5-7B"]
---

# Looking Is Not Grounding: Better-Localized Attention Does Not Ensure Grounded VLM Behavior

论文在LLaVA-1.5-7B上做注意力监督干预，发现定位指标可提升12倍但视觉grounding基准表现并无一致改善。

[阅读原文](https://arxiv.org/abs/2612.03353)

## 内容

arXiv:2612.03353v1 Announce Type: cross
Abstract: Attention maps are widely used as indicators of visual grounding in vision-language models (VLMs), but it remains unclear whether better-localized attention corresponds to better use of visual evidence. We ask whether improving attention localization itself improves visual grounding, using a controlled post-training intervention on LLaVA-1.5-7B: an auxiliary objective that supervises text-to-image attention with dense grounding annotations, while the rest of training is held fixed. The objective increases chance-normalized attention mass on referenced objects by up to $12\times$ over the base model, with similarly large gains in complementary localization metrics, whereas a matched fine-tuning-only control remains near the base model. However, across a wide set of grounding-sensitive benchmarks, the aligned models show no consistent performance improvement over this control. Similarly, steering attention toward wrong regions moves it off the referenced objects but leaves performance unchanged. Together with mechanistic analyses of where the supervision is absorbed, our results show that attention localization can be substantially improved without any gain in grounded behavior. Thus, better-localized attention maps are not sufficient evidence of greater grounding competence.
