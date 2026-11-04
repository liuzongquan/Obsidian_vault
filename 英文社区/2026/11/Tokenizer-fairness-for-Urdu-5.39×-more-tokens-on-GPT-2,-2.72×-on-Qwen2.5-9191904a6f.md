---
title: "Tokenizer fairness for Urdu: 5.39× more tokens on GPT-2, 2.72× on Qwen2.5"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-05T05:42:47+08:00"
link: "https://discuss.huggingface.co/t/tokenizer-fairness-for-urdu-5-39x-more-tokens-on-gpt-2-2-72x-on-qwen2-5/191440"
tags: ["分词器公平性", "乌尔都语", "token膨胀"]
---

# Tokenizer fairness for Urdu: 5.39× more tokens on GPT-2, 2.72× on Qwen2.5

测量乌尔都语与英语的token膨胀：GPT-2为5.39倍、Mistral v0.3为3.73倍、Qwen2.5为2.72倍

[阅读原文](https://discuss.huggingface.co/t/tokenizer-fairness-for-urdu-5-39x-more-tokens-on-gpt-2-2-72x-on-qwen2-5/191440)

## 内容

Hi all — I measured how many tokens Urdu costs compared with English for the same meaning, and wanted to share the numbers and ask for feedback.

I built a small parallel corpus (30 sentence pairs, 17 domains, CC-BY-4.0) and tokenized both sides with three tokenizers:

| Tokenizer | Vocab | English tokens | Urdu tokens | Inflation |
| --- | --- | --- | --- | --- |
| GPT-2 | ~50k | 320 | 1,999 | **5.39×** |
| Mistral v0.3 | ~32k | 359 | 1,554 | **3.73×** |
| Qwen2.5 | ~151k | 318 | 1,002 | **2.72×** |

Per character it’s starker: English gets ~5.35 characters per token on GPT-2, Urdu gets ~1.34.

What surprised me is that vocabulary size isn’t the whole story — GPT-2 has a *larger* vocabulary than Mistral (50k vs 32k) and does worse. What the tokenizer was trained on seems to matter at least as much.

* Space (runs in-browser, shows the actual subword split): [[link](https://huggingface.co/spaces/abdulrauf5121/urdu-token-fairness)]
* Corpus: [[link](https://huggingface.co/datasets/abdulrauf5121/urdu-english-parallel)]

Two caveats I want to be upfront about: 30 sentences is a pilot, not a precise multiplier, and the corpus is formal register only — no conversational or Roman Urdu.

Has anyone measured this for other South Asian languages? I’d like to extend the corpus to Pashto, Sindhi and Shahmukhi Punjabi.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/tokenizer-fairness-for-urdu-5-39x-more-tokens-on-gpt-2-2-72x-on-qwen2-5/191440)
