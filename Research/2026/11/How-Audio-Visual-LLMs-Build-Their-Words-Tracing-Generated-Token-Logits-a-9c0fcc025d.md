---
title: "How Audio-Visual LLMs Build Their Words: Tracing Generated-Token Logits across Modalities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37569"
tags: ["MALT", "AVLLM", "logit归因"]
---

# How Audio-Visual LLMs Build Their Words: Tracing Generated-Token Logits across Modalities

提出MALT多模态归因框架，按视频、音频、提示和已生成文本分解AVLLM生成token的logits。

[阅读原文](https://arxiv.org/abs/2611.37569)

## 内容

arXiv:2611.37569v1 Announce Type: new
Abstract: Audio-visual large language models (AVLLMs) jointly process video, audio, and text to describe multimodal scenes, yet how each source contributes to individual generated tokens remains underexplored. We introduce MALT (Multimodal Attribution via Logit Tracing), to the best of our knowledge the first framework for source-resolved decomposition of generated-token logits in AVLLMs. Conditioning on the observed forward pass, MALT traces each logit backward through the decoder and assigns signed contributions to the positions from which attention reads values. Grouping these contributions by source (video, audio, prompt, or previously generated text) and adding explicit non-source terms reconstructs the logit exactly. Across nine AVLLMs, video positions dominate aggregate contributions, while audio positions contribute relatively more to words describing sound events than to words naming their sources. When audio and video depict different events, words describing the heard event receive larger contributions from audio than from video positions in most models. Modality ablations largely agree with these attributions while revealing compensatory shifts across sources. Code will be released.
