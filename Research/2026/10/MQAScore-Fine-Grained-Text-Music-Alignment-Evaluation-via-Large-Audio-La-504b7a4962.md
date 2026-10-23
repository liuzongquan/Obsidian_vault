---
title: "MQAScore: Fine-Grained Text-Music Alignment Evaluation via Large Audio Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31083"
tags: ["MQAScore", "文生音乐", "对齐评估"]
---

# MQAScore: Fine-Grained Text-Music Alignment Evaluation via Large Audio Language Model

提出按流派、乐器、情绪等五个维度逐概念打分的文生音乐对齐评估MQAScore，并给出敏感性-不变性比值衡量评估器可靠性。

[阅读原文](https://arxiv.org/abs/2610.31083)

## 内容

arXiv:2610.31083v1 Announce Type: cross
Abstract: Text-to-music alignment is commonly evaluated by the global similarity between text and audio embeddings, which collapses all described attributes into a single score and obscures which ones are missing. We instead introduce MQAScore, which verifies each atomic musical concept along five clip-level dimensions (genre, instrument, mood/theme, vocal, and usage) by the probability that a large audio language model (LALM) answers affirmatively to a binary question. To assess evaluator reliability, we construct verification labels from presence/absence annotations and LLM-guided concept substitutions, and propose the Sensitivity-Invariance Ratio, which measures how selectively an evaluator responds to meaning-changing substitutions. Experiments show that concept-level scoring improves both question-answering and similarity-based evaluators, and MQAScore can be a more reliable and interpretable fine-grained complement to global similarity for evaluating text-to-music alignment.
