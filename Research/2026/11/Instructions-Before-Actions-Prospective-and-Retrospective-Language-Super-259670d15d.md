---
title: "Instructions Before Actions: Prospective and Retrospective Language Supervision for Driving Vision-Language-Action Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20631"
tags: ["驾驶VLA", "前瞻指令", "ADVLAT-Engine"]
---

# Instructions Before Actions: Prospective and Retrospective Language Supervision for Driving Vision-Language-Action Data

构建同步语音指令、视频与轨迹的引擎，对比前瞻与回溯监督，微调后轨迹误差降23-59%。

[阅读原文](https://arxiv.org/abs/2611.20631)

## 内容

arXiv:2611.20631v1 Announce Type: new
Abstract: Driving vision-language-action (VLA) models can accept navigation instructions, yet predicting a driver's trajectory does not establish that a model follows the instruction. We study how driving-language supervision is collected and evaluated, distinguishing prospective instructions issued before an action from retrospective labels written after observing it. We develop ADVLAT-Engine to synchronize spoken instructions, road-scene video, and vehicle trajectories, and compare three navigation apps on 48 replayed routes. On 87 maneuvers announced by both Google Maps and a passenger, the passenger uses more scene-dependent language. We evaluate four open driving VLAs before and after fine-tuning on prospective navigation-app drives. Fine-tuning reduces passenger-drive trajectory error by 23-59%, but instruction effects remain inconsistent. At real intersections, counterfactual instructions reveal stronger responsiveness: fine-tuned Alpamayo~2 Super gains 31 and 18 accuracy points at 15 and 5~m, while Qwen-Drive follows alternative maneuvers more reliably with a discrete command than with a sentence. We additionally collected retrospective annotations from four people for the driving recordings and describe controlled comparisons of annotation content, timing, and downstream learning; those analyses are pending. Our findings separate maneuver prediction from instruction-following and establish a framework for comparing prospective and retrospective supervision.
