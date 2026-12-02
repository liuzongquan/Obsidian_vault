---
title: "海外最懂 DeepSeek 的博主 @teortaxesTex 认为，这次 DeepSeek 的数据，打破了“昇腾 950DT不如 H100”的悲观判断，是国产算力可行性的一次重大更新。\n他的逻辑是这..."
source: "傅盛(@FuSheng_0306)"
category: "综合"
score: 82
published: "2026-12-02T19:16:39+08:00"
link: "https://x.com/FuSheng_0306/status/2128085935158161480"
tags: ["昇腾950DT", "DeepSeek推理", "2.75倍吞吐"]
---

# 海外最懂 DeepSeek 的博主 @teortaxesTex 认为，这次 DeepSeek 的数据，打破了“昇腾 950DT不如 H100”的悲观判断，是国产算力可行性的一次重大更新。
他的逻辑是这...

转述博主分析：DeepSeek数据表明昇腾950DT靠128卡超节点与EP64优化，单卡吞吐提升2.75倍达GB200约30%。

[阅读原文](https://x.com/FuSheng_0306/status/2128085935158161480)

## 内容

海外最懂 DeepSeek 的博主 [@teortaxesTex](https://x.com/teortaxesTex) 认为，这次 DeepSeek 的数据，打破了“昇腾 950DT不如 H100”的悲观判断，是国产算力可行性的一次重大更新。  
他的逻辑是这样的：昇腾 950DT 的算力只有 GB200 的 17%，但显存和互联带宽相对富裕，刚好踩中 MoE 推理的瓶颈。  
DeepSeek 靠 128 卡超节点和 EP64 软硬联调把这个长处吃满，单卡吞吐飙升 2.75 倍，做到 GB200 的 30%——超过了梁文锋之前“1 张 Blackwell = 4 张昇腾”的预期。相对租金，毛利率超 80%，这和我前一条更正的数据完全一致。  
他还往后推了两步：  
• 下一代 960DT 带宽到 9.6 TB/s，按同架构外推，单卡吞吐基本和 GB200 打平。  
• 西方顶级模型都是在不到 100 万张 GB200 当量的集群上训练出来的，中国铺出几百万张国产卡，凑出几十万张 GB200 当量，就能够训练现在的顶级模型。  
不过他的结论其实很矛盾：中国肯定训得出同级别的模型，但一年后中美差距会从 6 个月拉大到 12 个月。  
（估计他对美国模型的进步速度更乐观）

![Teortaxes▶️ (DeepSeek 推特🐋铁粉 2023 – ∞)](https://pbs.twimg.com/profile_images/1652169745037242368/KRPTShbG_normal.jpg)

Teortaxes▶️ (DeepSeek 推特🐋铁粉 2023 – ∞)@teortaxesTex

Yesterday's DeepSeek news have been a huge update about the viability of Chinese silicon. People aren't talking enough about it.  
  
Huawei’s Sep 30 figures were horrid, despite claimed near-optimal kernels; SemiAnalysis' inferences from 950PR supported "below H100" projections. This makes sense. 950DT has merely ≈17% of peak FP8 compute of GB200 (let us not speak of FP4). But it has 50% of HBM bandwidth, and 44.4% of unidirectional interconnect bandwidth. DeepSeek said in DeepInfer released on Oct 20 that, while their kernels meet the hardware limit too, "Larger EP sizes and combine remain under optimization". On Nov 28, we got those optimizations on GitHub. Yesterday we saw what they amount to.   
Their co-designed UBL128 node and EP32 → EP64 move change the economics ENTIRELY. Ascend has approximately 2.6× as much scale-up bandwidth per unit of peak tensor compute as GB200, and this is very useful for utilization in wide EP MoE inference. We went from 2469 tok/s/card decode at 5 ms TPOT (200 tps), to ≈6800 tok/s/card at 4.7 ms (212 tps). Let's say just 2.75x gain. This means one Ascend card delivers 30% of GB200's per card throughput at matched per user speed. Previously, Liang argued that "One Blackwell = 4 Ascends". Huawei's results were worse. This is BETTER! This means they're printing >80% margins relative to rental rates, and recouping compute costs at roughly the same pace regardless of hardware!   
  
…And naively, this extrapolates to ≈17.7K tok/s on 960DT with its 9.6 TB/s bandwidth in a similar box, which makes it a direct equivalent of GB200. I estimate 2.8 kW power draw max; that'd be not even a 50% penalty on performance-watt.  
  
Sure, 1st gen Blackwell is old news. We're all in on Rubins, and TPU V10s, and Trainiums, and even Jalapenos now. And sure, this is just inference. But inference is crucial for RL and data generation. And the entire current generation of Western models, all these scary strong RSI engines and devourers of math – it has been trained on clusters well under 1 million of GB200 equivalents (Astra was just 100K, and I recall Stargate AI Abilene mainly has GB200s.) Fable, Neon, Internal Model – that's 400K tops.  
China will soon have millions of GPUs on the level of this Ascend 950DT. So, at least hundreds of thousands of domestic GB200 equivalents.   
In other words, barring some Pivotal Act, they will certainly be able to train such models.  
(I'm skipping over some issues like scaling R&D and high quality data procurement, which currently look formidable. Part of the reason is that I have religious faith in Liang Sheng, DeepSeek, and their ability to repeatedly serve as the point of crystallization for Chinese capabilities on every stage, as they did with model architecture, with training methods, and are doing now with infrastructure layer and hardware design.   
Another, is that I boringly believe in diffusion of know-how. Non-lab research and training are still useful, knowledge leaks, a 10T model only becomes easier to train with time, and distillation probably helped bootstrap some theory of "frontier data", even if it's not sustainable as a direct capability driver. And China has a ton of suitable labor. These timelines will be compressed).  
  
We are already dealing with very seriously useful models. From such a vantage point, the pace of development and utilization of latent affordances can change basically unpredictably. I could see a world where installed industrial base will, once again, become as crucial to the pace of progress as compute is becoming crucial now – with Google and even Amazon coming back to the game.  
Or perhaps not. Maybe the next tier of models is so useful that Dario casually aligns the fuck out of the totalitarian commies. Or maybe Elon builds a Dyson sphere and none of this matters. We will see.   
  
All of the above is merely geekery that substantiates extrapolations of straight lines on a log plot. If anything, it's bearish on China, putting them ≥ 12 months behind US capabilities in one more year, up from 6 months now.   
But we now have an increasingly clear idea of the technical means by which they would fulfill this minimum scenario. The math is mathing.

![Tweet Image](https://pbs.twimg.com/media/HYgv0XLWAAAKyOm.jpg)![Tweet Image](https://pbs.twimg.com/media/HYgv49yXUAAqUxv.jpg)![Tweet Image](https://pbs.twimg.com/media/HYgynlCXAAAOQQQ.jpg)![Tweet Image](https://pbs.twimg.com/media/HYg3lOwWcAAkNCW.jpg)![Tweet Image](https://pbs.twimg.com/media/HYg5IuQW8AA5afu.jpg)![Tweet Image](https://pbs.twimg.com/media/HYg6TbMW0AA-p8L.jpg)

[🔗 View Quoted Tweet](https://x.com/teortaxesTex/status/2128018799798501788)

💬18🔄9❤️61👀16314📊27
