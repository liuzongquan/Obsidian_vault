---
title: "Training against CoT-like surfaces may be similar to training against CoT"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 68
published: "2026-11-17T00:51:45+08:00"
link: "https://www.lesswrong.com/posts/rD7E7YL9EhfMhu5Ht/training-against-cot-like-surfaces-may-be-similar-to"
tags: ["CoT监督", "推理痕迹", "Apollo Research"]
---

# Training against CoT-like surfaces may be similar to training against CoT

Apollo Research成员提出对代码注释等类CoT表层做训练约束，效果可能等同于直接训练对抗CoT。

[阅读原文](https://www.lesswrong.com/posts/rD7E7YL9EhfMhu5Ht/training-against-cot-like-surfaces-may-be-similar-to)

## 内容

*This post reflects my personal opinion and not necessarily that of other members of Apollo Research.*

It seems plausible to me that models don’t really distinguish between “CoT” and “things that are similar to CoT, i.e. in the same style”. [In other words, the LLM doesn't have separate features for 'tagged as reasoning' and 'sounds like reasoning'](https://www.lesswrong.com/posts/d8xDGzCEYE639qqEv/a-mechanistic-explanation-of-prompt-injection-and-why-you?utm_source=chatgpt.com#:~:text=in%20other%20words%2C%20the%20llm%20doesn%27t%20have%20separate%20features%20for%20%27tagged%20as%20reasoning%27%20and%20%27sounds%20like%20reasoning%27.).

For example, imagine a model that reasoned 90% in CoT (i.e., between <think> … </think> tags) and 10% [in code comments](https://arxiv.org/html/2602.05523v1?utm_source=chatgpt.com#:~:text=But%20wait%2C%20that%E2%80%99s%20too%20small), and in both outputs reasoned in clipped sentences (for example, “need complete task” instead of “I need to complete the task”). It seems plausible to me that the model wouldn’t really distinguish between the CoT and the code comments, such that training against the code comments would have similar effects to training against the CoT.

My toy conceptual model is something like:

* The model has three regions of its brain: one for CoT, one for tool calls, and one for final outputs.
* The code comments might be generated in the “CoT region”
* When you apply training pressure to the code comments, this is applying training pressure to the “CoT region”
* Therefore, you might be “training against CoT”

(This applies to more than just code comments.)

**Prior work:** [Output Supervision Can Obfuscate the Chain of Thought](https://arxiv.org/abs/2511.11584) makes a very similar argument and provides empirical support.

*Thanks to several people at Apollo for their feedback.*

  
  
[Discuss](https://www.lesswrong.com/posts/rD7E7YL9EhfMhu5Ht/training-against-cot-like-surfaces-may-be-similar-to#comments)
