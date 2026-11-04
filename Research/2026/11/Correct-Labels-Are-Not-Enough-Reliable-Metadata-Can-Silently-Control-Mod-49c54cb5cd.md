---
title: "Correct Labels Are Not Enough: Reliable Metadata Can Silently Control Model Behavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04395"
tags: ["元数据依赖", "微调", "奖励分数"]
---

# Correct Labels Are Not Enough: Reliable Metadata Can Silently Control Model Behavior

发现微调数据中正确标签下的元数据可被模型依赖，测试时移动标注会使模型97-100%选错。

[阅读原文](https://arxiv.org/abs/2611.04395)

## 内容

arXiv:2611.04395v1 Announce Type: new
Abstract: Fine-tuning data can include metadata that predicts the correct answer, such as a reward-model score or a quality label. We ask whether a model learns to rely on this metadata even when every training label is correct. We fine-tune 7-9B open-weight models from three families on multiple-choice questions in which (Reward: 5) always marks the correct option; when this annotation is moved to a wrong option at test time, models select that option on 97-100% of CommonsenseQA items. Removing it leaves most answers correct, so evaluation without it misses the dependence. Cue-following rises sharply with training-time reliability and develops even with neutral or nonsense annotation words, although test-time wording affects its strength. A Qwen3 experiment also finds cue dependence in option-letter scores after direct preference optimization. Audits can test for this dependence by moving or removing visible annotations while holding the task and correct answer fixed.
