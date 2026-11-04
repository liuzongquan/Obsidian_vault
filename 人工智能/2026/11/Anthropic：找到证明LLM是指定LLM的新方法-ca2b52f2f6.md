---
title: "Anthropic：找到证明LLM是指定LLM的新方法"
source: "PaperAgent"
category: "人工智能"
score: 78
published: "2026-11-04T10:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513289&idx=2&sn=0994a55517cdc5db07c83dc93c9277c4"
tags: ["FlashProve", "Anthropic", "密码学验证"]
---

# Anthropic：找到证明LLM是指定LLM的新方法

Anthropic开源FlashProve，用密码学承诺与零知识证明验证推理确由指定模型完成。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513289&idx=2&sn=0994a55517cdc5db07c83dc93c9277c4)

## 内容

PaperAgent 2026-11-04 10:00 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e5f676b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCUgd8NbkOib1iaTayccicqtibJlm5rXribeEyvNAscZDscxq1zjm9HQ3Yh632Q53WwGbgJcZcibgGRmhaneNCYbFSpUicYSBXOOn1PCQ%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

通常把Prompt交给**云端模型**，拿到的只是一串 token。服务商究竟调用了宣传中的旗舰模型，还是**临时换成了更小的模型**，用户通常无从核验。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac252dbc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBFppqpKQ7IBBiah2YQgl3mLoZhpgQBn5bJF3TE4KvvxLhjV5lIG40H4FEjQWpomuT7HFethbLTYP7t9D6RmuepGN4Vkwibxt60w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**Anthropic** 开源 **FlashProve**，把这个问题变成一道可验证的密码学命题：**输出是否由事先锁定的指定模型，按照规定计算得出。** 它不要求服务商公开权重，也不要求用户重跑模型。

*研究过程已开源*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b2e90d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCuiaMHQ4Gr1Pia0q0EKL1OLAyTmQkGK8mlFuTCThdKvp7J1Km5FNf0gzPuicfyvGC76KAPxOMLQmuzib7ne2G9xCibpibx1sJV5jZGw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 先给模型上锁，再检查每次推理

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2b1fd9f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwD2xenibJLic4SqXVqPjKkK4tM8B5dKGIyseSOnM4HCoR98pnoAD08qMmlicdxD8iblAic8ZfcOaWObzSpibV8C16DQXmGQln3S8TXK4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

FlashProve 把流程拆成离线和在线两步。离线阶段，服务商为模型权重生成一份很短的隐藏承诺，相当于先给模型留下无法随意替换的密码学指纹。客户端保存这份承诺，不必下载规模可达 TB 的权重。

