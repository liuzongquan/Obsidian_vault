---
title: "Rewriting Without a Rewriter: Distilling Prompt Enhancement into the Text Encoder"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38550"
tags: ["Subtext", "提示蒸馏", "文本编码器"]
---

# Rewriting Without a Rewriter: Distilling Prompt Enhancement into the Text Encoder

把LLM提示改写蒸馏进T2I文本编码器，并加入集合匹配损失，推理型提示上回收约两倍改写收益且部署无额外开销。

[阅读原文](https://arxiv.org/abs/2611.38550)

## 内容

arXiv:2611.38550v1 Announce Type: new
Abstract: Rewriting image prompts with LLMs improves the semantic alignment of text-to-image (T2I) models, especially when the image's content needs to be inferred. However, the extra LLM call is expensive at deployment. We introduce Subtext, which distills the rewriter into the T2I model's text encoder: with the image generator frozen, the encoder is finetuned so that the plain prompt induces the denoising trajectory of the rewritten prompt. Velocity matching, the standard distillation objective in this setting, recovers the rewriter's gain on prompts that only need more detail (elaboration prompts), but struggles to bridge the gap on prompts that require reasoning. We therefore add a set-matching loss that pulls the encoder's padding outputs toward the words the rewriter adds. On SD3.5-Medium, the finetuned encoder matches the rewriter on eight elaboration benchmarks, and on five reasoning benchmarks it recovers twice the share that velocity-only distillation recovers, without additional deployment-time compute. Our encoder is also complementary to rewriting: when deployment-time compute permits an LLM rewrite, feeding it to our encoder outperforms feeding it to the base model. Because only the encoder changes, it transfers without retraining to larger models that share the same base encoder (SD3.5-Large, FLUX.1-schnell), keeping a similar share of the rewriter's reasoning gain. Our recipe outperforms velocity-only and generator-side distillation at the same parameter count, and matches variants with twice the trainable parameters and 1.5x the training compute. The recipe also ports to generators with LLM text encoders: on FLUX.2-klein and Qwen-Image-2.1, it significantly improves both prompt types and again beats velocity-only distillation on reasoning. Gains are measured in-domain and out-of-domain on 14 benchmarks, using a strong validated judge, with significance levels reported.
