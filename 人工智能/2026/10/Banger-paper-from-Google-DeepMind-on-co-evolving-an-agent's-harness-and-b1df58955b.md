---
title: "Banger paper from Google DeepMind on co-evolving an agent's harness and its weights.\n\n(bookmark it)\n..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 82
published: "2026-10-13T21:57:02+08:00"
link: "https://x.com/omarsar0/status/2110006902331769049"
tags: ["Evo2", "harness协同进化", "SWE-bench 48.3%"]
---

# Banger paper from Google DeepMind on co-evolving an agent's harness and its weights.

(bookmark it)
...

解读 Google DeepMind 论文 Evo2，提出权重与 harness 协同进化框架，SWE-bench Verified 达 48.3%。

[阅读原文](https://x.com/omarsar0/status/2110006902331769049)

## 内容

Banger paper from Google DeepMind on co-evolving an agent's harness and its weights.  
  
(bookmark it)  
  
If you already log your harness changes and results, those logs can become training data for the model running inside the harness.  
  
This is a nice paper from Google showing how to do this co-evolution.  
  
Specifically, they propose Evo2, a framework for weight-harness co-evolution.  
  
How it works:  
  
One policy plays two roles. As a Proposer, it writes edits to its own harness, and as a Reflector, it diagnoses what each edit changed. Those edits and their outcomes then become training data for both roles, using SFT followed by interleaved GRPO.  
  
The result:  
  
Evo2 reaches 48.3% on SWE-bench Verified and 82.1% on Polyglot, against 41.0% and 62.6% for the strongest baselines. The harness part alone moves a GPT-5-mini agent from 24.4% to 48.3% on SWE-bench Verified.  
  
The evolved harnesses also transfer to other benchmarks without further evolution.  
  
Paper: [arxiv.org/abs/2610.13025](https://arxiv.org/abs/2610.13025)  
  
Chat with Paper: [academy.dair.ai/papers/evo-2-e…](https://academy.dair.ai/papers/evo-2-evolving-the-evolver-through-weight-harness-co-evolution-2610.13025)

![Tweet Image](https://pbs.twimg.com/media/HUhAGFRaAAA8UW0.jpg)

💬33🔄19❤️130👀6388📊62
