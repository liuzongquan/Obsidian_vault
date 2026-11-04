---
title: "Perturb, Repair, Verify: Self-Play Vision-Language Verifiers for Compositional Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05158"
tags: ["PROVE", "自博弈", "视觉语言验证"]
---

# Perturb, Repair, Verify: Self-Play Vision-Language Verifiers for Compositional Understanding

自博弈扰动-校验-修复闭环训练视觉语言验证器，提升细粒度组合理解判别力。

[阅读原文](https://arxiv.org/abs/2611.05158)

## 内容

arXiv:2611.05158v1 Announce Type: new
Abstract: Vision-language verifiers judge whether an image faithfully matches a textual description, yet existing training pipelines typically rely on static supervision from stronger external judges or curated hard-negative data. Such supervision requires external generation or annotation, is teacher-bounded, and is difficult to adapt as model failures evolve. We introduce PROVE (Perturb-and-Repair Optimization for Vision-Language Evaluation), a self-play framework that trains verifiers through a closed perturb-verify-repair-verify loop. Starting from a known-correct image-caption pair, a Mutator introduces a typed perturbation over objects, attributes, counts, or relations. The verifier then judges the perturbed caption and provides textual feedback, which a Repairer uses to recover a faithful caption for re-verification. These two verification rounds produce structured rewards for informative mismatches and visually grounded repairs. Since perturbation, verification, and repair are role-conditioned behaviors of the same evolving multimodal backbone, updating the shared parameters also improves the verifier itself. Experiments show that PROVE improves fine-grained compositional verification across model scales and families and strengthens visual-detail robustness on the reference backbone, with limited, benchmark-dependent changes on broader multimodal tasks.
