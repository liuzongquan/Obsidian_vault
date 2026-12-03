---
title: "Tool Calling is Linearly Readable and Steerable in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07990"
tags: ["工具选择", "线性可读", "激活引导"]
---

# Tool Calling is Linearly Readable and Steerable in Language Models

用隐藏状态构造工具向量，可在生成前读出并引导工具选择，工具误选预测AUROC达0.74至0.79。

[阅读原文](https://arxiv.org/abs/2605.07990)

## 内容

arXiv:2605.07990v4 Announce Type: replace-cross
Abstract: Language-model agents can take real actions by calling tools, so choosing the wrong tool can cause errors that are difficult to undo. Most evaluations only observe the tool choice after the model generates a call. We read this choice from the model before generation, and we steer it. For each tool, we average the model's hidden states from a few example requests to obtain a tool vector. Comparing a new request with these tool vectors predicts which tool it needs. The difference between two tool vectors gives a steering direction that can move the model toward a chosen tool without retraining. Across eight instruction-tuned models from 4B to 27B parameters, steering changes the generated call to a chosen target tool in 56-78% of held-out tool pairs, depending on the model. We also observe steering on real APIs from $\tau$-bench and ToolBench, though less reliably. At the final layer, steering could work simply by raising the score of the target tool name. To test this, we compare the steering direction with a direction that only raises that score, layer by layer. In the middle layers, on the three models we examine in depth, the steering direction switches more calls than the score-raising direction. So the tool vectors capture part of the tool choice before the final layer. The same tool vectors also help identify likely tool-selection errors before generation. Calls are more likely to be wrong when a request is similarly close to two tool vectors. Across three models on BFCL, this signal achieves an AUROC of 0.74-0.79. Together, these results suggest that the model's hidden state provides a way to read, steer, and check tool choice before a call is made.