![权重承诺、零知识与简洁验证](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff64ed60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAsr2Z475A3kPM9zYRVaMABK47Tzy3ZaGakQiaeQHsPJMuUlS4sDgXBiaxJWZObXp4pS14T2grWKSRg6wUbGfs9HuhgBudZMe8Rk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

权重承诺、零知识与简洁验证

在线阶段，服务商除了返回答案，还要证明被检查的 token 确实来自承诺模型。这里的核心是两条保证：**诚实的正确推理能够通过验证，更换权重或伪造计算则几乎不可能蒙混过关。** 同时，证明不会暴露权重和中间计算轨迹。

## 把巨大计算变成一次随机抽查

![证明系统的构造流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd6540b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCI4LOkC9JqmNBviarciaraEhWUiamxDcnYkeDzDf0wQ7Fb0Njk3V9lEibaSe0o7vhOBPJvCsbZmfOryDMYJ12fde5Xayr3G2JAIbM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

证明系统的构造流程

验证者不可能逐项重算，因此 FlashProve 先通过交互式预言机证明，把计算转换成带冗余的编码，再用少量随机查询发现错误。随后，Merkle 承诺把长消息压缩成短摘要，Fiat—Shamir 变换又把多轮交互折叠为一份证明。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=efc77a96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwCpsIN4ibhOqVv1qHwo7uzt7SOEXkpeibZPDh6BSo3pcxibnoaMKicaBjujcaVGibcTlz6558ichqsdbk2Ch9pibOiafH01JCibLS4AI9c4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这条链路只依赖 BLAKE2 哈希等相对基础的密码学部件。论文在随机预言机模型下给出安全分析，并将方案定位为**具有后量子安全潜力的简洁零知识证明**。客户端看到的不是整段计算，而是可以快速核验的证据。

## 为什么 400B 模型先选择 MoE

![MoE 与量化推理的证明设计。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d10caf41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCHpC3xXbO9vicLfm4mLQPSNSXu8znfkpjrBLbhNHT9HPZLdj8Jeph1oFwTCLf2EAv4yLBia50s9TvS9W6xk5JibbeSA9fITfPHvk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MoE 与量化推理的证明设计。

实验采用 Llama 4 Maverick。模型约有 4000 亿参数、128 个专家，但每个 token 在每个 MoE 层只激活一个路由专家和一个共享专家，实际动用约 170 亿参数。

这让证明者可以只记录被激活专家的计算轨迹，再验证路由选择是否正确。**稀疏激活不仅节省推理成本，也减少了需要编码和证明的计算量。** 对非线性运算，系统使用查找表；对数值计算，则采用精确的整数量化模型，避开浮点运算跨硬件难以复现的问题。

## Lean 给密码学证明再加一层校验

![Lean 形式化与协议实现](https://wechat2rss.bestblogs.dev/img-proxy/?k=7b41de31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDcxBY1SRcqAfawcnfibyJFM5zWUQDrjR4ZOQdrqiabBKiaPHibKe97eicSefQ68F1eMndcQLzwCnIQ7Pm2lJBQQEPIj1qMKwGcvkwU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Lean 形式化与协议实现

FlashProve 不只写出协议，还用 Lean 描述正确的推理关系、证明者与验证者算法，以及完备性、可靠性和零知识性质，并给出具体误差界。

论文同时提供直接由 Lean 编译的验证者。性能更高的 C++ 版本由 AI 智能体从 Lean 表示生成，但目前尚未证明两者形式等价。因此，**数学协议已经走向机器校验，端到端实现的形式等价仍需补齐。**

## 真正的突破藏在这组工程数字里

![性能](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae7235d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAFmbQNnC5e9tHWEMlFBPuaKSicwn8xuTpvbNNvsBQKyib5d8RGbOSFV3LetFpA5jqVUJn5w4vNAxToCAlC67qtY6cVFfCic8EEicU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

性能

证明端使用单张 H100、24 个 CPU 核心和主机内存，232 GB 权重分批流入 80 GB 显存。24 个请求组成一批时，证明约需 223 秒，吞吐为每秒 110 个 token；单请求模式则约 58 秒出证明，吞吐降至每秒 17.6 个 token。

每份在线证明为 18.78 MB。客户端不需要 GPU，用 24 线程验证约需 17 秒，单线程约 21 秒。**400B 模型证明能够在单 GPU 系统运行，而普通电脑可以独立验证，这才是可部署性的关键。**

代价同样清晰：批处理模式下，单个请求约等待五分钟；按每 GPU 计，证明耗时约为普通 prefill 的 72 倍，在对比的最高负载下约为 94 倍。因此，当前设计采用事后生成证明，不让用户在线等待。

## 从可用原型走向基础设施

![后验验证中的数值问题](https://wechat2rss.bestblogs.dev/img-proxy/?k=067e421a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAvr0lzh8pUwd11BQQqaO82YZ39JgSBkl6Q7kHQQiaBvtYSSfXuWJer9CPcD18micNbkoUEqFYJISINVl0h3kicrhNGl9gHI5GpKM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

后验验证中的数值问题

现版本证明的是**整数量化模型在贪心解码或固定种子采样下的指定计算**，并不直接覆盖任意浮点服务和采样结果。事后证明能够发现篡改，却不能阻止错误回答先送达用户。批量证明的零知识性质也尚未全部纳入 Lean 形式化。

这些边界指明了后续路线：压缩证明、降低延迟、补齐批量场景形式化，并建立生成代码与 Lean 规范的等价性。FlashProve 的价值，在于把模型服务的信任方式向前推了一步：**从相信服务商的承诺，走向核验指定模型的一次计算。**

```
https://github.com/anthropics/FlashProve  
https://assets.claude.com/8e1d181a83015078581c92d896757041713f0160.pdf
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7ed64fb2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513289%26idx%3D2%26sn%3D0994a55517cdc5db07c83dc93c9277c4)
