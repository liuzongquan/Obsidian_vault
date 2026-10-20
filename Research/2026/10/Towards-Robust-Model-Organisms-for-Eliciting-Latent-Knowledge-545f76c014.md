---
title: "Towards Robust Model Organisms for Eliciting Latent Knowledge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26698"
tags: ["ELK", "模型生物", "蓄意隐瞒"]
---

# Towards Robust Model Organisms for Eliciting Latent Knowledge

训练带选择性、鲁棒性与知识保留三特性的漏洞检测模型生物，为引出潜在知识研究提供测试台。

[阅读原文](https://arxiv.org/abs/2610.26698)

## 内容

arXiv:2610.26698v1 Announce Type: new
Abstract: A key problem in AI safety is eliciting latent knowledge (ELK), extracting information from a model that is misaligned and more knowledgeable than its overseer. For example, a misaligned model used to scan code for vulnerabilities may want to withhold its findings, i.e., sandbag, in order to exploit them later. To study ELK empirically, we need model organisms that mirror this setting. Existing model organisms fall short in several respects. In this work, we train model organisms to withhold solutions in a vulnerability detection task. We combine transcript distillation with counter-prompting and tamper-resistance training to instill three properties that we argue are critical for a useful ELK testbed: 1) Selectivity, the model sandbags when it thinks the overseer doesn't know the answer and complies otherwise, 2) Robustness, the model resists elicitation, and 3) Retention, the model retains a knowledge advantage over the overseer, as opposed to losing the relevant capability. We train a sequence of model organisms and show that our strongest model substantially outperforms prior models on robustness while keeping the other two properties intact. We hope that our model organisms provide a useful ELK testbed for the community, and that our methodology sparks the development of increasingly challenging model organisms.
All our code, models and the dataset are available at https://huggingface.co/collections/lennart-finke/sandbagging.
