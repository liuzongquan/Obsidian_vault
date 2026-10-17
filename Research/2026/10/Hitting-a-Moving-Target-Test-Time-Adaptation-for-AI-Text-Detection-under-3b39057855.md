---
title: "Hitting a Moving Target: Test-Time Adaptation for AI Text Detection under Continual Distribution Shift"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.25152"
tags: ["AI文本检测", "测试时适应", "分布漂移"]
---

# Hitting a Moving Target: Test-Time Adaptation for AI Text Detection under Continual Distribution Shift

利用推理时样本同质性做测试时适应，Pangram仅检出27.0%对抗AI文本，其方法达93.3%。

[阅读原文](https://arxiv.org/abs/2606.25152)

## 内容

arXiv:2606.25152v2 Announce Type: replace-cross
Abstract: Deployed AI text detection approaches are supervised, relying on training-time access to labeled datasets of both human-written and AI-generated text. This approach is vulnerable to three types of distribution shifts that occur continually post-deployment, and for which labeled data is often unavailable: adversarial humanization, new LLMs being released, and unidentifiable temporal drift in human writing after widespread LLM usage. Simultaneously, existing approaches do not leverage a key signal of LLM usage: inference-time homogeneity. We propose a test-time adaptation (TTA) approach that adapts to distribution shifts by leveraging homogeneity among unlabeled samples observed at inference time. Empirically, we find that state-of-the-art supervised detectors systematically fail when they encounter distribution shifts in AI-generated and human writing, both adversarial and natural, while TTA with semi-supervised learning is largely robust; e.g., the commercial model Pangram detects just 27.0% of our adversarial AI-generated text, compared to 93.3% for our test-time approach. We establish that TTA is a promising framework for AI text detection in the wild.
