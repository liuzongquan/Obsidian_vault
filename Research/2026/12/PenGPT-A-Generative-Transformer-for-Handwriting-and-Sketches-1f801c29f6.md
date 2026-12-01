---
title: "PenGPT: A Generative Transformer for Handwriting and Sketches"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38036"
tags: ["PenGPT", "笔迹生成", "草图生成"]
---

# PenGPT: A Generative Transformer for Handwriting and Sketches

PenGPT用网格游走BPE切分的仅解码器模型生成手写笔迹，5M参数可多风格书写，54M变体支持文本到草图。

[阅读原文](https://arxiv.org/abs/2611.38036)

## 内容

arXiv:2611.38036v1 Announce Type: cross
Abstract: Generative models of text and images have become remarkably capable, but pen strokes, the sequences of pen positions behind handwriting and drawing, have received far less attention. Can one small transformer learn to hold a pen? We introduce PenGPT, a decoder-only model that emits strokes one token at a time, with a simple tokenizer: a walk on a grid, merged by byte-pair encoding. A small 5M-parameter model writes realistic cursive and print in many styles and takes up the style of unseen writers. A larger variant (54M parameters) draws sketches from text. We merge ten public sketch datasets and filter for quality in order to obtain nearly 500k diverse, high-quality line sketches to train on. We ablate each part of the recipe and compare both models against recurrent networks in the style of Graves and of sketch-rnn. Our results show that the gains come mostly from data and training setup: more data, augmentation, and training on several words at once matter most. A BPE vocabulary sixty times larger, from ScribeTokens, does not help. A simple GPT-style architecture trained on large amounts of high quality data gives the best results.
