---
title: "Do Vision-Language Models Know Their Own Visual Weaknesses? Probing Capability-Level Metacognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32940"
tags: ["VLM", "元认知", "能力评估"]
---

# Do Vision-Language Models Know Their Own Visual Weaknesses? Probing Capability-Level Metacognition

测试VLM对自身视觉弱点的预判能力，发现模型事前认知有限，但答题概率中隐含模型特定弱点信息。

[阅读原文](https://arxiv.org/abs/2611.32940)

## 内容

arXiv:2611.32940v1 Announce Type: cross
Abstract: Metacognition includes knowing one's own strengths and weaknesses across kinds of tasks, not only judging whether a single answer is correct. We test whether vision-language models (VLMs) know in advance which kinds of visual tasks and image conditions are hard for them, across a wide range of open and proprietary models. Because some tasks are hard for every model, we separate what a model knows about this shared difficulty from what it knows about itself. We find that VLMs know little in advance about their visual weaknesses. They misjudge their overall accuracy and do not even know which kinds of tasks are hard for every model, and most misjudge how degraded images affect them. We further train VLMs to predict their own accuracy, which teaches them their own level of accuracy on kinds unseen in training but not which kinds are hard for them. However, information about these weaknesses appears once a model starts solving. On a few unlabeled questions of a kind, the probability a model assigns to its own answers follows weaknesses particular to the model, across kinds of tasks and image conditions. VLMs thus hold information about their own weaknesses that their stated predictions do not yet reflect. By separating what is particular to a model from what holds for every model, our evaluation offers a test for methods that aim to teach VLMs their own weaknesses, and the answer probability offers them a signal to start from.
