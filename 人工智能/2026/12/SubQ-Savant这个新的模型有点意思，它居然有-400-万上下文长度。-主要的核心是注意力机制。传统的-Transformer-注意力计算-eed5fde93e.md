---
title: "SubQ Savant这个新的模型有点意思，它居然有 400 万上下文长度。\n\n主要的核心是注意力机制。传统的 Transformer 注意力计算量，如果上下文长度翻倍，计算量大概会翻 4 倍，所以超..."
source: "歸藏(guizang.ai)(@op7418)"
category: "人工智能"
score: 78
published: "2026-12-03T11:39:25+08:00"
link: "https://x.com/op7418/status/2128333256882065771"
tags: ["SubQ Savant", "400万上下文", "二次方稀疏注意力"]
---

# SubQ Savant这个新的模型有点意思，它居然有 400 万上下文长度。

主要的核心是注意力机制。传统的 Transformer 注意力计算量，如果上下文长度翻倍，计算量大概会翻 4 倍，所以超...

KOL 解析 SubQ Savant：二次方稀疏注意力使 400 万 token 上下文注意力计算量降低约 575 倍，定价每百万输入 0.1 美元。

[阅读原文](https://x.com/op7418/status/2128333256882065771)

## 内容

SubQ Savant这个新的模型有点意思，它居然有 400 万上下文长度。  
  
主要的核心是注意力机制。传统的 Transformer 注意力计算量，如果上下文长度翻倍，计算量大概会翻 4 倍，所以超长上下文就非常贵。  
  
他们换了一种做法，叫二次方稀疏注意力：模型会根据内容挑出值得关注的部分，只计算这些位置，所以它的计算量是线性增长的，不会随着上下文长度增长而指数增长。  
  
在 400 万 token 上下文的时候，他们每个注意力层的计算量要比 Transformer 那种稠密注意力低 575 倍，而且不管上下文增长多长，甚至每个 token 的计算量都基本不变。  
  
价格和性能方面：  
价格：每百万输入 $0.1，输出 $0.5，长上下文价格不变  
速度：输出非常快，即使塞满了 400 万 token，首个 token 也能在 45 秒以内输出  
  
感觉可以试试。目前还没有三方关于模型能力的评估结果，可以等等看。

![Tweet Image](https://pbs.twimg.com/media/HYlbsW4aQAAi1lY.jpg)

![Alexander Whedon](https://pbs.twimg.com/profile_images/2044881108668497920/_KSq9YdU_normal.jpg)

Alexander Whedon@alex\_whedon

Introducing SubQ Savant, a big leap toward replacing Transformer-based LLMs.  
  
It's 20x cheaper than Sonnet and has a 4M-token context window.  
  
It sets a new Pareto frontier across cost, intelligence, latency, context, and reasoning length.  
  
- $.10 in / $.50 out, no long context premium  
- 386 tokens per second (output)  
- Time to first token: <45s at 4M tokens  
- 92.6% on RULER at 4M tokens  
- 66.4% on DeepSWE  
  
This is the new workhorse model for developers and enterprise AI teams.  
  
Start contextmaxxing and tokenmaxxing today: [subq.ai](http://subq.ai)  
  
First 10K people to sign up get $15 in free tokens (150M tokens in / 30M tokens out)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2128153082211033088/vid/avc1/3840x2160/2q9XHpGFiZEtj4z5.mp4?tag=29)

[🔗 View on Twitter](https://x.com/alex_whedon/status/2128158992551587996/video/1)

[🔗 View Quoted Tweet](https://x.com/alex_whedon/status/2128158992551587996)

💬9🔄0❤️2👀2477📊7
