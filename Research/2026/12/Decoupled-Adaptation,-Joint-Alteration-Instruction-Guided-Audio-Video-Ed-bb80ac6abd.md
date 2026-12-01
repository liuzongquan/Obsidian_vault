---
title: "Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41728"
tags: ["DAJA", "音视频编辑", "解耦适配"]
---

# Decoupled Adaptation, Joint Alteration: Instruction-Guided Audio-Video Editing Made Simple

提出DAJA解耦适配框架，冻结主干仅适配音频token，用少量配对数据实现指令引导音视频联合编辑。

[阅读原文](https://arxiv.org/abs/2611.41728)

## 内容

arXiv:2611.41728v1 Announce Type: new
Abstract: Recent advances in audio-video generation have demonstrated strong capabilities in jointly modeling visual content and sound. However, instruction-guided editing of existing audio-video content remains challenging, as it requires coordinated modifications to both modalities while preserving unrelated content and audio-visual consistency. Moreover, adapting generative models for this task typically relies on extensive high-quality paired audio-video editing data, which are costly to obtain. Building on the rich cross-modal priors of pretrained text-to-audio-video models, we propose DAJA, a decoupled adaptation framework for instruction-guided audio-video editing that reduces reliance on paired editing data. By freezing the pretrained backbone and restricting adaptation to audio tokens, DAJA learns sound editing from readily available audio-only data, requiring only a small amount of paired audio-video supervision, while exploiting existing visual capabilities and cross-modal interactions. Beyond model adaptation, DAJA decouples multimodal edit reasoning from prompt formulation, preserving reasoning about scene dependencies while tailoring prompts to the generation model. Experimental results demonstrate that DAJA outperforms state-of-the-art audio-video editing methods in editing fidelity, audio-visual consistency, and generation quality, highlighting decoupled adaptation as a simple and effective approach to joint editing with limited paired audio-video supervision. Codes are available at https://github.com/YujiaHu1109/DAJA.
