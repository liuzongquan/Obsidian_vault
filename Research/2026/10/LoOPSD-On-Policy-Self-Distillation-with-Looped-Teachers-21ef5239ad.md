---
title: "LoOPSD: On-Policy Self-Distillation with Looped Teachers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18162"
tags: ["LoOPSD", "自蒸馏", "层执行搜索"]
---

# LoOPSD: On-Policy Self-Distillation with Looped Teachers

提出LoOPSD，通过搜索层执行顺序构造更强教师再做同策略自蒸馏，GSM8K上把Qwen3-1.7B准确率从42.30%提升到79.61%。

[阅读原文](https://arxiv.org/abs/2610.18162)

## 内容

arXiv:2610.18162v1 Announce Type: cross
Abstract: On-policy self-distillation improves a model using guidance from the model itself, but it still requires a teacher that provides more useful predictions than the student. Existing approaches obtain such guidance by giving the teacher additional context or instructions. We ask whether it can instead come from changing how the same model uses its own layers. To address this, we introduce LoOPSD, which searches over a model's layer execution order to construct a stronger teacher and distills its advantage into the student. Specifically, we keep the model weights unchanged while searching for layers to repeat, and use the resulting teacher's predictions on student-generated prefixes to guide learning. We then alternate search and distillation, rebuilding the teacher from the updated student in each round so that the student progressively absorbs the gains from alternative layer execution. Experiments on mathematical and logical reasoning tasks show improvements across models. On GSM8K with a 400-token thinking budget, LoOPSD raises Qwen3-1.7B accuracy from 42.30% to 79.61%; subsequent distillation rounds yield further gains beyond the first round. Together, these findings show that by searching layer execution to construct teachers, we can turn a model's additional computation into improved student capabilities, opening a new avenue for self-distillation to derive supervision from the model's own computation.
