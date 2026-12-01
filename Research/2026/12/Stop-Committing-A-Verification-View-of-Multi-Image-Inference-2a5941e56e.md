---
title: "Stop Committing: A Verification View of Multi-Image Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40510"
tags: ["GAVR", "多图推理", "免训练验证"]
---

# Stop Committing: A Verification View of Multi-Image Inference

提出免训练验证包装器GAVR，Visual Haystacks在N=50时较联合推理提升18.4至20.5点。

[阅读原文](https://arxiv.org/abs/2611.40510)

## 内容

arXiv:2611.40510v1 Announce Type: cross
Abstract: Answering an image-grounded question in a multi-image context requires identifying the image the question refers to. Models often select the image implicitly and answer in the same pass, leaving no opportunity to recover from a selection error. We decompose end-to-end accuracy into candidate coverage, verification error, and readout accuracy. Guided by this analysis, we introduce \textbf{GAVR}, a training-free wrapper that retains the top-$k$ images ranked by the model's internal pointer, asks the model whether each candidate contains the question's anchor, and answers the original question using the verified image alone. The verification score ranks candidates by the model's affirmative probability, while single-image readout avoids dilution by distractors. Our analysis predicts larger gains as the haystack grows and smaller gains when initial retrieval is already strong. Each verification and readout pass processes one image, using the same frozen model. On Visual Haystacks, GAVR improves over joint inference by 18.4-20.5 points at $N{=}50$ and over pointer top-1 by 5.1 points on average at $N{=}10$ across five models. On a 6000-example multi-image multiple-choice benchmark, gains are at most 3.0 points. Our source code is available at https://github.com/Zhirui-Chen-2/GAVR.
