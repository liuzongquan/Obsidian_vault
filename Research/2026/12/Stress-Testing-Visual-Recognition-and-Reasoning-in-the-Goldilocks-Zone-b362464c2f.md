---
title: "Stress-Testing Visual Recognition and Reasoning in the Goldilocks Zone"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39918"
tags: ["Goldilocks", "鲁棒性测试", "文生图扰动"]
---

# Stress-Testing Visual Recognition and Reasoning in the Goldilocks Zone

提出介于微小扰动与分布外之间的压力测试范式，视觉模型分类准确率下降约45%。

[阅读原文](https://arxiv.org/abs/2611.39918)

## 内容

arXiv:2611.39918v1 Announce Type: cross
Abstract: Evaluation of model robustness operates at two extremes: robustness to small perturbations such as imperceptible adversarial attacks or corruptions and out-of-distribution generalization under large dataset-level shifts. We propose a new paradigm -- the ``Goldilocks Zone'' -- that operates between these extremes. Our method starts with test images from existing benchmark datasets, distills them into their core semantics using captioning, and searches for caption perturbations within a perplexity range as a proxy for linguistic plausibility. Using text-to-image generators with these optimally perturbed captions as input, we obtain new datasets containing challenging images to stress-test vision models. By bootstrapping previous edits and compounding additional edits, our approach allows generation of stress-test datasets at multiple depths, thus posing increasing difficulty for downstream models. Comprehensive experiments demonstrate the challenge posed by our automatically constructed stress-tests on visual recognition and reasoning tasks. State-of-the-art models struggle on the Goldilocks stress-tests, with their accuracy of vision models decreasing by $\sim45\%$ on image classification and that of vision-language models by $\sim23\%$ on visual question answering.
