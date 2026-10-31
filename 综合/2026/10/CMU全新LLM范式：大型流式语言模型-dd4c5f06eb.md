---
title: "CMU全新LLM范式：大型流式语言模型"
source: "PaperAgent"
category: "综合"
score: 82
published: "2026-10-30T11:50:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513129&idx=2&sn=e69fe9310f3f8fa409209a72051003f4"
tags: ["Lafa", "流式语言模型", "2.54倍吞吐"]
---

# CMU全新LLM范式：大型流式语言模型

UC Berkeley、Amazon与CMU提出Lafa流式语言模型，8B规模下质量持平自回归、吞吐提升2.02至2.54倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513129&idx=2&sn=e69fe9310f3f8fa409209a72051003f4)

## 内容

PaperAgent 2026-10-30 11:50 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5fbface&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBTWSXC7ob1LW9JDFDcu5tPed1hYMYibA4NgjpHujpOBpO5iaslaVE9T2GErcTTeF68zmY0BkBEu8SZ8ArV4sjYQRc4GoRibDCKaA%2F0%3Fwx_fmt%3Djpeg)

今天的大模型几乎都是**自回归**的，一次前向只吐一个 token，延迟天然受限。为了**并行生成**，业界走过三条路：

* 多 token 预测，例如 **DeepSeek** 的 MTP
* 离散扩散模型，例如 Dream、**LLaDA**
* 连续流模型，在嵌入空间里从噪声连续演化到文本

**连续流**的优势在于能借用图像、视频生成里成熟的加速与控制技术，但此前只在小模型、简单任务上验证过，十亿参数级别怎么训一直没人趟平。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c470884&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAnVWfdgUJGfrsuwVcoicwhYaxSSTticv1CxCD28nGQmmT1eYNs1WLS0VgafOrBeodpaXTah9ibPqNpBAs7U5qu76xicTG2tbrA1ns%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**UC Berkeley、Amazon、CMU**的**Lafa** 正是冲着这个空白来的：直接基于预训练 AR 模型改造，只用不到 30B tokens 就训到 **8B** 规模，在质量持平的前提下把吞吐拉到 AR 的 **2.02 至 2.54 倍**，压过所有 MTP 和扩散基线。

![图1：质量与吞吐的前沿对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=4aee51e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCia0yA04iaic7fG34h4gWqOicPSn9Z9pG0HcvFEN2nicGwdSS94owwbK2z7sOKPaJSvbsdJ3hajHh0Kar4b0iaibDN6PJLdz4MoyekXU%2F640%3Fwx_fmt%3Djpeg)

图1：质量与吞吐的前沿对比

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8d9a6eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwCvud2c0S6V9CAWAXxoY5ziauDeZLnJcIFS8td9FBFNl3POJmleY03lyTQvrzRGoBQ9ssO4IgibJ0AibvjJCbjh2CKkGv2SxRYTic0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 核心设计：块级异步流

