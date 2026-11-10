---
title: "Remembering to Reason: Structured Memory for Scene and Workflow Understanding in Robot-Assisted Surgery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10917"
tags: ["MemSurg", "手术视频理解", "结构化记忆"]
---

# Remembering to Reason: Structured Memory for Scene and Workflow Understanding in Robot-Assisted Surgery

MemSurg用结构化记忆图为手术视频场景与流程推理提供时序证据，较SurgRAW提升10.43个百分点。

[阅读原文](https://arxiv.org/abs/2611.10917)

## 内容

arXiv:2611.10917v1 Announce Type: new
Abstract: Surgical video understanding is an important foundation for intelligent assistance in robot-assisted surgery. Similar surgical views can reflect different actions or procedural stages. Interpreting these views requires access to earlier observations, yet frame-centric prompting leaves this history unavailable. We introduce MemSurg, a framework that remembers surgical observations before reasoning over them. Its structured memory graph stores timestamped entity categories, locations, motion cues, and interaction summaries. Chronological links preserve recent context, while entity-associated links connect recurring observations across the procedure. Task-adaptive retrieval then supplies evidence-grounded prompts for scene and workflow reasoning, supporting both frozen inference and memory-conditioned supervised fine-tuning. Evaluation on robot-assisted prostatectomy and two complementary surgical benchmarks shows a 10.43-percentage-point gain over SurgRAW with GPT-4o. Memory conditioning adds 6.52 points under matched Qwen3-VL-8B fine-tuning, and an inference-time plug-in adds 7.04 points to EndoChat. These results support structured memory as a reusable source of procedural evidence for surgical video understanding. Our code will be publicly released.
