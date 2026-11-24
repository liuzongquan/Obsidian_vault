---
title: "VeriWorld: A Verifiable Visual SWE-Bench for Spatial Reasoning in 3D Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30226"
tags: ["VeriWorld", "空间推理", "3D环境"]
---

# VeriWorld: A Verifiable Visual SWE-Bench for Spatial Reasoning in 3D Environments

发布可验证3D空间推理基准，发现VLM存在视觉到结构鸿沟，且动作空间与评测框架会改变结果。

[阅读原文](https://arxiv.org/abs/2611.30226)

## 内容

arXiv:2611.30226v1 Announce Type: new
Abstract: Vision-language models (VLMs) are increasingly used for spatial tasks such as navigation and manipulation, where they must infer geometry and object relationships from visual input in order to act correctly. Existing benchmarks usually test perception and reasoning in isolation, making it hard to tell whether failures come from visual understanding, downstream reasoning, or the bridge between them. We introduce VeriWorld, a benchmark for spatial reasoning in interactive 3D environments with executable actions and deterministic verification. For task families where all three channels are well-defined, we evaluate matched visual, structured, and combined input conditions on the same instance, environment, and verifier; families without a clean visual/structured/combined split are reported separately. This design supports controlled comparisons of perception, reasoning, and their interaction. Using this setup, we uncover two diagnostic findings. First, models often perform much better when task-relevant information, such as object identity, current state, or target location, is given explicitly than when it must be read from the rendered scene, revealing a recurring visual-to-structure gap. Second, action-space and harness design can change outcomes even under the same task and information condition, showing that interaction protocol is itself a confounding variable. VeriWorld is open-sourced to support reproducible and fine-grained evaluation of spatial reasoning in VLMs.
