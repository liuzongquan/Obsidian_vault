---
title: "Phantom Transfer: Data Poisoning can Survive Data-Level Defences"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.04899"
tags: ["Phantom", "数据投毒", "后门攻击"]
---

# Phantom Transfer: Data Poisoning can Survive Data-Level Defences

提出Phantom Transfer数据投毒攻击，可跨模型和任务存活，并绕过11种数据级防御。

[阅读原文](https://arxiv.org/abs/2602.04899)

## 内容

arXiv:2602.04899v3 Announce Type: replace-cross
Abstract: We present a data poisoning attack -- Phantom Transfer -- with the property that, even if you know precisely how the poison was placed into an otherwise benign dataset, you cannot filter it out. We achieve this by modifying subliminal learning to work in real-world contexts and demonstrate that the attack works regardless of which model produced the data, which model is trained on the data or what the attack target is. Furthermore, the attack survives 11 tested data-level defences, including one where every sample is paraphrased by another model. We characterise when this attack works best and show that it can be used to plant password-triggered behaviours into models while still beating defences. We suggest that future defences should be supplemented with white-box methods and post-training model audits.
