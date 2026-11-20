---
title: "AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26510"
tags: ["AutoMaster", "Skill-FT", "自主后训练"]
---

# AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher

用自然语言技能抑制教师轨迹中的不良习惯，让同一模型成为更好教师，终端、搜索与软件任务提升1.42-8.99点。

[阅读原文](https://arxiv.org/abs/2611.26510)

## 内容

arXiv:2611.26510v1 Announce Type: new
Abstract: Task success alone does not specify which behaviors post-training should reinforce. Even successful teacher trajectories can contain unsupported assumptions, unproductive repetition, or superficial verification. We propose Skill-FT (Skill-Guided Fine-Tuning), which uses natural-language skills to suppress undesirable habits and elicit underrepresented effective behaviors during teacher rollouts, then fine-tunes a target model on the resulting trajectories. We introduce AutoMaster, an autonomous post-training system in which an LLM agent develops these interventions through trajectory analysis, skill design, data selection, and feedback from rollouts and target-model evaluation. Across Terminal, Search, and software engineering tasks with 4B and 9B target models, AutoMaster improves mean performance over Vanilla SFT on successful unguided teacher trajectories by 1.42-8.99 percentage points, with the teacher, task pool, training set size, and SFT recipe held fixed. Together with the ablations and trajectory analyses, these results suggest that behavioral shaping can make a fixed model a more effective teacher. We further find that retaining skill instructions during SFT yields higher mean performance than removing them across all six settings, despite their absence at evaluation and identical supervised outputs. These findings suggest that preserving skill context as part of a training demonstration can support better behavioral internalization.
