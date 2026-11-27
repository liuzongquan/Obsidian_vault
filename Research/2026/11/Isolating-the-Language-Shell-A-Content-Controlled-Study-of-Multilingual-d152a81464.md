---
title: "Isolating the Language Shell: A Content-Controlled Study of Multilingual Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27053"
tags: ["推理蒸馏", "语言外壳", "多语言"]
---

# Isolating the Language Shell: A Content-Controlled Study of Multilingual Reasoning

控制推理内容仅改变监督语言外壳，发现可影响多语言数学推理准确率与输出语言。

[阅读原文](https://arxiv.org/abs/2611.27053)

## 内容

arXiv:2611.27053v2 Announce Type: replace
Abstract: Multilingual reasoning distillation requires choosing the language in which teacher reasoning is presented, yet existing recipes often entangle linguistic form with differences in generation, translation, and filtering. We construct content-controlled supervision by rendering the same verified English trajectories into English, translated target-language, and language-mixed shells, and fine-tune two pretrained students in three target languages, evaluating them on multilingual mathematical reasoning at two difficulty levels. Even with the underlying reasoning content held fixed, we find that shell choice can change downstream accuracy, with effects varying across students, languages, and difficulty levels. Pre-training compatibility does not consistently track these outcomes, and even when our tests find no clear accuracy difference between shells, their output-language behavior can still differ substantially. These results suggest that the supervision shell is a distinct design choice in multilingual reasoning distillation.
