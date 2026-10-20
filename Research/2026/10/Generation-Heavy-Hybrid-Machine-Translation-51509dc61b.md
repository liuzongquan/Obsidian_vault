---
title: "Generation-Heavy Hybrid Machine Translation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 62
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25107"
tags: ["混合机器翻译", "GHMT", "过生成"]
---

# Generation-Heavy Hybrid Machine Translation

博士论文提出生成密集型混合机器翻译，利用目标语符号资源过生成结构变体再用统计模型筛选，缓解资源不对称。

[阅读原文](https://arxiv.org/abs/2610.25107)

## 内容

arXiv:2610.25107v1 Announce Type: new
Abstract: The state of the art techniques in Machine Translation (MT) require large amounts of symmetric resources from source and target languages. This is true regardless of whether the approach is Transfer or Interlingua, Symbolic or Statistical. Symmetry within these approaches is necessary to ensure quality, robustness and retargetability. In reality, such symmetry, whether it is in terms of structural transfer lexicons, interlingual dictionaries or parallel corpora, is a major bottleneck in developing any MT system.
This dissertation presents an approach to MT that addresses the lack of symmetry by exploiting symbolic and statistical target language resources in source-poor/target-rich language pairs. This approach is called Generation-Heavy Hybrid Machine Translation (GHMT). Expected source language resources include a syntactic parser and a simple one-to-many translation dictionary. No transfer rules or complex interlingual representations are used. Rich target language symbolic resources are used to overgenerate multiple structural variations from a target-glossed syntactic dependency representation of source language sentences. Statistical target-language resource are then used to select amongst the overgenerated translations. The source-target asymmetry of systems developed in this approach makes them more easily retargetable to new source languages.
