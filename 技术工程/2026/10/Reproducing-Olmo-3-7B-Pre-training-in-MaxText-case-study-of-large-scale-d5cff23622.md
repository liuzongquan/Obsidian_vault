---
title: "Reproducing Olmo 3 7B Pre-training in MaxText: case study of large scale training on TPUs"
source: "Google Developers Blog"
category: "技术工程"
score: 82
published: ""
link: "https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/"
tags: ["Olmo 3 7B", "MaxText", "TPU训练"]
---

# Reproducing Olmo 3 7B Pre-training in MaxText: case study of large scale training on TPUs

MaxText团队在Cloud TPU上用JAX复现Ai2 Olmo 3 7B训练，MFU达57.4%并借此发现静默数据加载记忆化bug。

[阅读原文](https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/)

## 内容

The MaxText team successfully reproduced Ai2’s Olmo 3 7B language model from scratch on Google Cloud TPUs using JAX/XLA, precisely matching the original PyTorch-on-GPU reference across pre-training and mid-training stages on all held-out evaluations. The implementation achieved up to 57.4% Model Flops Utilization (MFU) and demonstrated robust infrastructure portability by surviving mid-run cluster resizes and cross-generation TPU shifts without requiring recipe alterations. Crucially, the exercise proved the necessity of comprehensive held-out validation by catching a silent data-loader memorization bug that artificially depressed training loss and would have otherwise faked a performance win.
