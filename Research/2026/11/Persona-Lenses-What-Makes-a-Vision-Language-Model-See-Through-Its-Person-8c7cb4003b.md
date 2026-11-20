---
title: "Persona Lenses: What Makes a Vision-Language Model See Through Its Persona's Eyes?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25508"
tags: ["Persona", "视线预测", "Qwen3-VL"]
---

# Persona Lenses: What Makes a Vision-Language Model See Through Its Persona's Eyes?

比较文本、像素和权重三种Persona透镜，分析VLM模拟用户注视时人物属性的影响。

[阅读原文](https://arxiv.org/abs/2611.25508)

## 内容

arXiv:2611.25508v1 Announce Type: cross
Abstract: Vision-language models have been used to simulate where a user looks on a web page. However, a persona in the prompt reaches the simulated gaze only partly. We measure this reach as the difference in one model's gaze between two MatrAIx personas that differ in a single attribute. We introduce persona lenses, which place the persona between the model and the page: a text lens (a two-step prompt in which the model first writes what the persona would look at), a pixel lens (marks on the region matching the persona's interests) and a weight lens (a dwell reward gated to keep the scanpath natural). Using Qwen3-VL (4B and 32B) and Qwen3.5-9B on generated and live pages, we compare the lenses with one another and with scale, the 32B model with no lens. It has been confirmed that the text lens separates the personas strongly but is not robust to profile changes that should not move gaze. The pixel lens separates the personas less but is unaffected by attributes unrelated to gaze. At 4B and 9B, the weight lens separates the personas on interests held out from training, with no extra step on a new page. The 32B model separates the personas with the base prompt alone. Therefore, the choice of a lens depends on cost and model size.
