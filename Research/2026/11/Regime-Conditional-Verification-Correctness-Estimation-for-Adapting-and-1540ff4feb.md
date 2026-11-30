---
title: "Regime-Conditional Verification: Correctness Estimation for Adapting and Monitoring Safety Classifiers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.14089"
tags: ["RCV", "安全分类器", "分布漂移"]
---

# Regime-Conditional Verification: Correctness Estimation for Adapting and Monitoring Safety Classifiers

提出轻量包装层RCV，利用分类器内部表征估计与部署方策略不一致概率并选择性纠正，无需重训即可挽回最多0.81此前漏检的不安全内容，并提供漂移检测信号。

[阅读原文](https://arxiv.org/abs/2608.14089)

## 内容

arXiv:2608.14089v4 Announce Type: replace
Abstract: Safety classifiers deployed with large language models often fail for two reasons: their decisions reflect the policy learned during training rather than the deployer's desired policy, and their performance degrades as deployment traffic evolves. We present Regime-Conditional Verification (RCV), a lightweight wrapper that adapts an off-the-shelf safety classifier without retraining it. RCV estimates, from the classifier's internal representations, the probability that each prediction disagrees with the deployer's policy, and selectively corrects predictions likely to be wrong. The same correctness estimates also provide a label-free signal for detecting distribution shift, enabling a maintenance loop that updates the correctness estimation layer and resorts to classifier fine-tuning only when repair fails within a label budget. Across three off-the-shelf safety classifiers and two benchmark datasets, RCV improves adherence to the deployer's policy in every classifier-dataset combination, catching up to 0.81 of previously missed unsafe content without modifying the underlying classifier. In a deployment study with ten attack campaigns, each a harm category held out of RCV's training, RCV detects every campaign in a dedicated injection panel; in the maintenance census most drift episodes are repaired without updating the classifier, and the fine-tune is reserved for the residual episodes.
