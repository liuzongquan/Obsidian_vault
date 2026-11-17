---
title: "Great read on speculative decoding in practice.  \n\nThe interesting part is the drafter. @sciforium t..."
source: "elvis(@omarsar0)"
category: "综合"
score: 75
published: "2026-11-18T03:56:16+08:00"
link: "https://x.com/omarsar0/status/2122780881370632457"
tags: ["投机解码", "DeepSeek-V4.1-Flash", "AMD MI355X"]
---

# Great read on speculative decoding in practice.  

The interesting part is the drafter. @sciforium t...

KOL 解读按客户流量调优 drafter 的投机解码实践，在 4 张 AMD MI355X 上实现 DeepSeek-V4.1-Flash 1129 输出 tok/s。

[阅读原文](https://x.com/omarsar0/status/2122780881370632457)

## 内容

Great read on speculative decoding in practice.   
  
The interesting part is the drafter. [@sciforium](https://x.com/sciforium) tunes it on customer traffic, so longer runs of drafted tokens survive verification, which is what made 7-token drafts worth it.   
  
Result: DeepSeek-V4.1-Flash at 1,129 output tok/s on 4 AMD MI355X GPUs, with the original weights.   
  
They also share what didn't help, which I appreciate.

![Tweet Image](https://pbs.twimg.com/media/HXWhqrtXwAA5QC1.jpg)

![Hassan Akbari](https://pbs.twimg.com/profile_images/1177302158884012032/VMzkyPCp_normal.jpg)

Hassan Akbari@hassanience

not long ago, people questioned whether AMD GPUs could keep up. today, we’re setting records on them. 1,129 output tps at P90. Real production traffic, not a toy project.  
a little faith, a lot of engineering. here’s how we did it. [x.com/i/article/2122…](https://x.com/i/article/2122759644397674496)

[🔗 View Quoted Tweet](https://x.com/hassanience/status/2122777279004827921)

💬9🔄0❤️11👀1681📊7
