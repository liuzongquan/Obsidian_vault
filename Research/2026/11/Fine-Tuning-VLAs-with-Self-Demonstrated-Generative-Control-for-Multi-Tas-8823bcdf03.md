---
title: "Fine-Tuning VLAs with Self-Demonstrated Generative Control for Multi-Task Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.19490"
tags: ["VLA", "自监督微调", "ALOHA"]
---

# Fine-Tuning VLAs with Self-Demonstrated Generative Control for Multi-Task Manipulation

用零样本VLA自生成交互数据微调，在ALOHA真机提升多任务操作并缓解遗忘。

[阅读原文](https://arxiv.org/abs/2608.19490)

## 内容

arXiv:2608.19490v2 Announce Type: replace-cross
Abstract: State-of-the-art vision-language-action (VLA) models such as pi0.5 exhibit strong semantic understanding, instruction following and task behavior. However, when deployed on new robots, even minor mismatches in hardware configuration relative to pretraining can cause severe performance drops. Finetuning the VLA on in-domain expert data from the new embodiment improves performance on the expert task but leads to a loss in its original instruction following and behavioral priors. In this paper, we propose a self-supervised method that generates online interaction rollouts from the zero-shot VLA as additional training data for finetuning. Our experiments show this yields strong multi-task manipulation policies on the target robot that (1) inherit pretrained tasks distilled from the zero-shot VLA without expert demos for them, (2) improve success and generalist instruction following beyond expert-only fine-tuning on expert-teleoperated tasks, and (3) mitigate forgetting of held-out tasks from the pretrained policy, not part of fine-tuning. We demonstrate the success of our approach across test sets probing generalization on a real ALOHA robot and a new simulation benchmark in RoboTwin. Video results are available at https://self-supervised-control.pages.dev/
