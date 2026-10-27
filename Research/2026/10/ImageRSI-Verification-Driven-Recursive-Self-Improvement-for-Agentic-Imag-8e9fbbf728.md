---
title: "ImageRSI: Verification-Driven Recursive Self-Improvement for Agentic Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32120"
tags: ["ImageRSI", "图像生成", "递归自改进"]
---

# ImageRSI: Verification-Driven Recursive Self-Improvement for Agentic Image Generation

提出冻结生成器下的验证驱动递归自改进框架，ImageReq-Bench严格准确率65.66%。

[阅读原文](https://arxiv.org/abs/2610.32120)

## 内容

arXiv:2610.32120v1 Announce Type: cross
Abstract: Complex text-to-image requests remain difficult to satisfy reliably. Verifying and repairing an image can fix an individual output, but a successful repair does not necessarily carry over to other requests. We present ImageRSI, a framework that keeps the image generator frozen and combines three components: five-dimensional verification and repair within each task, an experience library shared across tasks, and offline updating of the judge. Candidate experiences enter the library only after paired A/B validation, and the judge is updated with supervised fine-tuning and GRPO on accumulated image-judgment records and evaluated before reuse. We also introduce ImageReq-Bench, a benchmark of 961 requests built around hard cases in real-world image-generation requests, each paired with an evaluation checklist. ImageRSI achieves a Checklist Strict Accuracy (CSA) of 52.6% on MindBench (with Nano Banana Pro as the generator) and 65.66% on ImageReq-Bench, and we compare system outcomes across judge-training configurations.
