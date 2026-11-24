---
title: "Certified Defense against Adversarial Patches on Traffic Signs via Mask-Aware Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30840"
tags: ["认证防御", "对抗补丁", "交通标志"]
---

# Certified Defense against Adversarial Patches on Traffic Signs via Mask-Aware Training

提出掩码感知训练增强PatchCleanser对交通标志对抗补丁的认证防御，认证准确率升至60%。

[阅读原文](https://arxiv.org/abs/2611.30840)

## 内容

arXiv:2611.30840v1 Announce Type: new
Abstract: Adversarial patches are a practical threat to traffic-sign recognition: a small sticker on a sign can change a classifier's decision. PatchCleanser is a certified defense that applies two rounds of masking and, for every image it certifies, provably returns the correct label for any patch that fits inside one mask. We show that on traffic signs the defense certifies almost nothing when paired with a normally trained classifier (1.7% to 4.8% certified accuracy on GTSRB), because a single mask can hide the small central symbol that distinguishes sign classes. We propose mask-aware training, which trains the classifier on images occluded by random pairs drawn from the defense's own mask set, with a sampling bias toward masks over the sign's centre. The defense, mask set and certification procedure are unchanged, so the guarantee is preserved. For an ImageNet-pretrained ResNet-50, mask-aware training raises certified accuracy from 4.8% to 60.0%. Under real per-image adversarial patches, the defended ResNet-50 reaches 85.7% accuracy, versus 74.6% for the original PatchCleanser with a normally trained ResNet-50.
