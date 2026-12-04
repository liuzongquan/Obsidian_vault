---
title: "A Blank Image Moves the Refusal Threshold of Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.26174"
tags: ["视觉语言模型", "拒答阈值", "空白图像"]
---

# A Blank Image Moves the Refusal Threshold of Vision-Language Models

发现仅附加空白图像即可在22个模型设置中的17个显著移动拒答阈值，10个更严、7个更松。

[阅读原文](https://arxiv.org/abs/2609.26174)

## 内容

arXiv:2609.26174v3 Announce Type: replace-cross
Abstract: Safety-aligned vision-language models are evaluated mostly on what an input says. We show that an image with no content changes how willing such a model is to refuse. We attach a blank image to harmless and harmful requests from OR-Bench, across open models, and measure each model's refusal threshold with signal detection theory. The blank image alone clearly shifts the threshold in 17 of 22 model settings, making 10 stricter and 7 looser. Stricter models refuse many more harmless requests, and looser models refuse fewer harmful ones. Wherever both request sets change clearly, they move in the same direction. This contradicts the recent conclusion that whether a vision-language model refuses depends primarily on the text query, not the image. An image of any kind pushes a model the same way, whether blank or a photograph, small or large, single or multiple, while text of the same length mostly does not. Inside the models, the image acts on the final decision to refuse or answer. When the image follows the request, the model's states at the request tokens are unchanged and refusal still moves. Blocking later positions from attending to the image tokens removes all or part of the shift in most models tested. In one model, adding the change that the image makes to the model's internal state to a text-only request raises refusals, and removing it lowers them. Text-only safety evaluations miss a zero-effort input that loosens or tightens refusal.
