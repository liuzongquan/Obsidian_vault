---
title: "BAGEL: Benchmarking Animal Knowledge Expertise in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16241"
tags: ["BAGEL", "动物知识", "基准测试"]
---

# BAGEL: Benchmarking Animal Knowledge Expertise in Language Models

构建BAGEL动物知识基准，含6822道选择题，评测14个模型发现生态交互识别仍弱。

[阅读原文](https://arxiv.org/abs/2604.16241)

## 内容

arXiv:2604.16241v2 Announce Type: replace-cross
Abstract: Large language models perform well on broad knowledge benchmarks, yet their animal-domain competence remains poorly characterized under a consistent protocol. We introduce BAGEL (\textbf{B}enchmarking \textbf{A}nimal knowled\textbf{G}e \textbf{E}xpertise in \textbf{L}anguage models), a 6,822-question multiple-choice benchmark drawn from Wikipedia, Global Biotic Interactions (GloBI), and bioRxiv. It spans encyclopedic species knowledge, ecological interaction inference, and interpretation of animal-focused preprints. Questions are generated automatically and screened by GPT-5.5 using a rubric calibrated on 150 expert-reviewed items; this process is not exhaustive human adjudication. We evaluate 14 models without external retrieval, using model parameters and question-local evidence. Accuracy varies sharply by source and question type: frontier models that excel on Wikipedia and bioRxiv remain comparatively weak on GloBI participant identification, where pooled errors reveal ecological role confusion. A 100-item post-release bioRxiv probe provides preliminary evidence that GPT-5.4's literature performance is not entirely due to verbatim recall, without ruling out broader training exposure. Proprietary checkpoints lead the best open-weight systems overall, but aggregate scores incompletely characterize animal-domain competence.
