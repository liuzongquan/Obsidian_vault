---
title: "Tracking Representations in LLM Reasoning Traces for Iterated Games"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23403"
tags: ["CoT推理", "机制可解释", "迭代博弈"]
---

# Tracking Representations in LLM Reasoning Traces for Iterated Games

用机制可解释性方法追踪LLM在迭代博弈中的内部信念表示，发现过早错误承诺后难以恢复。

[阅读原文](https://arxiv.org/abs/2611.23403)

## 内容

arXiv:2611.23403v1 Announce Type: cross
Abstract: Large language model (LLM) agents achieve state-of-the-art performance across domains through chain-of-thought (CoT) reasoning. Despite their ubiquitous use, little is understood about the relationship between the externalized trace and the model's actual computation. We address this by investigating how LLM agents make decisions in iterative games with incomplete information. Using a series of mechanistic interpretability techniques, we find that the model forms and iteratively revises an internal representation of the game throughout the CoT. Once the model prematurely commits to an incorrect belief, it rarely recovers. This failure is manifested in both the literal trace and the layer activations. Ultimately, as multi-agent systems are more prevalent, our work opens the door to a more focused diagnosis of their strategic reasoning errors. For illustrative purposes, we offer an interactive visualizer of our methodology on selected sample traces at https://interp-self.github.io/gametrace/
