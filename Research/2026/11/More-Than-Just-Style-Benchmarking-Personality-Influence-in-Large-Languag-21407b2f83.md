---
title: "More Than Just Style: Benchmarking Personality Influence in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12392"
tags: ["SPACE", "人格影响", "评测基准"]
---

# More Than Just Style: Benchmarking Personality Influence in Large Language Models

论文提出SPACE基准分离人格倾向与能力、指令影响，发现模型内在人格倾向持久且不易被反向指令覆盖。

[阅读原文](https://arxiv.org/abs/2611.12392)

## 内容

arXiv:2611.12392v1 Announce Type: new
Abstract: In addition to the effects of explicit input prompts and instructions, large language model outputs are influenced by underlying behavioral preferences similar to human personality tendencies. These tendencies can affect how models interpret situations and make decisions. However, their influence is difficult to disentangle from the effects of model capabilities and instructions. Therefore, we introduce SPACE, a benchmark framework combining a controlled evaluation protocol with complementary datasets for personality verification, capability assessment, and hierarchical situational tasks. Controlled comparisons across guidance conditions help distinguish personality influence from measured capability changes and immediate instruction effects. Experimental results demonstrate that although prompting can shift generation style, models' internal personality tendencies are persistent and not readily overridden by opposing instructions. Furthermore, these underlying tendencies have an observable influence on LLM task performance, highlighting the need for greater attention to these characteristics and potential applications. Training code and SPACE benchmark specifications are available at https://github.com/Niklauseik/SPACE-training.
