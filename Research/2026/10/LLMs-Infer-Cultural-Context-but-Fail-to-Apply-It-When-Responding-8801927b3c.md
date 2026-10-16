---
title: "LLMs Infer Cultural Context but Fail to Apply It When Responding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.17688"
tags: ["文化适配", "CAPRI", "本地单位"]
---

# LLMs Infer Cultural Context but Fail to Apply It When Responding

提出CAPRI数据集，发现LLM能推断文化背景但常不据此调整回答，除非显式分步提示。

[阅读原文](https://arxiv.org/abs/2606.17688)

## 内容

arXiv:2606.17688v2 Announce Type: replace
Abstract: Recent work has shown that LLMs overrepresent dominant cultures, particularly Western ones, while marginalizing others. We investigate whether this affects models' ability to generate culturally adapted responses by evaluating their use of local measurement units based on the user's perceived cultural background. We introduce Cultural and Pragmatic Response Inference (CAPRI), a dataset of conversations with varying levels of cultural cues. Experiments with state-of-the-art LLMs show that models can infer cultural background and recall relevant conventions, but often fail to utilize the information to adapt their answers to the relevant cultural conventions, unless explicitly prompted to perform the tasks sequentially. We further evaluate adaptation to the interpretation of time and quantity expressions, two subjective language grounding dimensions that are affected by culture. We find that models increasingly adapt their answers as cultural cues accumulate, but their priors are not culture-neutral, sometimes aligning with the model's country of origin. Overall, CAPRI provides a resource for future research aimed at narrowing the gap between cultural knowledge and culturally adaptive language generation.