![图2：Lafa 方法总览](https://wechat2rss.bestblogs.dev/img-proxy/?k=ddc8304a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAicqZRYxQTCKpDMlzutaN1qTha39ex1R3HibFUTfgVez2kMRyLpo5JUicpUjubgwOiaDROMpX8eup3JDH0NeFlgfhBENgDJibJrJ40%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2：Lafa 方法总览

Lafa 的结构可以概括为一句话：块间自回归，块内双向异步去噪。

* 文本按块切分，块与块之间保持因果，前缀 KV 缓存可以复用
* 块内每个 token 有独立的时间进度 τ，靠左的位置先去噪，天然贴合文本从左到右的方向性
* 同一个网络同时干两件事：对干净前缀做 AR 预测，对加噪块做去噪

这个设计带来三种推理模式：多步流解码保证质量，蒸馏出的 flow map 支持单步生成，而自投机解码用模型自带的 AR 头验证流草稿，把速度推到极限。

## 三、如何从预训练 AR 模型低成本改造

Lafa 没有从头训练，而是把 Qwen2.5、Qwen3 改造成块去噪器，关键改动有四处：

* 时间条件：用 adaLN 给每个位置注入各自的噪声时间，前缀位置恒为 1，初始化为恒等映射，不破坏预训练权重
* 注意力掩码：块内双向、前缀因果，前缀的键值与块状态解耦，跨去噪步和跨块都能缓存

![图3：块双向注意力的掩码结构](https://wechat2rss.bestblogs.dev/img-proxy/?k=890c4041&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBcjj66vu23VcibVVUYdWXqTB7MicYkFWoe7zxJSvAtVQr1XXdQicoG4NhFibYZJgvT5ovJGR6Rur2dRcL7pZZrxvB4f3wXzONSNSY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3：块双向注意力的掩码结构

* 嵌入约束：词向量固定 L2 范数只学方向，防止嵌入膨胀让去噪任务变水
* 联合损失：AR 交叉熵、去噪交叉熵、嵌入均方误差三项一起优化

训练也完全并行化：一条干净序列配上一个分块加噪的副本，一次前向同时算出所有块的 AR 损失和去噪损失。

![图4：并行训练流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c25cd47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBLhRB7JbsNOIVf7EczvtVEGBahn7GVL5liaNkawpGEvgEtQxUgUVfgoiabqlCUGsahD5DNCJjIAVOh2AnTo8KoLic9micI1u5ibhTU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图4：并行训练流程

最巧妙的是 tokenwise 时间并非人工设定，而是按各位置的去噪损失在线学习出来的。结果模型自发学会了左先右后的去噪顺序，与文本方向性不谋而合。

![图5：Lafa 7B 学到的各位置时间曲线](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d81c16d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDxslkxVa4YcgHVktjkmRws7x4xTnRPM49AedddlOLwmeXRvLsXZhHby6ytd5AzlZCs8tyCFlKz6ZDEXyIcC7Fk0y6uQHMqL8s%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图5：Lafa 7B 学到的各位置时间曲线

## 实验一：质量先过关

![图6：流解码与 flow map 蒸馏效果](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2c02c58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDjE2RAoCYF2qr1BX1qXUcl2KicQcTxS1vduWicK9k7MKyHN3XOOGSQmfh6yxoELU1jRpoRMU65tROoBQpSRGtushxMMJZp5RHMI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图6：流解码与 flow map 蒸馏效果

* 流解码的准确率随积分步数稳步上升，块大小为 4 时 0.5B 追平、7B 反超 AR SFT
* flow map 蒸馏明显改善一两步生成的质量，7B 两步学生已逼近四步教师
* 块越大并行度越高，但同一步数下质量略降，是典型的质量速度权衡

更意外的发现来自单 token 解码：

![表1：单 token 解码准确率对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=f342ce3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBxWD9IicZOMhTEjegvDbTD6U0IicJZwgRgw3zgibJF3EDwByX3LKHEtUZEFfUG5ZmSiazVUC90exlFmD39Kt8hfpOxcOxKEYzXcKQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表1：单 token 解码准确率对比

Lafa 在三个规模上全部超过同等数据训练的 AR SFT。流训练相当于隐式的多 token 预测，反而把 AR 能力变强了，这正是下一步加速的基础。

## 实验二：自投机解码把速度拉满

既然一个模型里同时住着流头和 AR 头，就可以让流头一步起草一个块，再让 AR 头从左到右验证，接受最长一致前缀。输出与贪心 AR 完全一致，速度却快得多。

![图7：准确率与每步 token 数对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=b19e0327&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAdvsHkbN94xoGBq484OBoaeFWvqn2oMEwiaPia7yzPbGNLAicaVXx4EYLkLExqpk1eaqiafPMtZVp2rJcU34AhEmdOJj8Tk9z6eX0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图7：准确率与每步 token 数对比

![表2：自投机解码的准确率与 TPF](https://wechat2rss.bestblogs.dev/img-proxy/?k=1655429b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCVzPiaoBOQQ9POFOP69GVVkJIje2lNeRVF1f1rx4ZdVI2icicq5icuvtWSuydhbqnl9STZsaib4Wq7VQwxtC64ickjh6SEB8wTib7Qz0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表2：自投机解码的准确率与 TPF

* 每次前向平均提交 2.5 至 5 个 token，块越大并行越高
* 7B 块大小为 16 时，单卡 H100 吞吐达到 AR SFT 的 2.54 倍，平均准确率基本持平
* 对比 DeepSeek-MTP 和 MARS：它们最多提速 1.4 倍，扩散基线则快不起来还掉点

![图8：端到端吞吐与准确率](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1214155&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBHpia23t6RU25wnnBfw4VDzkk3SJzNQSxwe7g4rXALdgejJk0p1aGOJOOVctvSYcKXb17jaZ0AoicLSUxS2WbyXNKO34ulocjD4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图8：端到端吞吐与准确率

## 消融实验

![表3：训练与推理各选项的消融](https://wechat2rss.bestblogs.dev/img-proxy/?k=b91c2328&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAW6thAjiccPcnKw0Y4RhryMKpYDDmVCkpbKjIbGIAhzxg4EhSNVhPia8AOpzmGWmiaj1uEMfuoFxBU0obZvNjgndB6S4yKL2kYO4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表3：训练与推理各选项的消融

消融证实了每个设计都在出力：块双向注意力比全因果高 5.3 个点，异步时间优于同步时间，范数冻结优于冻结或放任嵌入，三项损失缺一不可，self-conditioning 与 prefix guidance 各自再贡献约 4 个点。

## 最后

流模型不再是玩具，而是一条可扩展的语言建模路线。后续值得关注的方向，是把 self-conditioning 和 prefix guidance 更好地融入 flow map 蒸馏，进一步压缩少步生成的质量差距。

```
https://arxiv.org/abs/2610.28559  
github.com/lafa-gh/large-flow-lms  
Large Flow Language Models 
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=38c72732&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513129%26idx%3D2%26sn%3De69fe9310f3f8fa409209a72051003f4)
