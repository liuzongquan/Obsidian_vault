---
title: "Interpreting DeepStack-Style Vision-Language Models: Do Input or Deeper-Layer Visual Tokens Drive Answers?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25713"
tags: ["DeepStack", "视觉token", "可解释性"]
---

# Interpreting DeepStack-Style Vision-Language Models: Do Input or Deeper-Layer Visual Tokens Drive Answers?

通过错配主入口与深层视觉token，揭示不同VLM对视觉信息的依赖分工，并据此削减49%传输字节。

[阅读原文](https://arxiv.org/abs/2611.25713)

## 内容

arXiv:2611.25713v2 Announce Type: replace
Abstract: DeepStack-style vision-language models inject visual tokens at the language-model input (main entry) and deeper decoder layers (later entries), yet same-image visual question-answering accuracy cannot reveal how trained models divide work between them. We therefore feed main and later mismatched versions of one image, differing in an object's attribute (e.g., color), visual quality (undegraded versus desaturated, blurred, or downsampled), or both. Under a single-object color conflict on photographs, original DeepStack follows the later entries, whereas Qwen3-VL-8B and 32B follow main. When main receives a desaturated synthetic image while later keeps an undegraded recolored object, later shifts the log-probability margin between the two colors more strongly than with undegraded main across all four tested models (including Granite Vision). Whether later can also recover lost accuracy, however, depends sharply on the model: when blur at both entries costs both Qwen models 50 percentage points on a synthetic visual task, keeping later undegraded recovers 48 points in Qwen3-VL-32B but only 8 in Qwen3-VL-8B. Unlike conflict dominance, these recovery patterns identify which entry each model can zero out with little GQA attribute loss. Although DeepStack follows later under conflict, either entry suffices on GQA attributes (at most 3.45 points lost when zeroed), letting split inference (transmitting compressed visual features) send only main at higher precision and cut bytes by 49% at comparable accuracy versus compressing all entries. Thus, an entry's role cannot be inferred from the architecture or same-image accuracy, and must be diagnosed per checkpoint before pruning or compressing features.
