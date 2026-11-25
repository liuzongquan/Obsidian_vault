---
title: "Attention Alignment Between Humans and Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17410"
tags: ["VLM注意力", "LSTM解码器", "人类注视对齐"]
---

# Attention Alignment Between Humans and Vision-Language Models

用2×2设计训练四个VLM比较注意力与人类注视对齐，解码器架构解释的方差约为编码器的5倍。

[阅读原文](https://arxiv.org/abs/2606.17410)

## 内容

arXiv:2606.17410v2 Announce Type: replace
Abstract: Visual perception depends on top-down goals and bottom-up sensory mechanisms. Vision-language models (VLMs) implement both, allowing us to treat each component as a separable hypothesis about what drives where we look. Following that logic, we trained four VLMs, crossing CNN and ViT encoders with LSTM and Transformer decoders in a 2$\times$2 factorial design. Our four models shared a training distribution, a vocabulary, a supervision signal, and every hyperparameter; only the encoder and decoder families differed. We extracted each model's attention weights on 200 images, for two separate tasks (social captioning and general description), and compared those weights to fixations from 49 participants performing the same tasks. We found that both decoder and encoder architecture shaped alignment, but decoder choice dominated. LSTM decoders reached 81-89% of the human upperbound and Transformer decoders 47-74%, with decoder architecture explaining nearly five times more variance in alignment than encoder architecture ($\eta^2 = 0.43$ vs. $0.09$). Despite their alignment advantage, LSTM-decoder attention maps were spatially diffuse and minimally task-differentiated; Transformer decoders, in contrast, were weaker in alignment yet showed sharper spatial concentration and stronger task differentiation. Attention weights also predicted fMRI signals from the Natural Scenes Dataset. Somewhat surprisingly, attention weights predicted early visual, ventral, and lateral cortex better than parietal cortex, a region often associated with the control of attention. And, unlike behavioral results in which decoder choice was most influential, encoder type contributed most to neural alignment, with the CNN driving the effect across decoder types. This dissociation suggests bottom-up and top-down VLM components make separable contributions to behavioral and neural attention alignment.
