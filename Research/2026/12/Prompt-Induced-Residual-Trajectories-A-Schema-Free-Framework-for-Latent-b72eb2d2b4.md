---
title: "Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01493"
tags: ["PIRT", "残差轨迹", "潜变量发现"]
---

# Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models

提出PIRT测量框架，用LLM生成回答时的残差流几何轨迹提取文本潜变量，并给出识别条件与聚类回归等价性证明。

[阅读原文](https://arxiv.org/abs/2612.01493)

## 内容

arXiv:2612.01493v1 Announce Type: new
Abstract: Quantitative social science, finance, and computational linguistics increasingly rely on Large Language Models (LLMs) to extract latent structural variables from large corpora of unstructured text. Most current pipelines treat the LLM as an automated coder, prompting the model to project texts onto discrete, researcher-authored taxonomies. While useful when categories are known ex ante, this practice represents a substantial underuse of modern Transformer architectures when the empirical goal is discovering latent structure. Forcing an instruction-tuned model to emit discrete labels compresses high-dimensional geometric information at the unembedding bottleneck, imposes exogenous categories, and can conflate underlying structural variation with instruction-following compliance and surface register artifacts. Conversely, static contrastive embeddings yield representations largely shaped by surface nouns, domain vocabulary, and native language. We propose an alternative measurement framework: Prompt-Induced Residual Trajectory (PIRT) measurement. Rather than asking an LLM to classify texts, we give every document the exact same constrained qualification prompt and set aside the generated output tokens as the primary measurement object. Treating the LLM as a standardized computational transducer, we define each document's latent coordinates by the internal geometric trajectory traced in the model's residual stream while generating its response. We establish formal information-theoretic identification conditions, prove asymptotic equivalence for downstream two-way cluster-robust dyadic regressions alongside unsupervised diffusion maps, and illustrate the method across N = 5,672 multilingual parliamentary speeches (16,082,956 dyads).
