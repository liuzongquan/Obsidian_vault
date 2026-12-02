---
title: "Reinforcement Learning Restores Reasoning after Corrupted SFT"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26756"
tags: ["GRPO", "推理恢复", "SFT噪声"]
---

# Reinforcement Learning Restores Reasoning after Corrupted SFT

GSM8K监督轨迹被系统性污染后SFT准确率跌至13.8%，GRPO后训练可恢复至约60%，用8条错误三行轨迹初始化更达69.3%。

[阅读原文](https://arxiv.org/abs/2611.26756)

## 内容

arXiv:2611.26756v2 Announce Type: replace
Abstract: We show that reinforcement learning (RL) in reasoning tasks can succeed even when the supervised fine-tuning (SFT) data is severely corrupted. In a mathematical reasoning dataset (GSM8K), we systematically corrupt training trajectories across 361 configurations by injecting realistic error types, varying error locations, trace-answer consistency, and corruption ratios up to 100%. While aggregated SFT-only performance steadily deteriorates under corruption (dropping from 43.61% to 13.80%), Group Relative Policy Optimization (GRPO) post-training consistently restores model accuracy back to gold-baseline levels (approximately 60%). Crucially, initializing RL with as few as N = 8 minimal, incorrect, three-line "form-only" traces boosts post-RL performance to 69.30%, outperforming standard gold SFT initialization (60.71%) and GRPO without SFT (35.00%). Further, we show that SFT accuracy is largely uncorrelated with post-RL accuracy (r approximately 0), demonstrating a fundamental asymmetry in post-training: SFT primarily establishes structural layout (form), while RL independently discovers functional reasoning (function).
