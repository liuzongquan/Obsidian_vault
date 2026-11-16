---
title: "Recommend reading following up on the idea of weight-space programming. Bigger models (Opus 5.5) ten..."
source: "elvis(@omarsar0)"
category: "综合"
score: 80
published: "2026-11-17T00:59:57+08:00"
link: "https://x.com/omarsar0/status/2122374124601590078"
tags: ["权重空间编程", "Opus 5.5", "可解释性"]
---

# Recommend reading following up on the idea of weight-space programming. Bigger models (Opus 5.5) ten...

转述微软等机构论文：用Claude Opus 5.5直接写权重、无梯度训练，26次算法任务运行在留出数据上达100%准确率。

[阅读原文](https://x.com/omarsar0/status/2122374124601590078)

## 内容

Recommend reading following up on the idea of weight-space programming. Bigger models (Opus 5.5) tend to do better and be more efficient.

![DAIR.AI](https://pbs.twimg.com/profile_images/1643277398522187778/31dedbLo_normal.jpg)

DAIR.AI@dair\_ai

Super interesting work from Microsoft and colleagues.  
  
They take a closer look at the exciting research area of weight-space programming.  
  
They had Claude Opus 5.5 write transformer weights directly in code, with no gradient training.  
  
The smallest models that solved the algorithmic tasks had a median of 166 parameters.  
  
The method is called interpretable weight-space programming. An agent proposes a computation, writes it as explicit weights and features, tests it, and revises it for 30 to 50 rounds. A person can read the result line by line.  
  
All 26 runs on algorithmic tasks reached 100% accuracy on held-out data, often by writing a known algorithm into the weights.  
  
They find that the model matters. Sonnet 5.5 needed a median of 41,600 parameters, and Haiku 5.5 needed 100,000.  
  
Language tasks were harder. Those models stayed near 190,000 parameters and lost accuracy against learned baselines.  
  
They then used the same loop on brain data. In the visual cortex, it predicted responses better than existing interpretable models. In language fMRI, it found a confound in the dataset.  
  
[arxiv.org/abs/2611.18114](https://arxiv.org/abs/2611.18114)  
  
Chat with Paper: [academy.dair.ai/papers/interpr…](https://academy.dair.ai/papers/interpretable-weight-space-programming-builds-transparent-transformers-and-brain-2611.18114)

![Tweet Image](https://pbs.twimg.com/media/HXQsmj8bAAAy8U-.jpg)

[🔗 View Quoted Tweet](https://x.com/dair_ai/status/2122370369097277634)

💬8🔄0❤️15👀1331📊8
