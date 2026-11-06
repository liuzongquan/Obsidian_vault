---
title: "Testing Agaram (Tamil model) on Sri Lankan vs. Tamil Nadu Tamil"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-06T01:37:34+08:00"
link: "https://discuss.huggingface.co/t/testing-agaram-tamil-model-on-sri-lankan-vs-tamil-nadu-tamil/191475"
tags: ["Agaram", "泰米尔语"]
---

# Testing Agaram (Tamil model) on Sri Lankan vs. Tamil Nadu Tamil

作者用小样本测试Agaram 2.5B泰米尔语模型，泰米尔纳德变体17/20、斯里兰卡变体12/20。

[阅读原文](https://discuss.huggingface.co/t/testing-agaram-tamil-model-on-sri-lankan-vs-tamil-nadu-tamil/191475)

## 内容

I recently tried **Agaram 2.5B Instruct** from Murai Labs locally through Ollama.

A Tamil-first model caught my attention. I wanted to see how it handles everyday expressions—particularly the differences between Sri Lankan and Tamil Nadu Tamil.

**The experiment**

I put together 20 everyday phrases, each with a Sri Lankan Tamil and a Tamil Nadu Tamil version expressing the same meaning. I asked Agaram to translate all 40 sentences into English.

I used the Q8\_0 GGUF with temperature 0, graded the outputs with a script, and reviewed the grades by hand.

Under that grading:

* **Tamil Nadu Tamil: 17/20**
* **Sri Lankan Tamil: 12/20**

This is a small exploratory test, not a benchmark. Some grading decisions are generous or debatable; I document those in the write-up.

**The specific mistakes were more interesting than the scores**

| Intended meaning | Sri Lankan Tamil | Agaram’s translation |
| --- | --- | --- |
| I need to talk to you. | நான் உங்களோட கதைக்க வேணும். | “I want to tell you a story.” |
| It looks beautiful. | அது வடிவா இருக்கு. | “It looks like it.” |
| Please sit down. | இருங்கோ. | “Iruno.” |

The corresponding Tamil Nadu versions of these examples were translated correctly.

In Sri Lankan Tamil, **கதைக்க** commonly means “to talk,” but the model interpreted it as telling a story in one example. It missed **வடிவா** (“beautiful”) in two examples, and transliterated **இருங்கோ** instead of translating it.

It did understand other Sri Lankan expressions, including **ஏலாது** (“cannot”) and **குசினி** (“kitchen”). It also translated **கதைப்போம்** correctly in another sentence, so the difficulty wasn’t consistent across forms and contexts.

Two questions failed in both dialect versions, which means some errors were shared translation problems rather than dialect-specific ones.

**Try it or help expand it**

I’ve published the full results, setup, and limitations here:

[Experimenting with Agaram: A Tamil-First Language Model](https://sujee.dev/post/agaram-tamil-model/)

The [test script, paired phrases, and results are on GitHub](https://github.com/sujee/ai-playground/tree/main/agaram-tamil-model), so you can reproduce the experiment or contribute examples.

I’d love feedback from Tamil speakers on the phrases and grading, particularly across regional varieties. Has anyone tried similar dialect evaluations for Tamil or other languages? How would you make a small paired test like this more useful?

Thanks to Murai Labs and Ramchand Kumaresan for building and openly releasing Agaram!

[![agaram-dialect-results](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/c/4/c4f8ab371ca68661f7770d7cd1d94c0066b33b23_2_690x398.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/c/4/c4f8ab371ca68661f7770d7cd1d94c0066b33b23.png "agaram-dialect-results")

3 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/testing-agaram-tamil-model-on-sri-lankan-vs-tamil-nadu-tamil/191475)
