---
title: "The Cost of Omission: How Missing Class Names Degrade Open-Vocabulary Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38083"
tags: ["NoM", "开放词汇检测", "类别名缺失"]
---

# The Cost of Omission: How Missing Class Names Degrade Open-Vocabulary Detection

发现开放词汇检测器类别列表缩短至8类时AP50最多掉16.2点，提出免训练NoM补入场景类别名，恢复约79%/66%损失。

[阅读原文](https://arxiv.org/abs/2611.38083)

## 内容

arXiv:2611.38083v1 Announce Type: new
Abstract: Open-vocabulary detectors are typically evaluated with a full class list, although users often ask for only a few classes. On COCO, shortening the list to eight classes can cost a text-fusion detector up to 16.2 AP50 points and can reverse the ordering of detectors. We propose NoM, a training-free method that adds scene names proposed from the image, filters out names closely related to the query, and restricts predictions to the queried classes. Controlled measurements motivate these steps. Adding names of objects present in the image improves recognition even when the detector cannot report those names, while the same number of absent names helps little. With the classifier fixed, removing an object's own name changes its visual representation and can cause it to be reported as a queried class. A first-order analysis predicts the resulting score change from the direction of the feature update more accurately than from the attention weight on the name alone. A name closely related to a queried class can even lower the score of a true instance of that class, which is why NoM filters such names. With eight queried classes and the same output restriction, NoM outperforms attention sinks and recovers 79% and 66% of the lost AP50 on Grounding DINO-L and LLMDet-L, respectively. In Qwen2.5-VL, a longer list can help when forming the image representation yet hurt when generating the answer. Code will be made publicly available.
