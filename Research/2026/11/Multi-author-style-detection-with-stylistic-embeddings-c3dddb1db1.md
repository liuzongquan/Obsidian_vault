---
title: "Multi-author style detection with stylistic embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24184"
tags: ["多作者风格检测", "Mistral-7B", "DeBERTa"]
---

# Multi-author style detection with stylistic embeddings

研究多作者写作风格变化检测，微调Mistral-7B嵌入并与DeBERTa结合，在PAN-25场景中利用两者互补性提升检测。

[阅读原文](https://arxiv.org/abs/2610.24184)

## 内容

arXiv:2610.24184v2 Announce Type: replace
Abstract: We investigate the use of Large Language Models (LLMs) in multi-author style change detection. Using off-the-shelf LLMs or supervised fine-tuning solely within the target domain fails to yield effective features; for this reason, we propose cross-domain transfer learning with LLM-based embeddings fine-tuned for authorship verification. We fine-tune Mistral-7B embedding model and compare it with DeBERTa, used in the state-of-the-art (SOTA) systems in PAN-25 multi-author writing style analysis challenge. Results show that DeBERTa and Mistral excel in different user-generated text scenarios. We exploit this diversity by combining both embeddings, leading to more effective style change detection.
