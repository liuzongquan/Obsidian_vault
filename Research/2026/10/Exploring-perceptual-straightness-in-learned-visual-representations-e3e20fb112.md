---
title: "Exploring perceptual straightness in learned visual representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34678"
tags: ["感知直线性", "对抗训练", "表征稳健性"]
---

# Exploring perceptual straightness in learned visual representations

研究网络架构与稳健性对视频表征直线性的影响，发现对抗训练可提升但效果依赖任务。

[阅读原文](https://arxiv.org/abs/2610.34678)

## 内容

arXiv:2610.34678v1 Announce Type: cross
Abstract: Humans have been shown to use a "straightened" encoding to represent the natural visual world as it evolves in time (H\'enaff et al. 2019). In the context of discrete video sequences, "straightened" means that changes between frames follow a more linear path in representation space at progressively deeper levels of processing. While deep convolutional networks are often proposed as models of human visual processing, many do not straighten natural videos. In this paper, we explore the relationship between network architecture, differing types of robustness, biologically-inspired filtering mechanisms, and representational straightness in response to time-varying input; we identify strengths and limitations of straightness as a useful way of evaluating neural network representations. We find that (1) adversarial training leads to straighter representations in both CNN and transformer-based architectures but (2) this effect is task-dependent, not generalizing to tasks such as segmentation and frame-prediction, where straight representations are not favorable for predictions; and nor to other types of robustness. In addition, (3) straighter representations impart temporal stability to class predictions, even for out-of-distribution data. Finally, (4) biologically-inspired elements increase straightness in the early stages of a network, but do not guarantee increased straightness in downstream layers of CNNs. We show that straightness is an easily computed measure of representational robustness and stability, as well as a hallmark of human representations with benefits for computer vision models.
