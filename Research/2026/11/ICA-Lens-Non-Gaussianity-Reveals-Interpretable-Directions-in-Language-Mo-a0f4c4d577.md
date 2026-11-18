---
title: "ICA Lens: Non-Gaussianity Reveals Interpretable Directions in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11722"
tags: ["ICA Lens", "非高斯性", "可解释方向"]
---

# ICA Lens: Non-Gaussianity Reveals Interpretable Directions in Language Models

发现SAE方向投影分布显著非高斯，据此提出ICA Lens，数分钟完成单层可解释方向发现。

[阅读原文](https://arxiv.org/abs/2606.11722)

## 内容

arXiv:2606.11722v3 Announce Type: replace-cross
Abstract: Finding human-interpretable directions in language-model activations is important for understanding and controlling model behavior. These directions are usually discovered through indirect learning objectives such as sparse reconstruction, but it remains unclear what existing statistical structure distinguishes interpretable directions and whether that structure can be used directly for feature discovery. We find that non-Gaussianity provides such a signature: projection distributions of natural-text residual-stream activations along sparse autoencoder (SAE) decoder directions are substantially more non-Gaussian than those along random directions, with most contexts forming a concentrated background and recurring patterns often occupying one tail. This raises a natural question: if interpretable directions tend to have non-Gaussian projection distributions, can we discover them by searching for non-Gaussian directions directly in activation space, without training another sparse dictionary? To test this hypothesis, we introduce ICA Lens, a practical workflow for efficient discovery, reliable annotation, and faithful evaluation of non-Gaussian directions in LLM residual-stream activations. Across GPT-2 Small, Gemma 2 2B, and Qwen 3.5 9B Base, we find that (1) the recovered non-Gaussian directions capture coherent lexical, syntactic, and semantic patterns under both human and LLM-based evaluation; (2) non-Gaussianity is positively associated with both human-label confidence and automated interpretability; and (3) the resulting coordinates are competitive with SAEs across interpretability, sparse reconstruction, concept prediction, and causal interventions, while fitting in minutes per layer and using 7-43 times less memory. These results show that non-Gaussianity is a direct unsupervised signal for discovering interpretable and useful structure in activations.
