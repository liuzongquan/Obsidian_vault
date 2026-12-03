---
title: "RACE: Learning Multimodal Search through Referential Abstraction and Compositional Evidence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.28382"
tags: ["RACE", "多模态搜索", "指代抽象"]
---

# RACE: Learning Multimodal Search through Referential Abstraction and Compositional Evidence

提出RACE图像条件任务合成框架，通过指代抽象和组合证据构造必须视觉搜索的任务，仅用12K教师轨迹微调Qwen3.5-27B即提升十个多模态基准平均准确率至56.0%。

[阅读原文](https://arxiv.org/abs/2610.28382)

## 内容

arXiv:2610.28382v2 Announce Type: replace
Abstract: Training multimodal search agents requires tasks that make visually grounded search necessary for determining the answer. Textual identity clues and unused target evidence allow shortcuts in synthetic questions, weakening supervision for visual search and evidence integration. We propose RACE, an image-conditioned task synthesis framework that constructs dependencies from images to targets and from target-specific evidence to answers. Referential Abstraction (RA) replaces identity-revealing text with specific visual references or ambiguous relational references resolved by searching among depicted candidates. Compositional Evidence (CE) links retrieved facts about multiple entities in one image or entities from different images into joint questions whose answers require every designated contribution. Both operations also apply to images found during search, allowing new visual observations to determine subsequent search targets or supply answer evidence. Fine-tuning Qwen3.5-27B on only 12K teacher-generated trajectories from RACE raises average accuracy across ten multimodal benchmarks from 53.5 to 56.0, a relative improvement of approximately 4.7% over the matched base agent. Our code, data, and model will be publicly available.
