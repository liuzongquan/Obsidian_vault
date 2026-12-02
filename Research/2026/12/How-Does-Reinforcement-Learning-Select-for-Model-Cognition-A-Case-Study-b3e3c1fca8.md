---
title: "How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02221"
tags: ["Olmo 3", "评估意识", "强化学习"]
---

# How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3

研究RL如何间接选择模型内部认知，分析Olmo-3.1-32B口头化评估意识，发现特定RL环境提高该行为并识别其与生成长度规避的机制联系。

[阅读原文](https://arxiv.org/abs/2612.02221)

## 内容

arXiv:2612.02221v1 Announce Type: new
Abstract: Reinforcement learning places direct selection pressure on the outputs of language models which are seen by the reward function. This typically excludes the internals and Chain of Thought of the model-what we refer to as model cognition. Thus, selection on model cognition is only indirect, via its association with behaviours seen by the reward function. Understanding how this indirect selection operates is an important part of ensuring that we can build models which have the cognition we want, i.e., are doing the right thing, for the right reasons. This paper performs an analysis of the learning dynamics in one case study of undesired cognition arising through reinforcement learning: verbalised evaluation awareness in Olmo-3.1-32B. We perform Post-Training Diffing experiments and find that one particular RL environment induces higher rates of verbalised evaluation awareness than the others, both in-distribution and out-of-distribution. We subsequently develop a quantitative metric of selection pressure for verbalised evaluation awareness over the run, and demonstrate how this enables us to disentangle distinct mechanistic pathways through which RL selects for verbalised evaluation awareness. Through this analysis, we identify an unintuitive mechanism we were unable to predict a priori-that verbalised evaluation awareness co-occurs with the model avoiding hitting its generation budget-and perform further Post-Training Diffing to validate our understanding.
