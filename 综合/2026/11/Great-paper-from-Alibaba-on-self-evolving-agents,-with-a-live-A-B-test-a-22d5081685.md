---
title: "Great paper from Alibaba on self-evolving agents, with a live A/B test across 200,000+ merchants.\n\n(..."
source: "elvis(@omarsar0)"
category: "综合"
score: 81
published: "2026-11-03T23:03:02+08:00"
link: "https://x.com/omarsar0/status/2117633659763339668"
tags: ["SPAR", "自演化Agent", "1688 A/B测试"]
---

# Great paper from Alibaba on self-evolving agents, with a live A/B test across 200,000+ merchants.

(...

阿里论文 SPAR 在 1688 平台 20 万商家线上 A/B 测试中转化率提升 15.8%，高意向商家增长 35.8%。

[阅读原文](https://x.com/omarsar0/status/2117633659763339668)

## 内容

Great paper from Alibaba on self-evolving agents, with a live A/B test across 200,000+ merchants.  
  
(bookmark it)  
  
This is another brilliant example of leveraging episodic memory with agents and the importance of attribution.  
  
SPAR runs B2B sales outreach on Alibaba's 1688 platform. Conversion rose 15.8%, and high-intent merchant growth rose 35.8%.  
  
The agent learns at two levels without updating weights. An inner loop keeps episodic memory for each merchant across sessions. An outer loop maintains a shared playbook of selling strategies, each written as a testable hypothesis.  
  
The key step is attribution. Before changing the playbook, SPAR decides whether a lost deal came from a bad strategy or an outside factor, so a deal lost to outside factors doesn't change a strategy that works.  
  
Domain experts rated it 4.62 out of 5 on sales quality, the highest of all methods tested.  
  
If you are building agents that learn from production outcomes, it might be worth adding an attribution step before writing any lesson to memory.  
  
[arxiv.org/abs/2611.01695](https://arxiv.org/abs/2611.01695)  
  
Chat with Paper: [academy.dair.ai/papers/spar-ex…](https://academy.dair.ai/papers/spar-experience-driven-strategy-evolution-in-multi-session-b2b-sales-2611.01695)

![Tweet Image](https://pbs.twimg.com/media/HWNYlyIacAAoLRu.jpg)

💬46🔄19❤️143👀10036📊76
