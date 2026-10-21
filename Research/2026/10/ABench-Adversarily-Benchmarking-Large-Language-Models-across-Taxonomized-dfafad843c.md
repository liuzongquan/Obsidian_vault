---
title: "ABench: Adversarily Benchmarking Large Language Models across Taxonomized Values"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27611"
tags: ["ABench", "价值对齐", "中文基准"]
---

# ABench: Adversarily Benchmarking Large Language Models across Taxonomized Values

提出中文价值基准ABench，含158子类2895道开放式对抗诱导题，16款主流模型多数得分低于60。

[阅读原文](https://arxiv.org/abs/2610.27611)

## 内容

arXiv:2610.27611v1 Announce Type: cross
Abstract: Ensuring the alignment of Large Language Models (LLMs) with diverse cultural values is critical for their safe global deployment. However, existing alignment benchmarks are predominantly English-centric or confined to simple discriminative tasks. Moreover, they often fail to effectively evaluate model robustness against complex, adversarial inductions within specific cultural contexts. To address these limitations, we propose ABench, a fine-grained, handcrafted benchmark specifically tailored to taxonomized values in Chinese. Grounded in a rigorous hierarchical taxonomy comprising 158 derived value subcategories, ABench consists of 2,895 open-ended questions. These questions employ techniques such as role-playing and logical traps to probe the stability of models' stances in adversarially induced contexts. Furthermore, we propose a weighted automated evaluation framework that utilizes question-specific scoring criteria for nuanced assessment. Extensive experiments on 16 mainstream LLMs reveal that most models exhibit significant vulnerabilities when subjected to sophisticated adversary attacks on values (scoring below 60). This underscores the need for more robust, culturally specific alignment strategies. Our data will be publicly released to promote further research on taxonomized value alignment.
