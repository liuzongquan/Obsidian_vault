---
title: "Absent from the Brain or Absent from the Recording? How Neural Sampling and Noise Shape Reverse Predictivity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40116"
tags: ["反向可预测性", "神经采样", "脑活动对比"]
---

# Absent from the Brain or Absent from the Recording? How Neural Sampling and Noise Shape Reverse Predictivity

论文指出神经解码中的反向可预测分数受记录位点数量与噪声限制，建议为每个分数配套两个参照值以免误判模型与大脑不匹配。

[阅读原文](https://arxiv.org/abs/2611.40116)

## 内容

arXiv:2611.40116v2 Announce Type: replace-cross
Abstract: Comparing neural networks and the brain focuses on how accurately the model can predict recorded brain activity. Recent research on reverse predictivity reverses this question and reads model units that brain activity fails to predict as a mismatch between the model and the brain. The control analyses were conducted to rule out the possibility of insufficient neuron sampling. We show that regardless of the recording length, the possibility that the brain has a unit that the recorded sites fail to predict cannot be ruled out. Reverse scores measure the proportion of a unit that the brain expresses at an intensity exceeding the recording resolution limit, which depends on the number of recorded sites and their noise level. Therefore, a brain possessing the entire model can be predicted well by the model, but it may predict the model poorly and give the same results in these control analyses. We suggest using two reference values for each reverse score, which are the scores the same recording would receive if the brain possessed the entire model. In brains built from four language models, where we know what each brain contains, the reverse score of the brain possessing the entire model is 0.15, with the two reference values being 0.15 and 0.12. In recordings of the monkey visual cortex and human brains listening to stories, the reference values account for at least 73 percent of the reverse score's deviation from 1. Reference values also fail to identify missing units. In simulations with only one brain and multiple models, units missing from the brain lower both the reverse score and the reference values.
