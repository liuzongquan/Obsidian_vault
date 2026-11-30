---
title: "InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36998"
tags: ["多轨视频编辑", "节拍感知", "可执行时间线"]
---

# InstructMontage: Beat-Aware Learning for Instruction-Guided Multi-Track Video Editing

InstructMontage用节拍感知分层奖励与指令感知镜头压缩，从指令生成可执行多轨视频时间线。

[阅读原文](https://arxiv.org/abs/2611.36998)

## 内容

arXiv:2611.36998v1 Announce Type: new
Abstract: Instruction-guided video editing requires organizing visual content into a coherent narrative while coordinating multiple tracks on a shared timeline. Learning this capability is challenging: exact-position rewards provide limited guidance for shot ordering, processing numerous shots incurs visual token costs, and existing video annotations offer limited supervision for structured multi-track editing. We introduce InstructMontage, a unified vision-language model to jointly generate shot arrangements, subtitles, and stylized text within a single executable multi-track timeline from editing instructions and source shots. At its core is Beat-Aware Hierarchical Reward (BAHR), which uses narrative beats as an intermediate level of supervision between individual shots and the complete sequence. Derived from reference edits, pseudo beats support complementary rewards for beat-level grouping and within-beat relative ordering, alongside an exact-position objective. These signals guide narrative organization without requiring beat annotations at inference time. To reduce visual input costs, we develop Instruction-Aware Shot Compression (IASC), which uses a lightweight token selector distilled from a frozen model's instruction-to-visual attention to retain native visual tokens and their spatiotemporal positions. We construct MTVE-Bench (Multi-Track Video Editing Benchmark), featuring aligned video, subtitle, and stylized-text annotations. Through supervised fine-tuning followed by group-relative policy optimization, InstructMontage learns to produce structured timelines that can be deterministically rendered into edited videos. We connect narrative-level learning, efficient multi-shot understanding, and executable multi-track editing within a unified framework.
