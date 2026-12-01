---
title: "Absent from the Brain or Absent from the Recording? Why Reverse Predictivity Alone Cannot Tell"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40116"
tags: ["逆向预测", "大脑记录", "神经对比"]
---

# Absent from the Brain or Absent from the Recording? Why Reverse Predictivity Alone Cannot Tell

论证单次记录无法由逆向预测分数推出大脑缺失某单元，建议对每个分数引入两个参考值校正。

[阅读原文](https://arxiv.org/abs/2611.40116)

## 内容

arXiv:2611.40116v1 Announce Type: cross
Abstract: Comparing neural networks and the brain focuses on how accurately the model can predict recorded brain activity. Recent research on reverse predictivity reverses this question, treating model units that brain activity fails to predict as things the model has but the brain lacks. We demonstrate that a single recording cannot support this interpretation. We show that regardless of the recording length, the possibility that the brain has a unit that the recorded sites fail to predict cannot be ruled out. Reverse scores measure the proportion of a unit that the brain expresses at an intensity exceeding the recording resolution limit, which depends on the number of recorded sites and their noise level. Therefore, a brain possessing the entire model can be predicted well by the model, but it may fail to predict the model well and exhibit phenomena previously considered evidence of absence. We suggest using two reference values for each reverse score, which are the scores the same recording would receive if the brain possessed the entire model. In brains built from four language models, where we know what each brain contains, the reverse score of the brain possessing the entire model is 0.15, with the two reference values being 0.15 and 0.12. In recordings of the monkey visual cortex and human brains listening to stories, at least 73 percent of the reverse score's deviation from 1 would remain even if the brain possessed the entire model.
