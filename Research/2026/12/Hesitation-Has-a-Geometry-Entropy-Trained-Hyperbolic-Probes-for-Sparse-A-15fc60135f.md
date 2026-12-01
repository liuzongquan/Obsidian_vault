---
title: "Hesitation Has a Geometry: Entropy-Trained Hyperbolic Probes for Sparse Activation Steering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02391"
tags: ["HEST", "双曲空间", "激活引导"]
---

# Hesitation Has a Geometry: Entropy-Trained Hyperbolic Probes for Sparse Activation Steering

提出HEST双曲熵引导，仅在下一token熵高处沿测地线微调隐状态，MATH-500与GSM8K六个设置均提升最高1.1点。

[阅读原文](https://arxiv.org/abs/2610.02391)

## 内容

arXiv:2610.02391v2 Announce Type: replace-cross
Abstract: When a large language model solves a mathematical problem, its reasoning is largely hierarchical, and the solution often branches at a few tokens where the next-token entropy is high. Such tree-like structure embeds in hyperbolic space with far lower distortion than in Euclidean space. Activation steering, however, usually edits the hidden states of a pretrained model by adding one fixed Euclidean vector at every token, even though most tokens of a solution are already determined by the context. We propose Hyperbolic Entropy Steering (HEST), which embeds the hidden states in the Poincar\'e ball with a lightweight probe whose only label is the model's own next-token entropy. Where this entropy exceeds a threshold, HEST moves the embedded state along the geodesic of steepest descent of a readout of the probe and maps the change back to the hidden state. For the Busemann readout of a learned ideal point, we prove that a step of fixed length lowers it by the same amount at every state. On three instruction-tuned models from the Qwen2.5-Math and Llama-3.1 families, with the step length selected on held-out training problems, HEST with the Busemann readout improves the accuracy of greedy decoding on MATH-500 and GSM8K in all six settings, by up to 1.1 points, while steering a median of only 0.8 to 3.0% of the tokens of a solution, whereas a contrastive steering vector added at every token lowers accuracy. The gains are largest on problems where the model hesitates often, and accuracy on the remaining problems is almost unchanged.
