---
title: "Mitigating Video Hallucinations via Attention-Guided Representation Perturbation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19728"
tags: ["ARP-CD", "视频幻觉", "对比解码"]
---

# Mitigating Video Hallucinations via Attention-Guided Representation Perturbation

提出免训练框架ARP-CD，用答案位置的视觉注意力引导表征扰动构造对比负样本，在4个视频LLM与4个基准上减少幻觉。

[阅读原文](https://arxiv.org/abs/2610.19728)

## 内容

arXiv:2610.19728v1 Announce Type: cross
Abstract: Video large language models (Video LLMs) often generate responses unsupported by the input video. Contrastive decoding (CD) can mitigate these hallucinations, but its effectiveness depends on how the negative branch weakens visual evidence. Existing methods rely on predefined perturbations or masking guided by question reconstruction, offering limited control over the model's visual reliance during answer generation. We introduce Attention-guided Representation Perturbation for Contrastive Decoding (ARP-CD), a training-free framework for constructing contrastive negatives directly in representation space. ARP-CD uses the attention mass assigned to visual tokens at the answer-prediction position to guide bounded gradient updates of the language model's input visual hidden states. These updates reduce visual attention and produce a negative input, whose predictions are contrasted with those of the original branch throughout generation. Experiments across four Video LLMs and four benchmarks show that ARP-CD outperforms representative training-free baselines in most model--benchmark settings, reducing hallucinations while improving general video understanding. Further analyses show that attention-guided perturbation directions improve negative quality and that the resulting negatives provide effective contrastive references for correcting the original predictions.
