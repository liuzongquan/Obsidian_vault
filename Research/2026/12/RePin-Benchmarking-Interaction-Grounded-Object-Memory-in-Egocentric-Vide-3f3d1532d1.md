---
title: "RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01173"
tags: ["RePin", "物体记忆", "第一视角视频"]
---

# RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video

提出RePin基准评估第一视角视频中的交互物体记忆，含5669个问题，发现物体移动后多数模型仍选择旧位置。

[阅读原文](https://arxiv.org/abs/2612.01173)

## 内容

arXiv:2612.01173v1 Announce Type: new
Abstract: We introduce RePin, a benchmark for interaction-grounded object memory in egocentric video. Its three connected tasks (Instance Identification, Place Tracking, and Direction Estimation) link a past use event to a specific instance among similar objects, its latest resting place, and that place's direction from the current view. The target object is out of view for place and direction queries. Matched questions about the same object support controlled reference and evidence comparisons, measure joint correctness across tasks, and test whether answers update after the object moves. Built on HD-EPIC, RePin contains 5,669 questions and 20,653 question-reference combinations with human-reviewed components. We evaluate seven open-weight and two proprietary vision-language models. On shared questions with identical visual inputs, humans score 89-91%, exceeding the best proprietary scores by up to 31.7 percentage points. After an object moves, Place Tracking accuracy drops by 13-34 points for eight of the nine models, and six of the seven open-weight models choose the old place more often than the new one. Even with instance images for Place Tracking and correct place images for Direction Estimation, all three answers are correct for at most 38.9% of matched objects with proprietary models and 3.1% with open-weight models. These results show that current models do not reliably update an object's place and direction as it moves and the wearer's viewpoint changes. Project page: https://vjwq.github.io/RePin
