---
title: "OmniVCus: Feedforward Subject-driven Video Customization with Multimodal Control Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.23361"
tags: ["OmniVCus", "视频定制", "多主体"]
---

# OmniVCus: Feedforward Subject-driven Video Customization with Multimodal Control Conditions

提出数据构建流程VideoCus-Factory与扩散Transformer框架OmniVCus，实现多主体、可控的视频定制生成。

[阅读原文](https://arxiv.org/abs/2506.23361)

## 内容

arXiv:2506.23361v4 Announce Type: replace
Abstract: Existing feedforward subject-driven video customization methods mainly study single-subject scenarios due to the difficulty of constructing multi-subject training data pairs. Another challenging problem that how to use the signals such as depth, mask, camera, and text prompts to control and edit the subject in the customized video is still less explored. In this paper, we first propose a data construction pipeline, VideoCus-Factory, to produce training data pairs for multi-subject customization from raw videos without labels and control signals such as depth-to-video and mask-to-video pairs. Based on our constructed data, we develop an Image-Video Transfer Mixed (IVTM) training with image editing data to enable instructive editing for the subject in the customized video. Then we propose a diffusion Transformer framework, OmniVCus, with two embedding mechanisms, Lottery Embedding (LE) and Temporally Aligned Embedding (TAE). LE enables inference with more subjects by using the training subjects to activate more frame embeddings. TAE encourages the generation process to extract guidance from temporally aligned control signals by assigning the same frame embeddings to the control and noise tokens. Experiments demonstrate that our method significantly surpasses state-of-the-art methods in both quantitative and qualitative evaluations. Video demos are at our project page: https://caiyuanhao1998.github.io/project/OmniVCus/. Our code, models, data are released at https://github.com/caiyuanhao1998/Open-OmniVCus . An online Gradio demo is publicly available on HuggingFace at https://huggingface.co/spaces/CaiYuanhao/OmniVCus
