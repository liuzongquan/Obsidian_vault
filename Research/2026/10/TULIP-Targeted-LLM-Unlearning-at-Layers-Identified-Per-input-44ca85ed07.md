---
title: "TULIP: Targeted LLM Unlearning at Layers Identified Per-input"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34591"
tags: ["TULIP", "机器遗忘", "逐输入定位"]
---

# TULIP: Targeted LLM Unlearning at Layers Identified Per-input

提出逐输入定位层的TULIP遗忘方法，用logit lens定位形成-读出边界，在TOFU、PISTOL与WMDP上优于输出级与表示级基线。

[阅读原文](https://arxiv.org/abs/2609.34591)

## 内容

arXiv:2609.34591v2 Announce Type: replace
Abstract: Representation-level unlearning modifies the intermediate hidden states of LLMs. Although knowledge is distributed across layers, existing methods operate at a single fixed layer for the entire forget set. We ask whether such a fixed layer is sufficient for unlearning. To answer this, we design a hijacking experiment that grafts hidden states of the target model into an oracle model. The oracle cannot produce the forget answer on its own, yet it produces the answer from the grafted state. This indicates the answer is already formed at an intermediate layer and read out afterward. Moreover, the layer where formation ends varies widely across inputs. Motivated by these findings, we propose Targeted Unlearning at Layers Identified Per-input (TULIP). For each input, TULIP uses the logit lens to locate the formation-readout boundary and removes the hidden state's alignment with the forget answer's unembedding vector at that layer. TULIP outperforms output- and representation-level baselines on TOFU, PISTOL, and WMDP across Llama, Qwen, and Zephyr models. It also remains robust to paraphrase and quantization attacks. Beyond standalone use, its per-input layer selection serves as a plug-and-play component that further improves existing methods.
