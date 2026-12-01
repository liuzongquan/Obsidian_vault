---
title: "Guessing or Looking? Visual Evidence Tracing and Anchoring for Whole-Slide Pathology VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39487"
tags: ["PathSleuth", "病理VLM", "证据追踪"]
---

# Guessing or Looking? Visual Evidence Tracing and Anchoring for Whole-Slide Pathology VLMs

提出PathSleuth，通过槽位路由、梯度删除和替换实验追踪全切片病理VLM的视觉证据，并用以改进证据锚定训练。

[阅读原文](https://arxiv.org/abs/2611.39487)

## 内容

arXiv:2611.39487v1 Announce Type: cross
Abstract: Whole-slide pathology questions often hinge on local tissue patterns, such as those distinguishing ductal from lobular breast carcinoma. Models compress gigapixel slides into a few visual tokens. Answer accuracy alone gives little indication of which tissue regions influenced a prediction. PathSleuth uses Visual Evidence Tracing for visual attribution across tissue patches, eight compressed slots and the language model. We trace each slot to its patches through routing weights and test their influence by gradient-guided deletion. Linear probes measure how well each slot encodes the queried attribute. Replacing one slot at a time with its counterpart from another patient measures its effect on the correct answer. We compare attention across heads and layers at question and pre-answer positions, then block visual connections at individual layers. In TC-SSA-8, attribute information correlates weakly with slot influence. PathSleuth combines report-attribute supervision with evidence-anchored instruction tuning on slide substitutions and regional feature exchanges that preserve or change the target. After training, slots that rank highly across attributes have greater influence on answers. Restoring the three highest-ranked slots after a full swap recovers 81% of the mean loss in correct-answer log probability. PathSleuth-8 leads the evaluated models on both SlideBench-Evidence measures, while its SlideChat-initialised variant leads on SlideBench-VR.
