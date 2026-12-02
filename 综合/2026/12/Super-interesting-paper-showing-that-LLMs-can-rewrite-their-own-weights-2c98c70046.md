---
title: "Super interesting paper showing that LLMs can rewrite their own weights.\n\n(bookmark it)\n\nYou might h..."
source: "elvis(@omarsar0)"
category: "综合"
score: 84
published: "2026-12-02T06:01:06+08:00"
link: "https://x.com/omarsar0/status/2127885729447706962"
tags: ["自改写权重", "27B", "arXiv"]
---

# Super interesting paper showing that LLMs can rewrite their own weights.

(bookmark it)

You might h...

论文显示 27B 模型可在无梯度下改写自身权重，在 490 道未见题上提升 6.6 分。

[阅读原文](https://x.com/omarsar0/status/2127885729447706962)

## 内容

Super interesting paper showing that LLMs can rewrite their own weights.  
  
(bookmark it)  
  
You might have heard of weight-space programming, where a frontier model can edit the weights of a much smaller one.  
  
In this work, the LLM edits itself. They call it self-rewriting.  
  
This is promising, as I feel like this way of learning is more natural for continual learning or RSI loops. But that remains to be tested.  
  
They show that a 27B language model edited its own weights and became 6.6 points more accurate on 490 problems it had never seen.  
  
The model gets its weights, graded answers, and the ability to run itself. It finds the cause of a failure and edits the weights behind it, with no gradients and no training run.  
  
It submits an edit only when its own tests support it. Over its first eight sessions, accuracy only went up. The gain stays in the weights, so it adds no cost per answer, and the setup needs one GPU for a few hours.  
  
It also repaired a damaged copy of itself. Working only from text math problems, it found the corrupted matrix and rewrote it, lifting six image benchmarks from 7% to 70% without reading the undamaged weights.  
  
The ability depends on scale. The 2B model made no edits, and the 4B and 9B models broke themselves. The 27B model compared its hidden states on answers that finished against answers that ran out of tokens, then weakened the direction that separated them.  
  
[arxiv.org/abs/2611.21885](https://arxiv.org/abs/2611.21885)  
  
Chat with Paper: [academy.dair.ai/papers/languag…](https://academy.dair.ai/papers/language-models-can-rewrite-their-own-weights-2611.21885)

![Tweet Image](https://pbs.twimg.com/media/HYfEy2HbIAAbe4u.png)

💬34🔄24❤️111👀9076📊63
