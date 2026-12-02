---
title: "Alignment Is Not Usefulness: Aspect-Centered Evidence Reasoning for Multimodal Aspect-Based Sentiment Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00684"
tags: ["MABSA", "多模态情感分析", "证据推理"]
---

# Alignment Is Not Usefulness: Aspect-Centered Evidence Reasoning for Multimodal Aspect-Based Sentiment Analysis

提出ACER框架，以方面为中心评估图文证据有用性，在Twitter-2015/2017取得SOTA。

[阅读原文](https://arxiv.org/abs/2612.00684)

## 内容

arXiv:2612.00684v1 Announce Type: new
Abstract: Multimodal Aspect-Based Sentiment Analysis (MABSA) integrates textual and visual information to identify aspect terms and predict their sentiment polarities in multimodal social media posts. Existing methods mainly rely on aspect--image alignment followed by multimodal fusion, overlooking that aligned visual information may not provide useful sentiment evidence. To address this limitation, we propose ACER, an Aspect-Centered Evidence Reasoning framework for end-to-end MABSA. Going beyond alignment-based fusion, ACER treats each candidate aspect as an independent reasoning unit and evaluates its supporting evidence before prediction. Specifically, it collects aspect-specific textual and visual evidence through query-conditioned attention, and progressively estimates aspect--image alignment, visual sentiment usefulness, and overall evidence sufficiency. These evidence decisions guide the filtering of unsupported aspect candidates and the selective weighting of visual information according to its sentiment usefulness. To supervise the intermediate reasoning process, we employ large language models and multimodal large language models as offline teachers to generate structured aspect-level annotations, while inference requires only the original text--image pair. We further introduce a human-verified evidence-level diagnostic protocol for evaluating textual evidence grounding, aspect--image alignment, visual sentiment usefulness, and aspect-specific visual evidence roles beyond conventional task-level metrics. Experiments on Twitter-2015 and Twitter-2017 show that ACER achieves state-of-the-art performance and substantially outperforms recent large multimodal models, demonstrating the effectiveness of aspect-centered evidence reasoning.
