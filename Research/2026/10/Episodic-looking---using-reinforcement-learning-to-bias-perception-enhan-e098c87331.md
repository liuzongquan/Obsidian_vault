---
title: "Episodic looking - using reinforcement learning to bias perception enhances few-shot and continual learning with protection from forgetting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38577"
tags: ["持续学习", "少样本学习", "互补学习系统"]
---

# Episodic looking - using reinforcement learning to bias perception enhances few-shot and continual learning with protection from forgetting

基于互补学习系统用强化学习偏置感知，提升少样本与持续学习并抵抗遗忘。

[阅读原文](https://arxiv.org/abs/2610.38577)

## 内容

arXiv:2610.38577v1 Announce Type: cross
Abstract: There is a fundamental contradiction between the desire for models that can generalize, and models that can continuously adapt to recent input with changing statistics. These conditions, captured in few-shot and continual learning settings, can bias or disrupt learned representations. This harms generalization to a broader context, leaving the model unable to overcome input variance.
This paper proposes a solution based on the Complementary Learning System architecture (CLS), in which a Short-Term Memory (STM) delegates generalization to a slow, statistical Long-Term Memory (LTM). Delegation is achieved by working in a space of robust, generalized perceptions produced by the LTM. With this separation, the STM can focus on memorizing recent input and avoiding interference between memories.
We show that on an image classification task, the resulting CLS model is more resistant to forgetting in a domain-incremental continual learning setting than a baseline ResNet LTM, and generalizes more effectively in a few-shot setting than other continual learners.
In the continual setting, overall accuracy is slightly worse than existing continual learning models, but with a different mix of performance characteristics. Results analysis suggests that the model is limited by the representations and representational plasticity of the LTM. In future work, we will seek to address this by replaying STM memories to the LTM.
