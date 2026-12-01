---
title: "Draw and Tell: Teaching Text-to-Image Diffusion Models to Describe What They Draw"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38889"
tags: ["Draw-and-Tell", "文生图", "描述生成"]
---

# Draw and Tell: Teaching Text-to-Image Diffusion Models to Describe What They Draw

让预训练T2I模型同时生成图像与描述，仅用约17 GH200小时微调，GenEval在SD3.5与FLUX上分别升至74.3与79.0。

[阅读原文](https://arxiv.org/abs/2611.38889)

## 内容

arXiv:2611.38889v1 Announce Type: new
Abstract: Text-to-image (T2I) diffusion models read text and generate images, but they never write. We present Draw-and-Tell, which makes a pre-trained T2I model also write what it draws. Alongside the image, the model co-generates a description of it as a stream of text-encoder states, denoised by the same rectified flow, and a one-layer language-model read-out turns the stream into words. The backbone is adapted with LoRA, and text-only MLPs give the description capacity of its own. The description works like a representation-alignment target that the backbone must write rather than only match: during training it shapes the weights the image is drawn with, and the image itself never reads it. With minimal resources, 13M text tokens and about 17 GH200 GPU-hours, the model can be made to write: on SD3.5 Medium and FLUX.2 [klein], its descriptions of held-out prompts are read back at a perplexity of 46 and 26. And it draws better: GenEval rises from 68.4 to 74.3 on SD3.5 and from 76.3 to 79.0 on FLUX.2 [klein], above a matched image-only fine-tuning control (73.4 and 77.2), and the gain comes from writing, not from aligning to or training on the descriptions. Blind MLLM judges prefer its images to the control's for fine detail (56% and 60% of decided pairs), and a user study confirms this. The judges also find that, on short, ambiguous prompts, it commits to a meaningful reading of the prompt. With the description switched off, the network keeps the original architecture and inference cost, with fine-tuned weights.
