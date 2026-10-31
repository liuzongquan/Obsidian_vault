---
title: "How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.21106"
tags: ["循环Transformer", "缩放律", "递归等价"]
---

# How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models

通过等深度预训练扫描拟合联合缩放律，测得循环等价指数0.46，并用于区分循环机制改进与训练侧增益。

[阅读原文](https://arxiv.org/abs/2604.21106)

## 内容

arXiv:2604.21106v4 Announce Type: replace-cross
Abstract: We measure how much one recurrence is worth to a looped transformer in equivalent unique parameters. From an iso-depth pretraining sweep across recurrence counts $r \in \{1, 2, 4, 8\}$ spanning ${\sim}50\times$ in training compute, we fit a joint scaling law $L = E + A\,(N\_\text{once} + r^{\varphi} N\_\text{rec})^{-\alpha} + B\,D^{-\beta}$ and measure a recurrence-equivalence exponent $\varphi = 0.46$. Intuitively, $\varphi$ tells us whether looping a block $r$ times is equivalent in validation loss to $r$ unique blocks of a non-looped model (full equivalence, $\varphi{=}1$) or to a single block run repeatedly with no capacity gain ($\varphi{=}0$). Our $\varphi = 0.46$ sits in between, so replacing unique blocks with shared recurrences increases validation loss at matched training compute. For example, at $r{=}4$ a 410M looped model performs on par with a 580M non-looped model, but incurs the training cost of a 1B non-looped one. We demonstrate the utility of $\varphi$ as a diagnostic tool on two case studies: commonly used truncated backpropagation lowers $\varphi$ to $0.38$, indicating that the loop mechanism is poorly trained under truncation, even though validation loss decreases. Conversely, hyperconnections raise $\varphi$ to $0.65$, a genuine capacity gain. Our method separates true loop improvements from training-side gains, a distinction raw validation loss cannot make. Code is available at https://github.com/kschwethelm/looped-lm-scaling.
