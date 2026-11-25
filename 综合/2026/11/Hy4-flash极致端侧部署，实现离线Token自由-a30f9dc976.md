---
title: "Hy4 flash极致端侧部署，实现离线Token自由"
source: "魔搭ModelScope社区"
category: "综合"
score: 82
published: "2026-11-25T16:49:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516121&idx=1&sn=c14c3f2ca3b42dc8d0ff42b00d698df3"
tags: ["Hy4 flash", "GGUF量化", "端侧部署"]
---

# Hy4 flash极致端侧部署，实现离线Token自由

AngelSlim开源Hy4 flash多款GGUF量化权重，最小版体积降约69%，可在Mac mini离线运行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516121&idx=1&sn=c14c3f2ca3b42dc8d0ff42b00d698df3)

## 内容

魔搭ModelScope社区 2026-11-25 16:49 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e4d850c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQmUZMOnvpNLRsYVBxQSGXpyUWfzBI0e9wvicrX6KPXIxqaUibp7vQGjflWODADRKppibZ5l8RxerMic2r3OkXwBfKiaicWAjQ3GTkp8%2F0%3Fwx_fmt%3Djpeg)

AngelSlim团队开源了2240亿参数混元模型Hy4 flash的多款GGUF量化权重及推理代码，通过极致压缩与优化实现在Mac mini等个人设备上的离线高效部署，在显著降低存储占用的同时保持近乎无损的性能表现。

大模型正从偶尔打开的聊天窗口，变成每天工作时都在手边的工具。当问题越来越贴近自己的工作，让 AI 在自己的电脑上运行，就有了很具体的价值。未发布的产品方案、带批注的会议记录、正在调试的代码，都可以留在本机。打开熟悉的工具，就能接着手头的事往下做。  
这次，团队通过 AngelSlim，一款针对大模型压缩加速的工具箱，开源了 **Hy4 flash 的多款 GGUF 量化权重和配套推理代码**，把这款224B参数的混元模型带到个人设备上。最小版本的权重体积缩至原来的约三成，并通过优化后的Strata offload框架，AngelSlim可以将模型载入至例如Mac mini的64GB设备上。另一方面在 48 GB 的显存设备上，团队的高性能模型版本实测每秒生成可达 **89 个 token**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1ccb2e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fia2awwZLWFZSy4n45c8C7syibJPFZxYibAHZsj1hRBiaDRnwh6ibTbib6jJ86NkCibibUwFNY1QibFMCKVTkJ5IxiaEohfw12WDSr9iba4MmCbiavh0CS0Y%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**01**

**桌边的 AI 工作站**

团队已经在**RTX/DGX****Spark 128 GB、M5 Max Mac128 GB、64 GB Mac mini 和搭载 4090D**的设备上完成了 Hy4 flash 的本地部署。你可以把两版方案放进同一轮对话，让它列出改动，再追问“哪些变化会影响下周上线？”。也可以在编辑器里选中一个刚改过的函数，请它起草测试用例。  
材料越长，读入和回答的速度就越重要。在10K的上下文环境中，搭载了48GB显存设备的平均生成速度可达89 token/s。在 32K 上下文测试中，M5 Max Mac 上的 Q3\_K 版本仍能以 **47 token/s** 生成回答。  
Spark 上的 SPARK-4Bit-Fast 版本在 16K 上下文下，每秒可处理 **717 个输入 token**，每秒生成 **33 个 token**。

**02**

**从 410 GiB 到 126 GiB**

Hy4 flash 的原始权重约为 **410.27 GiB**。为了让不同设备有更多选择，团队开源了五个量化版本，包括通用的 Q4\_K\_M、在 M5 Max 上完成实测的 Q3\_K，以及面向 Spark 的两个 4-bit 版本。  
其中，**Q3\_K 将权重压缩到 144.70 GiB**，约为原来的 35%。体积最小的 **IQ2-AH 仅 125.73 GiB**，比原始权重少约 **285 GiB**，存储占用降低约 **69%**，压缩比约为 **3.3∶1**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b42bc1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRTvK7icVkWcwSSnBVXLQWxp2IBGVjgQV8ib9v4v9sEwNtacG0ibguFJibP2CbYmxVaicMiaSiaYbEqsJp7yllMuKfsSIgic7FicXOVXA18%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**03**

**压缩之后，做 PPT、写代码的表现怎么样？**

