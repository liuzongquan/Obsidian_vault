---
title: "CIPHER: Cross-Paper Implementation and Pipeline Harmonization for Evaluation and Reproduction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.24081"
tags: ["CIPHER", "文生图越狱", "复现框架"]
---

# CIPHER: Cross-Paper Implementation and Pipeline Harmonization for Evaluation and Reproduction

提出论文到管线的智能体框架CIPHER，复现11种文生图越狱方法，平均绝对复现误差3.3个百分点。

[阅读原文](https://arxiv.org/abs/2606.24081)

## 内容

arXiv:2606.24081v2 Announce Type: replace-cross
Abstract: Reproducing text-to-image (T2I) jailbreak methods requires integrating diverse attack algorithms with image generation, safety filtering, and multimodal evaluation under each study's native protocol. The heterogeneity and tight coupling of these components make faithful reproduction challenging, limiting the applicability of existing automated frameworks designed for text-based LLM jailbreaks. To bridge this gap, we present CIPHER, a paper-to-pipeline agent framework for efficient and faithful reproduction of T2I jailbreak methods. CIPHER separately constructs paper-specific attack modules and evaluation pipelines, then integrates them through a unified runtime contract that decouples attack logic from shared evaluation infrastructure. Specification audits ensure consistency with each paper's original methodology and evaluation protocol. To further improve reproduction quality and efficiency, we introduce experience-driven self-improvement, combining execution-guided refinement within each task with persistent memory for reusing verified implementations across tasks. We evaluate CIPHER on 11 representative T2I jailbreak methods, achieving mean and median absolute reproduction errors of 3.3 and 1.7 percentage points, respectively, and establishing a standardized cross-model benchmark across 10 reproduced methods. Across three attack families, memory reuse improves code quality by up to 11.5\% and reduces audit iterations for two methods. Moreover, on a held-out method, progressively accumulated memory increases the reproduced attack success rate from 45.3\% to 57.0\%. These results demonstrate that CIPHER enables faithful automated T2I jailbreak reproduction while improving subsequent implementations through accumulated experience.
