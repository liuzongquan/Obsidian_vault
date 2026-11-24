---
title: "VICA: Video Contextual Agreement for AIGC Video Detection and Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28485"
tags: ["VICA", "AIGC视频检测", "定位"]
---

# VICA: Video Contextual Agreement for AIGC Video Detection and Localization

用V-JEPA掩码区域上下文一致性残差统一检测与定位AI生成视频，泛化到未见生成器。

[阅读原文](https://arxiv.org/abs/2611.28485)

## 内容

arXiv:2611.28485v1 Announce Type: new
Abstract: The rapid advancement of AI-generated content (AIGC) video generation and editing technologies has raised growing societal concerns about the authenticity and reliability of digital videos. Existing video detection methods primarily exploit temporal inconsistencies through holistic frame-level representations, whereas manipulation localization methods focus on artifacts within individual spatial regions. However, holistic representations may obscure localized artifacts through global feature aggregation, while region-centric approaches may overlook disagreements between individual regions and their surrounding spatiotemporal context. To address these limitations, we propose VIdeo Contextual Agreement (VICA), a unified framework that masks individual video regions and leverages a frozen V-JEPA model to predict their representations from the surrounding spatiotemporal context. Complementary masking ensures complete regional coverage, while context-conditioned predictions establish references for assessing regional agreement with the broader video context. By comparing predicted and observed representations, VICA derives spatial residuals that characterize intra-frame discrepancies and bidirectional temporal residuals that capture inconsistencies across preceding and subsequent frames. These residuals characterize contextual disagreements, providing a shared forensic representation for both tasks and shifting the focus from identifying isolated manipulation artifacts to assessing regional agreement with expectations inferred from the broader video context. Extensive experiments demonstrate that VICA achieves state-of-the-art performance on both tasks across multiple benchmarks, with strong generalization to unseen video generators and editing methods.
