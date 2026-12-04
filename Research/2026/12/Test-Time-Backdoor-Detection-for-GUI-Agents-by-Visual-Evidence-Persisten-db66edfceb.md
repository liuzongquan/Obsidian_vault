---
title: "Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05190"
tags: ["GUI Agent", "后门检测", "VEP"]
---

# Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence

提出Afterglow，基于视觉证据持续性VEP在测试时检测GUI智能体后门触发，无需重训练。

[阅读原文](https://arxiv.org/abs/2612.05190)

## 内容

arXiv:2612.05190v1 Announce Type: new
Abstract: Graphical user interface (GUI) agents act directly on users' devices, making backdoor attacks that induce adversary-specified actions through visual triggers particularly harmful. Conventional defenses rely on costly post-training that can degrade agent performance, while existing test-time detectors struggle on GUI screens: clean and triggered steps can exhibit similarly stable outputs under perturbations and similarly concentrated attention. We find that these steps instead differ in their dependence on visual information: a backdoored GUI agent acts on a mere glimpse of the screen, with evidence for a triggered action persisting under strong suppression of screenshot attention, whereas evidence for a legitimate action fades. To quantify this finding, we introduce visual evidence persistence (VEP), defined as the expected log-likelihood gain of an action under suppressed visual attention relative to a screenshot-free baseline. Building on VEP, we propose Afterglow, a test-time detector that requires neither retraining nor access to poisoned data. It computes VEP for the predicted action type and click across several suppression factors, then uses a small set of unlabeled clean steps to bound the reference likelihood, standardize scores, and calibrate a detection threshold. Steps with abnormally high VEP are flagged for user review before execution. By measuring visual evidence that persists under suppression, Afterglow distinguishes backdoor activation from the concentrated attention needed for legitimate GUI actions. Extensive experiments across multiple GUI benchmarks, backdoor attacks, and model architectures and sizes demonstrate that Afterglow detects triggered steps more reliably than existing detectors.
