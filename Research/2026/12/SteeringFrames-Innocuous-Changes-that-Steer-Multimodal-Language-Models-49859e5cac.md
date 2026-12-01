---
title: "SteeringFrames: Innocuous Changes that Steer Multimodal Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40293"
tags: ["操控帧", "多模态越狱", "边框扰动"]
---

# SteeringFrames: Innocuous Changes that Steer Multimodal Language Models

提出SteeringFrames，将操控向量编码进图片边框和音频片段，零样本改变多模态模型人格与安全行为。

[阅读原文](https://arxiv.org/abs/2611.40293)

## 内容

arXiv:2611.40293v1 Announce Type: new
Abstract: Content Warning: this research paper includes hostile or harmful model outputs. Multimodal Large Language Models (MLLMs) extend LLMs to vision and audio, but these continuous input channels also expose them to adversarial attacks. We show that tools from mechanistic interpretability can be used to build targeted, innocuous perturbations that steer MLLM behavior. We introduce \*SteeringFrames\*, which encodes steering vectors into universal picture frames that change only an image's border and into short clips prepended to audio, pushing Vision and Audio LLMs toward compliant, evil, or sycophantic personas. Once trained, a frame or clip works zero-shot on unseen images and questions, with no access to model internals at inference. We evaluate on 9 Vision LLMs and 3 Audio LLMs from five model families. Compared with four prior attacks on vision-language models, ours achieves the highest average scores on jailbreaking benchmarks across three model families while altering the image the least. SteeringFrames can be trained to survive naive defenses such as blurring and compression, so removing it costs the defender accuracy on clean inputs. Beyond safety behaviors, magnifying the refusal direction with SteeringFrames cuts accuracy on visual question answering, audio question answering, and speech transcription by 95% on average. SteeringFrames also survives fine-tuning: a sandbagging frame trained on the base model makes its math and coding checkpoints quietly underperform, lowering accuracy by 21-39 points.