团队对比了量化前后模型在演示文稿生成、软件工程和自动化任务上的表现。在四项评测中**，**Q3\_K 与原模型的得分差距都在 0.4 分以内。其中，Agent任务评测 DeepSWE v1.1 从 64.6 分变为 64.3 分。  
面向 Spark 的 SPARK-4Bit 在 PPTGenBench 上拿到 54.1 分，与原模型仅差 0.1 分，经过AngelSlim压缩过后的模型近乎无损的精度让用户在日常生产中可以放心使用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7c765d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZTbX58HFDjic8WIsngxVbjB2c6PpItfBWDl7Hqu7WvgLX78FtDrpcec5soYpAGY1O6GQ9tWNHQhM0ragFcfbTIsFvhjL0NRfyP8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**04**

**个人端侧设备推理优化**

模型规模随能力scaling的同时，也给端侧部署带来了更大的挑战。以Hy4 flash为例，即便是量化压缩后的模型也有上百G，难以加载进端侧设备。为此，AngelSlim团队参考前沿的模型推理技术，结合Hy4 flash的模型结构特点，针对不同的端侧场景进行针对性的优化，以满足差异化的端侧部署需求。

### 大内存设备

Hy4 flash是一个包含224B 参数量的模型。对于内存足以容纳完整计算权重的设备，可以直接在llama.cpp中部署运行团队的压缩版本。为了尽可能的发挥端侧设备的性能，团队在为llama.cpp提供Hy4 flash模型结构支持的同时，还分别针对M5 max和Spark设备进行了针对性优化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c71c515d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZTbF4ZdqE2cl5TNYH8iaG02fE2m2iabpFW1vWicqGCyVzjahyCMhqfyNS1RJYvB6t2rqEBelwcYRlftJROUwg3X0C9q9BSEKuxSto%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如图所示，在 Apple Silicon 上， Hy4 flash  通过修复 Metal 计算图复用、重写 MLA decode 内核(共享 K tile)、融合 6 组高频算子，将单路 AR decode 从 27 提到 39 tok/s；叠加Dfly2投机解码后进一步提升至 47 tok/s，整体提升约 1.7 倍；而在 Spark 上,团队根据对应硬件调整了计算 tile 形状,并配合权重异步预载等优化，将decode速度 从 13.8 tok/s 提升到了 28.8 tok/s，叠加Dfly2投机解码后,代码场景的输出速率可达 40+ tok/s。

### 内存受限设备

即使 Engram 权重已按需从 SSD 读取，压缩后近百G 的计算权重仍超出许多端侧设备的可用显存。为此，团队为端侧推理引擎 Strata 适配了 Hy4 flash，通过 offload 按需加载计算权重，降低部署门槛。团队还分别优化了 Prefill 和 Decode 的计算路径，减少权重搬运带来的开销。  
在 Prefill 阶段，长输入会被切分为多个 chunk，对此团队沿用了Strata的按层推进计算顺序，加载一层权重后直接处理多个 chunk后再进入下一层，避免为每个 chunk 重复加载同一层权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23a63f75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQJDS9dqU7du2KbVSz43j9XcVuicia91gPqJhnNroGdDwRtOXbhQU6sLJavHEZP4CKauqV3vYPNqeicLicewOFqGx7K09EMHfDRyWA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

而到了Decode阶段，内存带宽成了更大的瓶颈。为了尽可能的减小权重搬运的数据量，团队在Strata上实现了计算动态分流，结合当前设备的运行速率、硬件等因素，针对Cache miss的场景，动态分流一定比例的专家在CPU上完成计算，最小化等待的时间。  
最后采用自研DFly2投机解码技术与Strata的专项适配大幅提高生成速度，将性能提升到极致。  
通过AngelSlim的这些优化，总参数量224B的 Hy4 flash 也能在个人电脑上流畅运行

### 模型下载地址

* **GitHub：**

  <https://github.com/Tencent/AngelSlim>
* **HuggingFace：**

  <https://huggingface.co/AngelSlim/Hy4-flash-GGUF>
* **Modelscope：**

  <https://www.modelscope.cn/models/AngelSlim/Hy4-flash-GGUF>

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/models/AngelSlim/Hy4-flash-GGUF)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3d30214d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516121%26idx%3D1%26sn%3Dc14c3f2ca3b42dc8d0ff42b00d698df3)
