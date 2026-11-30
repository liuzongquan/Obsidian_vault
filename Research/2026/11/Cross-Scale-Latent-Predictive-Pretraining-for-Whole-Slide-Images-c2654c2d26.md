---
title: "Cross-Scale Latent Predictive Pretraining for Whole-Slide Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35136"
tags: ["Patch-JEPA", "全切片图像", "跨尺度预训练"]
---

# Cross-Scale Latent Predictive Pretraining for Whole-Slide Images

提出Patch-JEPA跨尺度潜空间预测预训练，仅用粗粒度图块推理在四个病理基准上具竞争力。

[阅读原文](https://arxiv.org/abs/2611.35136)

## 内容

arXiv:2611.35136v1 Announce Type: new
Abstract: Whole-slide images (WSIs) contain diagnostic information across magnifications, from tissue architecture to cellular morphology. Multi-scale MIL methods often encode patches from different magnifications independently and combine their representations post hoc, so the patch representations may not fully integrate the complementary information carried by different magnifications. Using both scales also requires fine patch encoding at inference. Cross-scale self-supervised learning (SSL) offers an alternative by introducing interaction during pretraining, but direct representation matching or fine-patch reconstruction does not account for cross-scale asymmetry because fine views contain details unavailable from coarse inputs. We present Patch-JEPA, a cross-scale latent predictive pretraining framework. A frozen fine-scale target encoder produces an ordered fine-scale latent field from aligned fine patches. Separate prediction branches map coarse representations to this field and an aggregated coarse-scale target, training the coarse-scale context encoder without direct cross-scale matching or fine-patch reconstruction. Fine-scale representations are used only as pretraining targets, and the retained context encoder uses only coarse patches for coarse-only inference. Patch-JEPA is competitive with standard SSL, cross-scale SSL, and post-hoc multi-scale WSI pipelines on four pathology benchmarks. On RCC, ridge probing yields $R^2=0.450$ for aligned fine-scale latent-field prediction, compared with $0.231$ for Cross-MAE. Model-side inference cost remains close to a single-scale baseline under a fixed-bag timing protocol.
