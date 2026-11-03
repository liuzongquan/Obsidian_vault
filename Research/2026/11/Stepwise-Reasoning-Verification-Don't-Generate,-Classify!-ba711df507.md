---
title: "Stepwise Reasoning Verification: Don't Generate, Classify!"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.25441"
tags: ["步骤验证", "NLI", "分类器"]
---

# Stepwise Reasoning Verification: Don't Generate, Classify!

把逐步推理验证建模为自然语言推理分类任务，0.15B编码器分类器优于多数4B生成式验证器，且所需标注少约十倍。

[阅读原文](https://arxiv.org/abs/2610.25441)

## 内容

arXiv:2610.25441v2 Announce Type: replace
Abstract: Verifying the reasoning of large language models is increasingly important as they are applied to complex mathematical and scientific problems. Existing work focuses on large decoder models and reports mixed results for generative and discriminative verifiers, leaving unclear which paradigm is more effective and whether large models are necessary. In this work, we cast stepwise verification as a natural language inference task: the problem and partial solution prefix form the premise, while the next reasoning step serves as the hypothesis to be classified as entailed or non-entailed. This formulation enables error localisation at individual reasoning steps and direct comparison of encoder classification, decoder classification, and decoder verdict generation across model scales and annotation budgets. Across five reasoning datasets, a 0.15B encoder classifier outperforms most generative verifiers with up to 4B parameters. On identical decoder backbones, classification outperforms generation from 0.5B to 4B parameters and matches it on the strongest 7B backbone---reaching comparable performance with roughly one tenth as many annotated problems. Our findings establish classification as a parameter- and data-efficient approach to stepwise verification and show that strong verification does not require large generative decoders.
