---
title: "HOPD: Historical On-Policy Distillation for SAR MLLM Continual Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25391"
tags: ["HOPD", "SAR持续学习", "策略蒸馏"]
---

# HOPD: Historical On-Policy Distillation for SAR MLLM Continual Learning

将各源采集阶段的LoRA状态存为长期教师监督学生生成前缀，SARVQA-CL上最终均分54.51领先基线2.96点。

[阅读原文](https://arxiv.org/abs/2611.25391)

## 内容

arXiv:2611.25391v1 Announce Type: new
Abstract: Continual SAR interpretation requires multimodal large language models to learn incoming sources while retaining earlier task abilities. This is difficult when acquisition and geographic shifts alter visual evidence, regionally concentrated categories bias answers, and historical images are scarce. We address this problem with Historical On-Policy Distillation (HOPD), which reuses source-acquisition LoRA states as persistent teachers for one evolving student. Archiving each state before consolidation preserves a stable source reference. The teachers supervise student-generated prefixes, transferring historical behavior to the student's changing generation contexts. To enrich sparse replay, original-view teachers guide augmented historical student views while preserving spatial coordinates. This knowledge is consolidated into a single deployed adapter that requires no source identity. On SARVQA-CL, our source-incremental evaluation protocol, HOPD achieves the highest final mean score of 54.51 among the compared methods, exceeding the strongest baseline by 2.96 points. It also improves the final source-macro score in every evaluated task over shared-memory Replay-SFT, with gains across source orders. These results support source-acquisition history as supervision for retaining earlier task performance during continual SAR adaptation. Code and data: https://github.com/zcablii/HOPD.
