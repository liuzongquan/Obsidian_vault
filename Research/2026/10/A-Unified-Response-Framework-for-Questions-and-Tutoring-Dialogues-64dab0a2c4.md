---
title: "A Unified Response Framework for Questions and Tutoring Dialogues"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19532"
tags: ["IRT框架", "辅导对话", "学生建模"]
---

# A Unified Response Framework for Questions and Tutoring Dialogues

提出统一框架，在同一项目反应理论尺度上建模学生对问题的作答与辅导对话中的子任务，利用导师动作正则化子任务难度，在两个真实数学教育数据集上超越基线。

[阅读原文](https://arxiv.org/abs/2610.19532)

## 内容

arXiv:2610.19532v1 Announce Type: new
Abstract: Existing student models in educational applications largely focus on student responses to questions. However, as tutoring becomes more accessible at large scale, it is important to analyze dialogues between tutors and students, which may reveal fine-grained evidence on student knowledge. In this work, we propose a unified framework that models both student responses to questions and tutor-posed subtasks during dialogues on a shared item response theory (IRT) scale. We first identify mathematical subtasks in tutoring dialogues, rewrite them into self-contained questions, and identify the correctness of student responses to these subtasks. We then develop an IRT framework that estimates question/subtask difficulty from text, tracks students' evolving abilities across question-answering and dialogue interactions, and a novel method to leverages tutor moves between consecutive subtasks to regularize their difficulty values. We evaluate our framework on two real-world math education datasets containing both human- and AI-tutored dialogues. Results show that our framework outperforms strong baselines on both question difficulty prediction and response correctness prediction.
