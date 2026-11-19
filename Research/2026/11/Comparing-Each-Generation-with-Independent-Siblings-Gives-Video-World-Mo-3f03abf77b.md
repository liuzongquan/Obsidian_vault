---
title: "Comparing Each Generation with Independent Siblings Gives Video World Model Post-Training a Proper Objective for Outcome Frequencies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24512"
tags: ["SibPO", "视频世界模型", "策略优化"]
---

# Comparing Each Generation with Independent Siblings Gives Video World Model Post-Training a Proper Objective for Outcome Frequencies

提出SibPO用独立同分布兄弟样本估计逆频率权重进行视频世界模型后训练，PisaBench上着陆时间KS距离降低9.1-10.2%。

[阅读原文](https://arxiv.org/abs/2611.24512)

## 内容

arXiv:2611.24512v1 Announce Type: new
Abstract: Video world models are used as simulators, so when a first frame leaves several physical outcomes open, repeated generations should produce each outcome as often as it occurs in the data. Physics post-training scores every generation against the single recorded future of its history, which makes single videos more faithful, but the expected score is linear in the model distribution and is maximized by always producing the most likely outcome. The log-likelihood of the recorded outcome is maximized by the data distribution, and its gradient weights agreement with the record by the inverse of how often the model produces the generated outcome, a frequency that other generations of the same history with independent noise, its siblings, can estimate. To train with this weight from a finite group, we propose SibPO, which performs Sibling-paired Policy Optimization: siblings estimate a truncated inverse-frequency weight for agreement with the record, and a second term subtracts the same weight times the agreement with the siblings, which makes the expected objective a strictly proper divergence over outcome cells at every group size. On PisaBench, SibPO lowers the KS distance to simulated landing times by 9.1-10.2% relative to the strongest method outside its reward family on three of four video models without degrading single videos, and it lowers the error of estimated robot policy success rates by 13%.
