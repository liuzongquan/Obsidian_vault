---
title: "Text-Infused Attention and Foreground-Aware Modeling for Zero-Shot Temporal Action Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05297"
tags: ["Ti-FAD", "零样本动作检测", "跨模态注意力"]
---

# Text-Infused Attention and Foreground-Aware Modeling for Zero-Shot Temporal Action Detection

提出Ti-FAD文本注入注意力与前景感知建模，THUMOS14和ActivityNet零样本时序动作检测显著提升。

[阅读原文](https://arxiv.org/abs/2612.05297)

## 内容

arXiv:2612.05297v1 Announce Type: new
Abstract: Zero-Shot Temporal Action Detection (ZSTAD) aims to classify and localize action segments in untrimmed videos for unseen action categories. Most existing ZSTAD methods utilize a foreground-based approach, limiting the integration of text and visual features due to their reliance on pre-extracted proposals. In this paper, we introduce a cross-modal ZSTAD baseline with mutual cross-attention, integrating both text and visual information throughout the detection process. Our simple approach results in superior performance compared to previous methods. Despite this improvement, we further identify a common-action bias issue that the cross-modal baseline over-focus on common sub-actions due to a lack of ability to discriminate text-related visual parts. To address this issue, we propose Text-infused attention and Foreground-aware Action Detection (Ti-FAD), which enhances the ability to focus on text-related sub-actions and distinguish relevant action segments from the background. Our extensive experiments demonstrate that Ti-FAD outperforms the state-of-the-art methods on ZSTAD benchmarks by a large margin: 41.2% (+ 11.0%) on THUMOS14 and 32.0% (+ 5.4%) on ActivityNet v1.3. Code is available at: https://github.com/YearangLee/Ti-FAD.
