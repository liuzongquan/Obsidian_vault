---
title: "Semantic World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.19818"
tags: ["语义世界模型", "VLM规划", "机器人控制"]
---

# Semantic World Models

将世界建模转为对未来帧语义信息的视觉问答，用VLM构建语义世界模型并验证优于重建式方法。

[阅读原文](https://arxiv.org/abs/2510.19818)

## 内容

arXiv:2510.19818v2 Announce Type: replace-cross
Abstract: Planning with world models offers a powerful paradigm for robotic control. Conventional approaches train a model to predict future frames conditioned on current frames and actions, which can then be used for planning. However, the objective of predicting future pixels is often at odds with the actual planning objective; strong pixel reconstruction does not always correlate with good planning decisions. This paper posits that instead of reconstructing future frames as pixels, world models only need to predict task-relevant semantic information about the future. For such prediction the paper poses world modeling as a visual question answering problem about semantic information in future frames. This perspective allows world modeling to be approached with the same tools underlying vision language models. Thus, vision-language models can be trained as "semantic" world models through a supervised finetuning process on image-action-text data, enabling planning for decision-making while inheriting many of the generalization and robustness properties from the pretrained vision-language models. In this paper, we introduce this new method and validate it on simulated robotic tasks leading to improvements over typical paradigms of reconstruction-based action-conditional world modeling. Website available at https://weirdlabuw.github.io/swm.
