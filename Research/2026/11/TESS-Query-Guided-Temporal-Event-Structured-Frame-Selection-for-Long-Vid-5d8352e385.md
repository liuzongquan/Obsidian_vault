---
title: "TESS: Query-Guided Temporal Event-Structured Frame Selection for Long-Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32410"
tags: ["TESS", "长视频理解", "关键帧选择"]
---

# TESS: Query-Guided Temporal Event-Structured Frame Selection for Long-Video Understanding

TESS免训练地按查询选择参考事件与目标事件帧并保持时序，固定帧预算下领先基线4.0至5.5点。

[阅读原文](https://arxiv.org/abs/2611.32410)

## 内容

arXiv:2611.32410v1 Announce Type: new
Abstract: Temporal localization in long videos is challenging because brief, question-relevant events are dispersed among extensive redundant content. Limited visual budgets increase the risk of omitting these events or their temporal context, undermining reliable reasoning. Existing frame selection methods emphasize semantic relevance or temporal coverage, often overlooking the complementary evidence needed to locate related events and establish their temporal relationships. To address this limitation, we propose TESS, a training-free framework for query-guided temporal event-structured frame selection. TESS selects frames that jointly show the reference event and the event asked about, in the required temporal order. Leveraging frozen vision-language representations, TESS integrates soft temporal gating, role-aware budget allocation, and within-role redundancy suppression to preserve complementary event evidence. Extensive experiments across four long-video understanding benchmarks and three multimodal backbones demonstrate that TESS consistently outperforms the strongest compared baseline by 4.0-5.5 percentage points under a fixed frame budget. Further analyses reveal greater improvements on longer videos and robust performance under tighter visual budgets, while independent evidence annotations confirm enhanced event and temporal-relation coverage. These findings establish explicit temporal evidence organization as an effective training-free strategy for preserving event relationships and supporting efficient temporal reasoning over long videos. Our code is available at https://anonymous.4open.science/r/TESS\_code.
