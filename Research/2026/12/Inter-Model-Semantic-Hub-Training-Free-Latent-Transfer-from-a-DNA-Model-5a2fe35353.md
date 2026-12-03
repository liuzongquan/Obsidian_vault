---
title: "Inter-Model Semantic Hub: Training-Free Latent Transfer from a DNA Model into Frozen Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05401"
tags: ["DNA模型", "潜空间迁移", "语义枢纽"]
---

# Inter-Model Semantic Hub: Training-Free Latent Transfer from a DNA Model into Frozen Language Models

用闭式线性映射把DNA模型潜表示写入冻结语言模型，五选一基因问答准确率从20%升至37-46%。

[阅读原文](https://arxiv.org/abs/2611.05401)

## 内容

arXiv:2611.05401v2 Announce Type: replace-cross
Abstract: The semantic hub hypothesis holds that a language model shares one internal representation across languages and modalities; the Platonic representation hypothesis, that the representations of different models converge. We extend them: latent-level information can be transferred into a language model's hub from another model of another modality, with neither model trained. We test this between a DNA model and language models that have only read text. A single linear map, fitted in closed form, carries the DNA model's latent representation of a gene into the language model's own latent representation of that gene's name and description; written into the language model's hidden states, it lets the model answer questions about genes it sees only as DNA. In a single pre-registered test on four language models, accuracy on five-option questions about held-out genes rises from chance (20%) to 37-46%, while shuffled DNA and every other control stay at chance, and the transfer is comparable to a trained connector. A second map of the same kind, fitted on text alone, carries the transferred information on from one language model to another at a cost below 1%. What crosses over is the gene's identity, after which the language model answers from what it already knows; the models cannot read the same DNA as text. Exploratory checks show that the transfer follows the DNA string rather than the protein, reaches yeast, plant and bacterial genes with no human relative, and across modalities needs more than the rotation that suffices between two language models.
