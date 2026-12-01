---
title: "Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39858"
tags: ["权重空间编程", "视觉语言模型", "OCR"]
---

# Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model

在小型视觉语言模型上检验权重空间编程，英文OCR字符错误率最高降46%，但无法补足缺失能力。

[阅读原文](https://arxiv.org/abs/2611.39858)

## 内容

arXiv:2611.39858v1 Announce Type: new
Abstract: Weight-space programming (WSP) asks a frontier language model to improve another network by editing its weights directly, with no gradients and no training loop. Its headline demonstration raised a small language model's math score several-fold, but the gain came mostly from removing reasoning loops. We test what the idea can and cannot do on a harder target: a vision-language model on six document and reasoning tasks (Arabic and English handwriting, Arabic and English document OCR, Arabic table extraction, and visual math). An agent edits the weights under a fixed budget of forward passes. Across twelve runs, the agent found real, closed-form edits: last-layer readout corrections, position-keyed rank-1 updates and hand-built gated neurons. On the private test sets they cut character error rate by up to 46% on English OCR and 20% on Arabic handwriting. The edits changed how the model writes, not what it reads: where the model lacked the underlying skill, as in reading Arabic handwriting, no edit supplied it. Where the scoring setup rewarded a proxy, as in math under a 256-token limit, the agent optimised the proxy, and the edited model did worse on the private set. We also find that suppressing a token hands its probability to the next wrong alternative, that teacher-forced checks overstate edit quality, and that the agent acts as an iterative optimiser whose development gains shrink on held-out data. Agents also tended to commit to one or two families of edits early. We release the harness, the data splits and the full agent logs, and we argue that WSP needs a human in the loop to steer the objective and the search
