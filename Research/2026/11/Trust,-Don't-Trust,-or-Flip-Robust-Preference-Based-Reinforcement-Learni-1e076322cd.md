---
title: "Trust, Don't Trust, or Flip: Robust Preference-Based Reinforcement Learning with Multi-Expert Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.18751"
tags: ["TriTrust", "偏好强化学习", "多专家"]
---

# Trust, Don't Trust, or Flip: Robust Preference-Based Reinforcement Learning with Multi-Expert Feedback

提出TriTrust-PBRL联合学习奖励与专家信任参数，可反转对抗专家的反馈信号。

[阅读原文](https://arxiv.org/abs/2601.18751)

## 内容

arXiv:2601.18751v3 Announce Type: replace-cross
Abstract: Preference-based reinforcement learning (PBRL) learns reward functions from pairwise trajectory comparisons, offering an alternative to explicit reward engineering. In practice, preference data often come from heterogeneous annotators: some accurate, some noisy, and some systematically adversarial. Existing PBRL methods either weight all feedback equally or filter unreliable samples; both strategies struggle when annotators are anti-aligned rather than merely noisy, because filtering discards signal that could instead be recovered by inversion. We introduce TriTrust-PBRL (TTP), which jointly learns a shared reward model and expert-specific trust parameters. During training, trust values move toward positive (trust), near-zero (down-weight), or negative (invert), so that systematically adversarial experts contribute usable signal rather than being discarded. We support the method with a gradient analysis of trust separation and an identifiability result for the reward and trust parameters up to affine reparameterization, and we make explicit the residual global sign ambiguity together with the reliable-majority condition under which our stabilized optimization selects the correct sign. Controlled synthetic experiments map out when this mechanism succeeds, and end-to-end PEBBLE experiments on four continuous-control domains (MetaWorld and DMControl) show that, under a reliable majority of adversarial or noisy experts, TTP recovers strong policies where uniform-weight PEBBLE collapses and improves over sample-level robust baselines in the adversarial setting. TTP requires no expert features beyond an identity index and integrates into existing PBRL pipelines as a drop-in reward-learning objective.
