---
title: "MASTER: Medical Annotation Skills Transferred from Expert Recordings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02289"
tags: ["MASTER", "医学分割", "技能迁移"]
---

# MASTER: Medical Annotation Skills Transferred from Expert Recordings

提出从专家录制中学习可执行分割技能的MASTER框架，七个解剖与病理任务平均Dice 0.799。

[阅读原文](https://arxiv.org/abs/2612.02289)

## 内容

arXiv:2612.02289v1 Announce Type: cross
Abstract: Existing medical segmentation agents primarily orchestrate pretrained interactive segmentation models, but fail to capture experts' procedural annotation knowledge and transfer it to unseen subjects and segmentation tasks. To address these limitations, we present MASTER, an agentic framework that learns executable segmentation skills from expert recordings and transfers them to unseen segmentation tasks. By extracting reusable software-operation skills and target-specific annotation knowledge from demonstrations, MASTER enables an execution agent to autonomously annotate, inspect, and refine 3D segmentations in annotation software. Given a single demonstration and its reference annotation of an unseen target, MASTER adapts its learned skills through demonstration-guided reflection and execution feedback, without task-specific model retraining. Experiments across seven anatomical and pathological segmentation tasks spanning multiple MRI sequences and CT demonstrate its effectiveness and generalizability. MASTER achieves a mean Dice of 0.799, 0.143 higher than the strongest promptable segmentation model and 0.286 higher than the strongest skill-building method. Its skills also transfer between frontier AI models. These results highlight the potential of transferring expert annotation procedures, toward adaptable medical image segmentation.
