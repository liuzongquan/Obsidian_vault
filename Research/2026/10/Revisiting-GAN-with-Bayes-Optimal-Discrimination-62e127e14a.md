---
title: "Revisiting GAN with Bayes-Optimal Discrimination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.25609"
tags: ["BOLT-GAN", "贝叶斯错误率", "FID"]
---

# Revisiting GAN with Bayes-Optimal Discrimination

以贝叶斯错误率上界重构GAN判别目标，CIFAR-10上FID从60.0降至44.2，LSUN上从102.5降至28.4。

[阅读原文](https://arxiv.org/abs/2510.25609)

## 内容

arXiv:2510.25609v4 Announce Type: replace-cross
Abstract: We approach generative adversarial network (GAN) training from its original real-versus-fake classification viewpoint, replacing the cross-entropy discriminator objective with an upper bound on the Bayes error rate (BER). Using the Bayes optimal learning threshold (BOLT) loss, we formulate an adversarial game in which the discriminator tightens this bound and the generator maximizes it. We characterize the unrestricted optimal discriminator and show that, under balanced class priors, the population game is equivalent to minimizing total variation between the data and generator distributions. Restricting the bounded discriminator to be 1-Lipschitz yields BOLT-GAN. For balanced priors and the full discriminator class, we establish upper and lower bounds relating its population discrepancy to Wasserstein-1 distance on bounded domains. Controlled experiments on four image-generation benchmarks show improved sample quality and coverage over WGAN-GP under matched architectures, optimization settings, and gradient penalties. At a common 20-epoch budget, BOLT-GAN reduces Fr\'echet Inception Distance (FID) from 60.0 to 44.2 on CIFAR-10 and from 102.5 to 28.4 on LSUN Bedroom-64.
