---
title: "ConTra: A Training Framework for Effective Contextual Retrieval via Prefix Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34366"
tags: ["ConTra", "上下文检索", "前缀生成"]
---

# ConTra: A Training Framework for Effective Contextual Retrieval via Prefix Generation

提出强化学习框架ConTra为每个文本块生成可复用上下文前缀，2B模型在检索与重排上超过更大基线。

[阅读原文](https://arxiv.org/abs/2611.34366)

## 内容

arXiv:2611.34366v2 Announce Type: replace-cross
Abstract: Modern data management systems organize long documents, such as web pages, encyclopedia articles, and technical manuals, to support information retrieval and downstream applications. To make them searchable at scale, systems split each document into chunks and index them as independent records. Chunking separates passages from the document-level context needed to identify and rank them. Contextual encoders pack this context into chunk vectors, leaving it inaccessible to downstream components. LLM-generated prefixes make context readable to both vector search and reranking, but prompting large models for each chunk incurs high indexing costs, and their prefixes often underperform specialized contextual encoders. We introduce ConTra (Context That Travels), a reinforcement learning framework that trains lightweight language models to generate one concise prefix per chunk during index construction. Its reward combines feedback from frozen embedding and reranking models with factual verification and length control. The stored prefix can be reused across retrieval stages. We also introduce RecoBench (Retrieval in Natural and Perturbed Contexts Benchmark), comprising five real-world collections and three controlled conditions with distracting text. Across ConTEB and RecoBench, ConTra-2B outperforms PPLX-4B, Voyage-4, and a prompted 9B baseline using Anthropic's method overall. On ConTEB, it surpasses the best overall scores of the 9B baseline and PPLX-4B by up to 3.15 points while indexing short documents 7.74x and 2.15x as fast as those baselines, respectively. Post-trained only on ConTEB, ConTra-2B achieves the highest overall reranking score among standalone methods on RecoBench and shows lower sensitivity to random and topically similar distractors. Code, datasets, and trained models are available at https://sstan1.github.io/ConTra-Context-That-Travels/
