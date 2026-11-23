---
title: "Isolating the Language Shell: A Content-Controlled Study of Multilingual Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27053"
tags: ["多语言推理", "蒸馏外壳", "内容受控"]
---

# Isolating the Language Shell: A Content-Controlled Study of Multilingual Reasoning

固定推理内容只改语言外壳，发现外壳选择会改变多语言数学推理准确率。

[阅读原文](https://arxiv.org/abs/2611.27053)

## 内容

arXiv:2611.27053v1 Announce Type: new
Abstract: Multilingual reasoning distillation requires choosing the language in which teacher reasoning is presented, yet existing recipes often entangle linguistic form with differences in generation, translation, and filtering. We construct content-controlled supervision by rendering the same verified English trajectories into English, translated target-language, and language-mixed shells, and fine-tune two pretrained students in three target languages, evaluating them on multilingual mathematical reasoning at two difficulty levels. Even with the underlying reasoning content held fixed, we find that shell choice can change downstream accuracy, with effects varying across students, languages, and difficulty levels. Pre-training compatibility does not consistently track these outcomes, and even when our tests find no clear accuracy difference between shells, their output-language behavior can still differ substantially. These results suggest that the supervision shell is a distinct design choice in multilingual reasoning distillation.
