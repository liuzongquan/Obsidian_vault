---
title: "Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35363"
tags: ["知识图谱", "智能家居", "Qwen2.5-0.5B"]
---

# Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes

论文用知识图谱引导的本地小模型Qwen2.5-0.5B结合LoRA解析智能家居时序行为，五至七天窗口的解读更稳定。

[阅读原文](https://arxiv.org/abs/2611.35363)

## 内容

arXiv:2611.35363v1 Announce Type: new
Abstract: With the rise in aging populations and single-person households, privacy-preserving smart-home behavior monitoring is increasingly essential for daily living analysis and home-care applications. Smart-home sensors continuously record daily activities; however, these data are typically stored as low-level event logs, which are not directly interpretable as meaningful behavioral patterns. This paper presents a knowledge graph (KG)-guided local large language model (LLM) agent for temporal behavior interpretation in smart homes. The proposed system utilizes Home Assistant sensor histories and Qwen2.5-0.5B-Instruct, a lightweight local LLM, to interpret and explain daily behavior patterns. Sensor records are transformed into behavior-level summaries and organized into rolling-window features to capture multi-day changes. The proposed framework further adapts Qwen2.5 using Low-Rank Adaptation (LoRA) with KG-guided input. Experimental results using an external dataset and local Home Assistant data demonstrate that KG-guided fine-tuning improves the stability and consistency of temporal-state interpretation compared to the base model. Additionally, five-day and seven-day windows yield more stable KG-guided interpretations than shorter windows.
