---
title: "Tiny causal-attention LM from scratch in NumPy: manual backprop on CPU"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-12-06T12:44:03+08:00"
link: "https://discuss.huggingface.co/t/tiny-causal-attention-lm-from-scratch-in-numpy-manual-backprop-on-cpu/193206"
tags: ["NumPy", "因果注意力", "手写反向传播"]
---

# Tiny causal-attention LM from scratch in NumPy: manual backprop on CPU

用NumPy从零实现字符级因果注意力语言模型并手写反向传播，CPU训练150步loss从3.367降到3.177。

[阅读原文](https://discuss.huggingface.co/t/tiny-causal-attention-lm-from-scratch-in-numpy-manual-backprop-on-cpu/193206)

## 内容

I put together a runnable, character-level next-token language model to make the mechanics of causal attention inspectable. It is built with NumPy and trained from random initialization, with no pretrained weights, API, GPU, or external dataset.

The notebook covers character tokenization, shifted next-token targets, a single-head causal attention mask, cross-entropy, manual gradients through attention and the embedding lookup, SGD, and autoregressive sampling. On Kaggle CPU, the complete run takes about 21 seconds.

The initial batch loss is 3.367 and the final batch loss after 150 steps is 3.177. That is an in-sample training result, not a generalization benchmark. The corpus is just 157 characters, generated text is rough, and this minimal model omits positional embeddings and feed-forward blocks. It is an educational attention LM, not ChatGPT or a practical chatbot.

Runnable notebook (Apache 2.0): [Tiny GPT-Style LM from Scratch (NumPy) | Kaggle](https://www.kaggle.com/code/jaspindersingh83/tiny-gpt-style-lm-from-scratch-numpy)

I would welcome feedback on the manual backward pass and on the best next teaching step: positional embeddings, a validation split, or a larger corpus.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/tiny-causal-attention-lm-from-scratch-in-numpy-manual-backprop-on-cpu/193206)
