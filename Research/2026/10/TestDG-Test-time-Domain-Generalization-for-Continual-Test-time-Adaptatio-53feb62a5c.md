---
title: "TestDG: Test-time Domain Generalization for Continual Test-time Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2504.04981"
tags: ["TestDG", "持续测试时适应", "域泛化"]
---

# TestDG: Test-time Domain Generalization for Continual Test-time Adaptation

提出TestDG在线测试时域泛化框架，学习域不变特征，在四个CTTA基准中三个达SOTA。

[阅读原文](https://arxiv.org/abs/2504.04981)

## 内容

arXiv:2504.04981v4 Announce Type: replace-cross
Abstract: This paper studies continual test-time adaptation (CTTA), the task of adapting a model to constantly changing unseen domains in testing while preserving previously learned knowledge. Existing CTTA methods mostly focus on adaptation to the current test domain only, overlooking generalization to arbitrary test domains a model may face in the future. To tackle this limitation, we present a novel online test-time domain generalization framework for CTTA, dubbed TestDG. TestDG aims to learn features invariant to both current and previous test domains on the fly during testing, improving the potential for effective generalization to future domains. To this end, we propose a new model architecture and a test-time adaptation strategy dedicated to learning domain-invariant features, along with prototype selection and update mechanisms for effectively managing information from previous test domains. TestDG achieved state of the art on three of four public CTTA benchmarks and performed on par with the best prior method on ImageNet-C. Moreover, it showed superior generalization to unseen test domains.
