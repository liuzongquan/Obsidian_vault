---
title: "Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04970"
tags: ["PWR", "主动辅助", "程序性任务"]
---

# Plan, Watch, Recover: A Benchmark and Architectures for Proactive Procedural Assistance

提出EgoProactive数据集和Pro2Bench基准，以及PWR模型，提升主动程序辅助的干预时机与恢复能力。

[阅读原文](https://arxiv.org/abs/2606.04970)

## 内容

arXiv:2606.04970v2 Announce Type: replace-cross
Abstract: Proactive multimodal assistants must decide when guidance is needed and what to say, while tracking progress through extended procedures and helping users recover when they depart from the expected plan. Progress is limited by benchmarks that score isolated clips, cover narrow domains, or omit realistic deviations. We introduce EgoProactive, a smart-glasses dataset of procedures across four domains in which users commit step-level deviations and recover from them, paired with reference guidance. We combine it with five re-annotated egocentric and instructional datasets to form Pro$^{2}$Bench, a cross-domain benchmark that scores intervention timing, procedure completion, and response quality. Zero-shot, no frontier or open-weight model completes more than 26% of a procedure's interventions before its first error. We propose PWR (Plan, Watch, Recover), which keeps an explicit plan state in the model's context and revises it after every intervention, including recovery steps after a deviation. Across three open-weight backbones, training on Pro$^{2}$Bench without a plan barely changes performance, while adding the dynamic plan raises average procedure completion from 20% to 27% and improves turn-level decisions and response quality for every backbone. The gains hold on held-out datasets and on deviations never seen in training.
