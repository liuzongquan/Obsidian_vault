---
title: "Generator-Aligned Reward Modeling with Target-Aware Bounded Optimization for Visual Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07648"
tags: ["GenTA", "奖励建模", "视觉生成"]
---

# Generator-Aligned Reward Modeling with Target-Aware Bounded Optimization for Visual Generation

提出GenTA生成器相关且目标锚定的奖励后训练框架，通过生成器引导判别奖励建模与目标锚定有界优化，提升细粒度视觉属性指令遵循并保持生成质量。

[阅读原文](https://arxiv.org/abs/2611.07648)

## 内容

arXiv:2611.07648v3 Announce Type: replace
Abstract: Reward-guided post-training has substantially improved the generation quality and instruction-following capabilities of visual generative models. However, fine-grained visual-attribute instruction following remains challenging, even when the desired attributes are already within the pretrained generator's capabilities. Addressing this challenge requires reward supervision that captures subtle attribute differences while remaining relevant to the generator's output distribution. Moreover, unconstrained reward maximization may lead to overoptimization and degrade generation quality. We propose GenTA, a Generator-relevant and Target-Anchored reward post-training framework for fine-grained visual-attribute instruction following. GenTA consists of two complementary components. Generator-guided Discriminative Reward Modeling (GDRM) constructs generator-relevant supervision through generator-guided real-example selection and content-matched comparisons, enabling reward models to distinguish fine-grained visual attributes from unrelated content variations. Target-Anchored Reward Optimization (TARO) calibrates a smooth, upper-bounded reward objective using real positive examples, reducing excessive optimization as the target reward level is approached. TARO is optimizer-independent and supports both direct reward-gradient and policy-based post-training. Experiments on image and video generation demonstrate that GenTA improves fine-grained visual-attribute instruction following while maintaining competitive generation quality, highlighting the complementary benefits of generator-relevant reward learning and target-anchored optimization.
