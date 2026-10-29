---
title: "AI Infra进阶：3万字深入理解线性注意力机制"
source: "腾讯技术工程"
category: "技术工程"
score: 80
published: "2026-10-29T17:27:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649807939&idx=1&sn=3f07a83e3ddf3f5bd3b97854077f66b1"
tags: ["线性注意力", "DeltaNet", "Prefill与Decode"]
---

# AI Infra进阶：3万字深入理解线性注意力机制

腾讯技术工程长文解析线性注意力演进，从DeltaNet、GDN到KDA及分块并行推理优化。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649807939&idx=1&sn=3f07a83e3ddf3f5bd3b97854077f66b1)

## 内容

原创 腾讯程序员 2026-10-29 17:27 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e63f189d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905x4DFejI4G7YViculHA931nLL9kdpPha8wLtzYGibSE0cjFBoWhlibcicqGzY34VNDTuLibPia81RibjGy8HKs9PmztbCDSQhjicicNZs0%2F0%3Fwx_fmt%3Djpeg)

如果你真的想了解大模型的推理，本文绝对值得阅读

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1131f926&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYj79H3xfgvsqK9TDxOBlcUa6W0EE5KBdxacd2Ql6QBmuhBJKIUS4PSZQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

# 作者：binnnliu

> 导语 本文非科普文～ 如果你真的想了解大模型的推理，本文绝对值得阅读

最近有点沉迷学习AI Infra了，差不多废寝忘食的程度。强烈的好奇心驱使，每个地方想要做到"知其所以然"。

然而，你知道的，大模型本身为什么能够涌现出推理和思考能力，目前在很大程度上仍是不可解释的。这个东西更多的是实验科学，这是大模型原理层面的"It just works"。

前不久，数学家陶哲轩在加州理工的 [Math 2.0演讲](https://teorth.github.io/tao-web/slides/math-2-0-caltech-2026.pdf)中提出了一个问题：如果 AI 研发出的癌症新药通过了三期临床试验，在把它真正用到患者身上之前，我们是否要求至少有一位人类专家能理解其药理机制？他的本意是警示不可解释的黑盒风险，却引来群嘲：毕竟医学上本来就存在大量先发现疗效、后来才逐渐理解机制的药物。这是 AI 应用层面的 "It just works"。

好在大语言模型的底层支撑——AI Infra领域，算子实现与优化、显存分配和 GPU 架构调度都建立在严格的数学与物理逻辑之上。

本文要深入探讨的**线性注意力机制演进**同时涉及这两个层面：在模型层面，如何设计遗忘门与残差写入（从 DeltaNet、GDN 到 KDA），属于基于假设的实验科学；而在 AI Infra 层面，为了兼顾模型表达能力与 Chunk-wise 并行的计算吞吐，复杂的非线性 RNN 门控必须被严格推导为仿射变换与下三角矩阵求解。说到底，架构设计就是在代数结构、算法表达力与硬件访存成本之间不断 **trade-off**。

## 背景

大模型的推理流程分为两个阶段：Prefill 和 Decode。你有没有想过，哪个过程硬件利用率更高？

答案显然是Prefill。Prefill是计算密集型，Decode是访存密集型，显然Prefill可以充分利用GPU的计算能力，Prefill效率更高。但是为啥呢？Prefill的本质就是批处理，通过把多个 Token 打包成矩阵乘法（GEMM），提升计算强度，分摊访问显存中权重的开销。这句话对么？对，但是不全面，没有提及KVCache，这正是大模型推理与其他推理过程的不同所在。

我们知道大模型推理过程中，显存数据主要分为3种：权重（固定大小）、KVCache（线性增长的*O*(*N*)）、激活值。

Prefill 的高利用率不仅来自多个 token 对模型权重的复用，也来自同一个请求多个 Q对同一批 K/V tile 的复用。Decode呢？每计算一个token，GPU 必须把模型的权重从显存里捞出来读 1 次；更要命的是，还要把显存里积累的所有 历史 KV Cache 全都捞出来读 1 次，导致计算单元白白浪费在等待访存上。

Decode阶段有没有可能做到分摊呢？vLLM引入了Continuous Batching,即从request维度的批处理变成了token维度的批处理，读一次权重可以处理来自不同请求的token；而PagedAttention的引入则是为了：按照token维度处理最好显存的分配也能按照token维度处理，否则的话，每个请求一开始就按照max\_length来申请KVCache会产生大量显存碎片，浪费显存。

除共享前缀外，不同请求的上下文是彼此隔离的，各自拥有独立的 KV Cache。这意味着，Continuous Batching 只能帮Linear/FFN层分摊模型权重的读取，却完全无法帮 Attention 层分摊历史 KV Cache 的读取。推测解码（Speculative Decoding）又在一定程度上解决了单请求Decode阶段KV Cache的访存开销问题，其本质是把Decode转换成微型的Prefill。

以上，如果上下文短没有问题，但是在动辄百万上下文的agent时代，会出现如下问题：

1. KVCache显存占用随上下文线性增长； -> 显存空间；
2. 每次Decode都要把所有的历史KV从显存加载到计算单元一次； -> 显存带宽；
3. 计算量随上下文线性增长；-> 计算量；

如今大部分的模型架构创新基本都是为了解决以上问题，目前业界有3种方案：

1. 稀疏注意力 DSA/SWA；
2. 压缩注意力机制 Multi-head Latent Attention/Latent Compression Attention；
3. 线性注意力机制 Linear Attention；

目前国内一线开源模型，除了DeepSeek、Tencent Hy,都是Linear Attention + Full/Sparse Attention的Hybrid架构，因此我觉得有必要深入学习下线性注意力机制。

> 当然还有一些其他方式，比如KV Cache量化、KV Cache跨层共享（DeepSeekV4.1 flash CED）、IndexCache索引跨层复用（Hy4 Preview）、Hierarchical Sparse Indexer。

## 从线性注意力到 KDA的演进

既然自回归的瓶颈在于 KV Cache 的线性增长，那很自然的想法：能不能把所有历史的 K 和 V 合并成一份固定大小的状态，让新来的 Query 不再苦哈哈地去遍历每一个历史 Token，而是直接与这个 *O*(1) 的状态进行交互。而这本质上就是RNN范式。

无论是哪一种线性注意力，其本质都是：把历史上下文，压缩进一个固定大小的状态矩阵 *S*∈ℝ*d**v*× *d**k* 中。Decode 时只需用 *o*=*Sq* 读出，从而实现相对序列长度 *O*(1)（常数为 *O*(*d**v**d**k*)）的显存占用、读取和计算量。但容量固定就意味着新知识会不断冲刷旧知识,而线性注意力演进的本质就在于如何更新这个固定容量的状态，为了能够更清楚的理解KDA（Kimi Delta Attention），我们需要把视角拉远，看看状态更新机制是如何一步步演进的。

![配图 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=53b713ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904DPYmIicibabloIJeiasDbmicic2Z0QFlqbgN1PLcaADPUzkFibg2cmf7qT1T52oXmJK4ya6yVYfvny0WOASILcdTIAzD1MsRQxMazQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 普通线性注意力

(基于[Transformers are RNNs, ICML 2020](https://arxiv.org/abs/2006.16236))

在标准的 Softmax 注意力中，第 *i* 个 Token 的输出计算如下（省略缩放因子）：

![O_i = \frac{\sum_{j=1}^i \exp(q_i^\top k_j) v_j}{\sum_{j=1}^i \exp(q_i^\top k_j)}](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5465813&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9043tkmRdSw3c2IQC9YBU4jwUiby22cfzoia5VyMB6ehkLopgHVShD4v6lBfnuGu2RxFGJMgTKI3icRibQTBseRPHQmwJnoB0ta4WD8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在自回归解码（Decode）时，这里的核心痛点在于：Softmax，即exp(*q**t**T**k**j*) 是非线性操作，必须先用Q与所有的K算出完整的注意力分数矩阵，才能去乘所有的*V*。（PS：这里说的是逻辑上，实际上FlashAttention可以通过online softmax + kernel fusion运算，不必完整物化分数）这意味着必须保留所有历史的 K 和 V，这就导致了 KV Cache 随上下文线性膨胀。

线性注意力的思路是：是不是可以用一个可独立作用于 *Q* 和 *K* 的特征映射函数 φ(·)（例如 elu(*x*)+1）来替代 Softmax。 公式就变成了连续矩阵乘法：

![O_i = \frac{\sum_{j=1}^i (\phi(q_i)^\top \phi(k_j)) v_j}{\sum_{j=1}^i \phi(q_i)^\top \phi(k_j)}](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0841295&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904U1wmfHGoHp7JFEVHol8cl4tpia3bAzt9Ejo0PLGx0hrylo0owEia4PicpibVneibTS1rfr7TVDd0ApricNMUczMXhEcyFvBxz3PaiaI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

由于 φ(*q**i*)*T*φ(*k**j*) 是标量，也等于 φ(*k**j*)*T*φ(*q**i*)，利用**矩阵乘法结合律**，可以先累加历史 value 与映射后的 key 的外积，再右乘映射后的 query：

![O_i = \frac{\left(\sum_{j=1}^i v_j\phi(k_j)^\top\right)\phi(q_i)}{\phi(q_i)^\top \sum_{j=1}^i \phi(k_j)}](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8e378d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904OicvGLPL4SSuv3q3ryCBtYzARtNd4Nh0gegOgiclqDaN89XTvNWBnKbXXS03lm20TbDYEJ9sTkSDTETeGxicF0tsFKyyWaNhKr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

此时，求和号里面的部分，就是两个独立于 *Q* 的固定状态。我们定义：

* 记忆矩阵：*S**i* = Σ**j**=1**i***v**j*φ(*k**j*)*T*
* 归一化项：*Z**i* = Σ**j**=1**i** φ(*k**j*)

可以看到，无论序列长度 *i* 增长到多少，状态 *S**i* 和 *Z**i* 的尺寸始终固定，且每步只需在上一时刻状态的基础上做一次加法更新。最终第 *t* 步的读取公式为：

![O_t = \frac{S_t\phi(q_t)}{\phi(q_t)^\top Z_t}](https://wechat2rss.bestblogs.dev/img-proxy/?k=d64baaab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904WhwYkxkrwLh4oAvAmM2f737FcQDX0caLBk1BgwfE7mNWDYVZI2tsjnmlmNEBbSribJw4NsendWfJDHUAYcs1YymBfMZqUlZL4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 去掉分母引入卷积

论文[The Devil in Linear Transformer](https://arxiv.org/abs/2210.10340)发现分母 φ(*q**t*)*T**Z**t* 可能很小，训练时梯度不稳定。直接去掉分母、在输出端做归一化。

> To avoid the unbounded gradients, we introduce NORMATTENTION, which gets rid of scaling over attention matrices while appending an additional normalization only after the attention layer.The choice of the normalization operator is unrestricted, for example, LayerNorm (Ba et al., 2016) or RMSNorm (Zhang and Sennrich, 2019) both serve the purpose.

分母被精简去掉了，原来要求 φ 恒为正，是为了让带分母的输出是合法的加权平均。去掉分母后，输出变成普通的线性组合 Σ**j***w**j**v**j*，负权重只意味着减去对应的 value，不再有这个限制。

![配图 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4763f68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904cuUFMsLeMMO3MxSaqQ4XKD2Oh2zQHGc0GbwZ8GKXdkOaWfkFRB3deNOAfuTb32JNDAROG2Og41IsDM9QH7TbrLI4x0sqtOjo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

线性注意力把历史上下文压缩进固定大小的状态，虽然避免了逐个访问历史 Token，但也可能在压缩过程中丢失细节，尤其需要额外加强对局部相邻 Token 的建模。为此，DeltaNet、GDN、KDA 等架构在投影后的 q/k/v 上加入一维因果短卷积（Causal Conv1d），先融合附近几个 Token 的信息，再进入全局状态的更新与读取。这套“卷积补充局部信息，线性注意力聚合全局历史”的组合，成为了这类架构中的常见设计。

这里千万不要被卷积这个名字吓到😓，其实说白了就是对qkv分别逐通道的、固定权重的滑动窗口加权求和。它和滑窗注意力都聚合局部信息，但注意力根据内容动态计算权重，短卷积使用训练得到的固定权重。

```
卷积输出 = SiLU(  
    前第3个token的qkv * conv_weight[:, 0]  
  + 前第2个token的qkv * conv_weight[:, 1]  
  + 前第1个token的qkv * conv_weight[:, 2]  
  + 当前token的qkv    * conv_weight[:, 3]  
)
```

所以普通 Decode 下，每个请求保留最近 `conv_kernel−1` 个卷积前的 qkv；卷积输出不写入 `conv_state`。缓存池 shape 为 `[num_cache_slots, 3 × num_heads × head_dim, conv_kernel−1]`，请求通过缓存索引找到自己的槽位。

> 论文[H3](https://arxiv.org/abs/2212.14052)、[Mamba](https://arxiv.org/abs/2312.00752)引入了卷积：[H3](https://arxiv.org/abs/2212.14052) 用 shift SSM 混合最近几个 token，[Mamba](https://arxiv.org/abs/2312.00752) 把它定型为 causal conv1d（kernel=4）加 SiLU。Yang 等人 2024 年的 DeltaNet 把这一做法用到 delta rule 线性注意力上，并对 q、k 做 L2 norm（取代 Schlag 等人 2021 年使用的 sum normalization）。这组操作取代了 φ，之后的 GDN、KDA 都沿用了它。L2 norm 的作用见 DeltaNet 一节。

去掉了分母，且非线性映射 φ 被前置的卷积和 L2 Norm 取代，那么全局记忆状态的更新与读取，就自然简化成了纯粹的累加形式：

![S_t = S_{t-1} + v_t k_t^\top,\qquad o_t = S_t\, q_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f43190e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904TlngFl75pyKnvVom7ZZZXWNR1uMpic9bib1INTrtSRdwWuBjaOxMkqjEo7OEqib1icSSxzKFrMRT3d5s9ic9BK041NBjd1DoRPJgk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

即 *S*← *S*+*vk**T*。这意味着，每个新来的 *v**t* 和 *k**t* 在完成当前的外积累加后就可以立刻丢弃，无需作为逐 token 的历史记录保留。后续读取依赖状态矩阵，而不需要随上下文增长的完整 KV Cache；前面的短卷积仍单独保留固定长度的、卷积前的 qkv 输入。

新 value 直接叠加在旧预测上。同一个 key 写两次，取出来的是两次 value 之和。没有任何遗忘机制，写错的、过期的信息会被毫无选择地塞进这个固定容量里，导致记忆很快饱和甚至数值爆炸。

### DeltaNet：写门与残差写入

(基于 [Linear Transformers Are Secretly Fast Weight Programmers, ICML 2021](https://arxiv.org/abs/2102.11174)与[Parallelizing Linear Transformers with the Delta Rule over Sequence Length, NeurIPS 2024](https://arxiv.org/abs/2406.06484))

> Delta rule 形式的线性注意力由 Schlag 等人（2021）提出，但只能逐 token 串行训练。Yang 等人（2024）用 WY 表示把连乘的 *I*-β*i**k**i**k**i**T* 压缩成低秩形式，设计出 chunk 并行算法，使 DeltaNet 可以高效训练并扩展到大模型规模，同时确定了短卷积、SiLU 加 L2 norm 的现代架构。

线性注意力只会累加。DeltaNet 的思路是：写入前先用当前 key 查一下状态里已经存了什么，只把想存的和已经存的之间的差写进去。

*S**t*-1*k**t* 是用 *k**t* 从旧状态读出的值，表示旧的状态中已经存在的关于当前token的信息，*v**t* - *S**t*-1*k**t* 就是写入残差。DeltaNet 引入写门 β*t* = σ(·) ∈ (0,1)（每个 head 一个标量，由 hidden state 计算而来），按比例写入这个误差：

![S_t = S_{t-1} + \beta_t\big(v_t - S_{t-1}k_t\big)k_t^\top](https://wechat2rss.bestblogs.dev/img-proxy/?k=fda0dfa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904cpfAlq7T1yqsibNe4g9hicGUdj9hSnJibiax1HzjyIPKudMCHI37bNlyOMWurIxHriawc6y7dkvttBWq31OM3cVvxVhdve5SgrZZk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整理成右乘形式，更容易看出它对状态做了什么：

![S_t = S_{t-1}\big(I - \beta_t k_t k_t^\top\big) + \beta_t\, v_t k_t^\top](https://wechat2rss.bestblogs.dev/img-proxy/?k=839821e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906JKnuDrNk9W2fRLf85owJkQoXY6ibIV00AOxswicXdMn3icrKDmwy4GdX6Pb7LA8mN3IVmUavlSRjsLsnfbYKceItXB8srITVLwU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里的核心在于转移矩阵 *I* - β*t**k**t**k**t**T*。由于 *k**t* 做了 L2 norm，这个矩阵保证了旧状态在传递时只能缩小或保持原样，（即旧状态在当前 *k**t* 方向上按 (1-β*t*) 的比例平滑收缩，而在其他正交方向上原样保留），从而避免了传统线性注意力中因 Key 范数过大导致的状态爆炸。

DeltaNet 的局限在于：当前更新保留了与 *k**t* 正交的方向，但这些方向不一定对应单个特征通道。如果相关方向长期缺少更新，过期关联就可能持续保留，增加记忆干扰；它缺少独立于当前 key 覆写的主动遗忘机制。

### GDN：增加遗忘门

(基于 [Gated Delta Networks, 2024](https://arxiv.org/abs/2412.06464))

> 遗忘门并非 GDN 首创。[RetNet, 2023](https://arxiv.org/abs/2307.08621) 用每 head 一个固定衰减，[Mamba2, 2024](https://arxiv.org/abs/2405.21060) 用每 head 一个随输入变化的标量，[GLA, 2023](https://arxiv.org/abs/2312.06635) 则用每 key 通道一个随输入变化的衰减。GDN 的贡献是把 Mamba2 式的标量门和 delta rule 结合起来，并让 chunk 并行算法仍然成立；后文的 KDA 则是把 GLA 式的通道门和 delta rule 结合起来。

在 Delta Rule 写入之前，先让整张状态矩阵乘以一个标量遗忘门 α*t*∈(0,1)（每个 Head 一个标量，广播到所有行、列）：

![\begin{aligned}
\bar S_t&=\alpha_t S_{t-1},\\
S_t&=\bar S_t+\beta_t\big(v_t-\bar S_t k_t\big)k_t^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=edb7651f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904WXFsDDfyaRQHIAweiaOnDBItoScvWZiay17RpI1C7p3RVsRiavk3cCBhxDDc6aKnqKKSB4U8ZE9TibpLc2Fx1rHBebYk3H91icCPQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先整张状态矩阵（所有方向上的记忆）都无差别地按 α*t* 发生衰减，然后按照上一节的Delta Rule写入。

这里的问题是：同一个 Head 的所有特征通道只能共享同一个遗忘速度 α*t*。这意味着，无论对应的内容是否重要，每一步都会按同比例变小。说白了，遗忘门的表达能力有点弱，那是不是可以把 α*t* 换成 *d**k* 维向量呢？

### KDA: By Channel的遗忘门

(由 Moonshot AI 在 [Kimi Linear, 2025](https://arxiv.org/abs/2510.26692) 中提出，GLM-5.3-Flash 也是用的KDA)

KDA 保留了残差覆写，但将遗忘门从标量升维成了 *d**k* 维向量。状态矩阵右乘对角阵 Diag(α*t*)，意味着第 *j* 个通道拥有自己专属的遗忘速度 α*t*,*j*：

![\begin{aligned}
\bar S_t&=S_{t-1}\operatorname{Diag}(\alpha_t),\\
S_t&=\bar S_t+\beta_t\big(v_t-\bar S_t k_t\big)k_t^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa9d4d94&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904f1E6wej7LJabz3DibR84UKHH85nCa6bIfDI6t3bibjOTkNSaksHbQh1IDrZTXpUkv3x7mCofSBHibz2H4e0kvY8Ton0iconIdltI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

即遗忘门从GDN `num_heads` 扩充到KDA `num_heads × head_dim`。

![配图 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=14045cc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904EL6icialcRn6tFC5uIpYIia2ibEz32vW3YSL2AXA90nobQCpkTwahSFlrM2v68BpmJouhWsLJwyEogd6KGgoZSt7tbZZVLbBqFFk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

聪明的你有没有想到：既然遗忘的维度可以从by Head 标量进化到by Head Channel,那有没有可能再进一步进化到S矩阵每个by Item的维度呢？即遗忘门进化到 *S* 矩阵的每一个元素（即 α*t* ∈ ℝ*d**v* × *d**k*），做逐元素衰减 *S*̄*t* = *S**t*-1 ⊙ α*t*，那表达力岂不是拉满了？

说白了，不是不想上清华，是表达力与并行效率的取舍, 代数结构决定并行上限，硬件成本决定表达力边界。每个元素独立遗忘当然可以定义，但每个 head 每个 token 的门值数量会从 `head_dim` 增加到 `head_dim_v × head_dim_k`，带来更高的门生成和数据读写开销。更重要的是，按key通道遗忘时，所有 value 行共享同一个右乘转移，整个更新仍具有对角矩阵加秩一修正的结构，可以设计高效的分块并行算法。任意逐元素遗忘通常不再保留这种共享结构，不能直接沿用同样的算法优势。这里后续会详细讲到。

| 机制 | ① 衰减 | ② 写入 | 遗忘粒度 | 每 token 门的 Shape |
| --- | --- | --- | --- | --- |
| 线性注意力 | *S*̄*t* = *S**t*-1 | *S**t* = *S*̄*t* + *v**t**k**t**T* | 无 | 无门 |
| DeltaNet | *S*̄*t* = *S**t*-1 | *S**t* = *S*̄*t* + β*t*(*v**t* - *S*̄*t**k**t*)*k**t**T* | 无 | β `[num_heads]` |
| GLA | *S*̄*t* = *S**t*-1Diag(α*t*) | 同线性注意力 | 每 head 每 key 通道 | α `[num_heads, head_dim]` |
| GDN | *S*̄*t* = α*t**S**t*-1 | 同 DeltaNet | 每 head 一个 | β、α 各 `[num_heads]` |
| KDA | *S*̄*t* = *S**t*-1Diag(α*t*) | 同 DeltaNet | 每 head 每 key 通道，即 *S* 的每一列 | β `[num_heads]`；α `[num_heads, head_dim]` |

> **旁注：RWKV 的路线**
>
> RWKV 不在这四档中间。RWKV-6 已经按通道衰减，但写入仍是 *S*← *S*Diag(*w*)+*vk**T*，同一个 key 上新旧 value 继续累加；GDN 相反，衰减是每个 head 一个标量，但沿 *k* 做残差覆写。KDA 把这两件事叠在一起：覆写来自 DeltaNet，按通道遗忘来自把 GDN 的标量 α 拆开。RWKV-7 也用了对角加秩一的转移，但抹除用的 key 可以和写入用的 key 不同，那是旁边的另一条演进线。

## 理解KDA：科学的假设

上一节把更新式收到了 KDA。下面以 GLM-5.3-Flash 使用的 KDA为例，展开状态如何维护、遗忘和覆写如何发生，以及训练和 Prefill 如何并行。

KDA中，每个请求的每一层、每一个Head 都会维护一个尺寸固定的矩阵——即全局记忆状态 *S**t*，专门用于存储当前请求的所有 Token 的上下文信息。

在每一层 KDA 进行前向计算时，模型会根据当前Token的Hidden State和对应权重，经过线性投影计算出用于提取信息的查询向量 *q**t*、作为寻址模式的 *k**t*、包含具体内容的 *v**t*，以及控制记忆更新的遗忘门 α*t*、写门 β*t* 和输出门 γ*t*。然后进行如下运算：

![S_t
= S_{t-1}\operatorname{Diag}(\alpha_t)
  +\beta_t v_t k_t^\top
  -\beta_t\,S_{t-1}(\alpha_t\odot k_t)\,k_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=35f7c1dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906RG1CCIZCaHaMZ7sTW6GQtib0zsob26tEWMha4pNVnYEfAPrYXsWTQKbtudJD0ME32LgEta8BfKglyXTCvV6c9riarheBKzWQOk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中：

* 遗忘门(Forget Gate) - *S**t*-1Diag(α*t*)

决定过去的隐藏状态 *S**t*-1 中，哪些信息应该被保留，哪些应该被遗忘。

* 写门 - β*t**v**t**k**t**T*

当前 Token 提供的新知识，准备写入到状态矩阵中

* Delta Rule Correction - -β*t**S**t*-1(α*t*⊙ *k**t*)*k**t**T*

要把经过衰减的历史状态中与当前 *k**t* 模式匹配的那部分旧内容给减掉，防止同一特征的重复写入，从而避免同一特征在长上下文中被重复累加而导致数值爆炸，赋予了状态矩阵精准覆写的能力。

![配图 4](https://wechat2rss.bestblogs.dev/img-proxy/?k=719ad78b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904wYWZ5X8PLUIa4tY3V7OAZSWMYY8TozCaJ6fPfYwSz0DRksGEka5d6dwmckmmBUXzQsibLdzBmicyMd5kGej39EZePQny1XVB94%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## RNN 范式的局限

如果KDA这条路走得通，上文所述的显存容量、内存带宽以及计算量随上下文线性增长的三个核心问题，也就解决了。

但是呢，众所周知RNN是有历史问题的，不然就没transformers什么事了。经典RNN的问题：

**固定大小的状态，怎么记住越来越长的历史？**

所有的历史被压缩到一个固定大小的矩阵中，必然会导致信息的有损压缩与丢失。随着上下文的变长，新 token 的信息会不断覆写、冲刷旧状态。这导致模型在处理长文本"needle in a haystack"任务，或需要精准回忆特定细节时，容易出现遗忘，精准召回能力降低。

门控和 Delta Rule 更新可以改善信息选择与写入方式，但不会让固定状态拥有无限容量。一种自然的折中是 Hybrid：让线性层承担低成本的历史聚合，让 Full/Sparse Attention 层保留更直接的历史访问通道。

PS：只要保留需要完整历史 KV 的全注意力层，这些层的 KV Cache 就仍随上下文长度线性增长；稀疏注意力减少的是访存量，KV仍全部保存。当然也有类似Sliding Window Attention、Compressed Sparse Attention、KVCache跨层共享，不过这些不在本文的讨论范围。

**时间维上的递归依赖，导致无法并行计算从而充分利用算力。如何高效训练和 Prefill？**

## 时序/因果并行

### 经典 RNN

经典 RNN 的更新为：

![h_t=\tanh(W_xx_t+W_hh_{t-1}+b)](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff1e0c3e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905ctib3WZoicgmWficCtnZnKepEET9icKkGxn67L96OQFibfCPDib59fkVXIVQGsmibSj1whjJwwo89lU6Q8LhJnIS9JfnP1xxz52z3wg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

即使 *x*1,*x*2,*x*3 都已知，计算仍然是 *h*0→ *h*1→ *h*2→ *h*3：可以提前批量算好所有 *W**x**x**t*，但计算 *W**h**h*2 必须先拿到 *h*2，不能只凭已知的 *x*3 直接得到。

![配图 5](https://wechat2rss.bestblogs.dev/img-proxy/?k=75392228&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907DxzOkB7yia4kRCw6WZusaoxoUoKQSYBmZk5coIvDnic790vfXdVCMibiaeoo7WYb07eibHv6icVIMyv7TMeVQYhj4t2wibpNBViczDwk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

把两步展开就更明显：

![h_2=\tanh\!\left(W_xx_2+W_h\tanh(W_xx_1+W_hh_0+b)+b\right)](https://wechat2rss.bestblogs.dev/img-proxy/?k=aae7b4ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9078NyD3QL4DX28VgNnKlIibr8q3ePKPVZ5fQRCrDicZ2nGyiafboU5ketJLbnQAuMM4Al9ctrgDOWJJ3mZfztzCXmn9hiaHpwyrSqc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

经典 RNN 将非线性嵌入了递归状态反馈链，使状态变换通常难以高效合并，因而难以沿时间维度并行展开。

![\tanh(x)=\frac{e^x-e^{-x}}{e^x+e^{-x}}](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d804798&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907JZxDIIodNWibM63BiaCaK7ESyAZJ3Bpzl07VqDbEbXIn0GQnfUJIiadEMRtpliaW6QNThjaj0k41Fx83FIPcPAkaqtAjibrpfe5RM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![配图 6](https://wechat2rss.bestblogs.dev/img-proxy/?k=43639a1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905Esic5E1LolwOfuyVaAnTUA2MdYXNLWAicekjuWt27ibkQYpzm2ReSbgStdQ3x9fiaW8qXZ3zawiaFIj9Aj9zQZSa1IEsnA2TJ6Uwo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### transformers attention 并行

考虑某一层，全部输入表示 *X* 已由上一层算好：

![Q=XW_Q,\qquad K=XW_K,\qquad V=XW_V,](https://wechat2rss.bestblogs.dev/img-proxy/?k=39d513de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905lviaCADWa6icGgiafmX6eOmiavUMf5rib16UuibInGmAd384g4LsYrjjlUPlvibtJjTrEduFbIPChDNeaq3TbIanKZAxpPendNt8pQs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![O=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V.](https://wechat2rss.bestblogs.dev/img-proxy/?k=54fdb6dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904ibUzqNYH8aDkt1JvTAyGMSJaS73licRt6kia0eMWuSgCyWe0qicQdeoYCnibxeohVA8QK6ibvIRHJtAYsYhic6LmH6pGylQNHdD3fvo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Softmax 按行计算，*M* 为因果掩码：允许位置为 0，未来位置为 -∞。

因果注意力的位置 *t* 输出为：

![o_t=\sum_{j\le t}a_{tj}v_j,\qquad a_{tj}=\frac{\exp(q_t^\top k_j/\sqrt{d_k})}{\sum_{r\le t}\exp(q_t^\top k_r/\sqrt{d_k})}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=88391a75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907hVcCBibBTySmdI26RecicVsHxtqChAEkS4IQ5IKs0uOqZqGVbxGNyod6h5RHSqmwj07VBVFLcdFiaKNqQLsylibcDicjr2YZb07RU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

注意右侧：有 *q**t*,*k**j*,*v**j*，**没有 *o**t*-1**。因此，计算 *o*3 不需要知道 *o*1,*o*2，各行可以同时开始。

这里同样存在非线性 softmax，却没有阻碍各行并行，因为它没有建立本层前一位置输出 → 本层后一位置输出的反馈链。标准 Transformer 的 FFN、归一化和残差也不引入这种沿位置的递归。

这就是与经典 RNN 的关键差别：

* **RNN：**

  后一个位置读取本层前一个位置刚算出来的递归状态。
* **Attention：**

  各个位置读取由当前层输入产生、已经准备好的投影。

因此，各个 Query 对应的注意力计算可以并行调度。Softmax 同样是非线性的，但它没有建立“本层前一个位置的输出到后一个位置输出”的递归链。

**因果掩码限制的是允许读取哪些信息，不是必须按照什么位置顺序执行。**实际 kernel 可以分块，不必显式保存完整 *T*× *T* 矩阵；它仍保留了这种位置间的并行机会。

### Linear Attention Chunk-Wise

回到 KDA，令状态矩阵 *S**t*∈ℝ*d**v*× *d**k*，*k**t*∈ℝ*d**k*、*v**t*∈ℝ*d**v* 为列向量，β*t* 为标量。我们将前面的 KDA 状态更新原公式拿过来：

![S_t = S_{t-1}\operatorname{Diag}(\alpha_t) + \beta_t v_t k_t^\top - \beta_t\,S_{t-1}(\alpha_t\odot k_t)\,k_t^\top](https://wechat2rss.bestblogs.dev/img-proxy/?k=3dcc6687&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904Oj4ubRUKBHnkrjCEWgiaaEiaHFOG4jYNNdQ1umG6xPXWWm5qyXsxcLx2q096McVIc26WRMEiaNShsrzFFCYpaJvhpEKlrGvLiao8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在矩阵运算中，α*t*⊙ *k**t* 等价于 Diag(α*t*)*k**t*。我们将带有旧状态 *S**t*-1 的项合并，提取公因式：

![S_t = S_{t-1} \underbrace{\Big(\operatorname{Diag}(\alpha_t) - \beta_t(\alpha_t\odot k_t)\,k_t^\top\Big)}_{T_t} + \underbrace{\beta_t v_t k_t^\top}_{H_t}](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bb79667&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906x8Ciaic4f65llsvGZM3bXYsREWT8m9sziacNryd5O1McZoWF4IXq6Ja3S7wESHV1iaPzw0AfOOYoB1iapYRibELXZlBA1odTUhgxps%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这样一合并，我们得到了一个关键的表达式：

![S_t = S_{t-1}T_t + H_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d3d44fc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906bQaemkoSlKqaOA8iaBq7L45vgicv1HnFTxcR7eA4icicnEKLcaETNBFpLIJYqYRZiamW9RaEQP3GhibQ2LM4Z1kyRb72noNABMUB4Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中 *T**t* 是记忆状态的衰减与修正变换矩阵，*H**t* 是当前 Token 带来的原始增量矩阵（未扣除残差的纯新增量）。

这步转化非常关键：虽然 KDA 包含了复杂的非线性门控、遗忘和纠错，但只要我们在当前步把由 *k**t*, *v**t*, α*t*, β*t* 构成的系数固定下来，新状态 *S**t* 相对于旧状态 *S**t*-1 的更新关系，就是一个仿射变换。更重要的是，*T**t* 和 *H**t* 可以由当前层已知输入准备好，不需要等待前置的递归状态 *S**t*-1 算完。即：准备工作并行做，状态按块顺序传。

> 数学中严格来说，*y* = *Ax* 叫线性变换，而 *y* = *Ax* + *b*叫仿射变换。因为我们的公式是 *S**t* = *S**t*-1*T**t* + *H**t*（多加了一个 *H**t*），所以叫它仿射变换。

已知一个 chunk 包含 *C* 个 token，其块末状态可以写成：

![S_{\mathrm{out}} = S_{\mathrm{in}}\mathrm{Transition}_{\mathrm{chunk}} + \Delta_{\mathrm{chunk}}](https://wechat2rss.bestblogs.dev/img-proxy/?k=813f9d3c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906dUzAiaY1k5ib3NS9FS2BV8yHnUHtw6Oho6iaVP6fY7NiauBKPGBVGjuI1nHKibuakNy8icpaeqNjlibZMFoalCq5rUH9SG7EjOSKkxw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里 Transitionchunk 表示整个块的状态转移，Δchunk 表示不含传入状态影响的块内增量；单 token 的原始写入仍记为 *H**t*。由此，我们可以并行计算每个chunk的Transitionchunk和Δchunk ，最后按顺序计算各个块的合并结果。

下面讨论的 Chunkwise 实现统一取 *C*=64，按三阶段执行：

| 阶段 | 主要工作 | chunk 之间的依赖 |
| --- | --- | --- |
| 1. 块内预计算 | 准备衰减系数，将块内残差依赖整理成下三角系统，计算与传入状态无关的辅助矩阵 （块内并行的逻辑后续解释） | 不同 chunk 可并行 |
| 2. 块间状态传递 | 用本块的传入状态修正残差，更新块末状态，并保存输出阶段需要的数据 | 同一请求内按 chunk 顺序递推 |
| 3. 块内输出 | 用已经准备好的块首状态和实际残差，计算各 token 的输出 | 不同 chunk 可并行 |

阶段 2 的并行度来自请求数、head 数和 V 轴分块；它保留了块间递推。阶段 1 和阶段 3 则能利用序列维度上的并行机会。这里的并行是2个维度的，块间和块内的：

* 宏观并行：状态更新是可组合的仿射变换：并行计算每个chunk的Transitionchunk，Δchunk
* 微观并行: 块内残差递推改写成下三角系统与矩阵运算

![U=(I+A)^{-1}BV,\qquad
W=(I+A)^{-1}BK_{\mathrm{in}},
\qquad
E=U-WS_0^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=383b7195&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906iaebySqjZLXXZpHcOlWSdQJK0WgW6JBG7ym9Usw0ArKA5MhTvI2tucGOc7zAdLwOJXoOnx03c1fNbd2icdia8zsZ5YwHZ9clpEg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

后文解释块内并行的逻辑，并推导这些辅助矩阵，并解释如何把大量块内运算转成矩阵乘法。

投影和门控可以包含非线性，关键不是整个模型是否线性，而是递归状态如何进入下一步更新，以及更新系数能否独立于该递归状态准备好。

### Rope Nope

实际上，这里的并行是有代价的。RNN 的状态递推本身通常就对输入顺序敏感：交换两个 token 的位置，会改变它们经过的状态和后续计算。但 Attention 的单次内容聚合并不直接表达位置关系：固定一个 Query，将其可见范围内的 Key、Value 成对重排，不改变这次聚合的结果。

有意思的是，KDA之所以能够同时获得O(1)显存/计算复杂度和并行，竟然都是靠从非线性到线性，我理解这里是存在表达方式与计算效率的取舍的。

* 获得 Chunkwise 并行：经典 RNN 的非线性状态反馈 → 对旧状态的线性／仿射更新
* 获得单步 Decode 相对上下文长度的 O(1) 状态存储与计算：  
  Softmax Attention 的非线性匹配 → 固定状态聚合与线性读取

这里需要说明的是：传统 RNN 因为非线性函数（如 tanh）的嵌套不可交换，天生保留了位置信息；但纯线性注意力（没有遗忘门）如果只做简单的状态累加（*S**t*=*S**t*-1+*v**t**k**t**T*），由于矩阵加法满足交换律，输入 [A, B] 和 [B, A] 得到的最终状态将完全一致，导致天然的位置信息丢失。如何把丢失的信息找回来呢？遗忘门， KDA论文中也提到：遗忘本身也是一种相对位置编码，一个token距离当前越远，经历的衰减次数越多，它的信号就越弱。也就隐式的注入了距离信息。

Softmax Attention的Causal Mask解决的是能不能看的时间边界问题。位置 99 和位置 1 对位置 100 来说都属于允许访问的历史，掩码会对它们都放行，但不会通过掩码值进一步表达相距 1 与相距 99 的区别。当然，在多层Causal Mask通过不同位置的可见前缀，间接让 `V`（以及 `K,Q`）获得了隐式的位置信息。但是这种隐式位置信息是有问题的：

1. 第一层是无序的，即Layer 1 的第 3 个位置无法区分 [A, B, C] 和 [B, A, C]。
2. 位置信息和语义信息纠缠；
3. 无法表示相对距离；

RoPE 是一种常用的显式位置建模机制,本质是用旋转的角度来代表 Token 的位置。以旋转前的列向量 *q**t*,*k**j* 表示内容投影，按位置分别旋转后：

![\widetilde q_t=\mathcal R_tq_t,\qquad
\widetilde k_j=\mathcal R_jk_j,](https://wechat2rss.bestblogs.dev/img-proxy/?k=2fe94e1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905PHGUvtEhpensHPIDpLQkxwolLCJ5TvyaY6qNANKL0okmhWf2hvmGKRYbQUzZRxkficmHpxtJEpZMOuZNCaMqMrnr2FwgFgVGs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![\widetilde q_t^\top\widetilde k_j
=q_t^\top\mathcal R_t^\top\mathcal R_jk_j
=q_t^\top\mathcal R_{j-t}k_j.](https://wechat2rss.bestblogs.dev/img-proxy/?k=3315d430&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905yT8YMH3uTAo0ynUKHjw9TlOkmKg3BSnuGPKrhrDrGj4Q4MRsRvCdibTSZlibIj3Flfwv1nuwRe0Z3aJV2Yjp075ibKQGomNNaKY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![配图 7](https://wechat2rss.bestblogs.dev/img-proxy/?k=c683ff9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907GeYCdiaqBlQbSeiaicf39EHGhFWfzF6JVYzNYHNxts6BFmMSmaoBvlqE3L7b59aBCibsJO5urPJVicyLz55cxddribvhfRc4UZHRp8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

使用标准 RoPE 时，上面注意力公式中的 *QK**T* 就替换为旋转后的 *Q*̃*K*̃*T*。相对位置 *j*-*t* 因而直接进入 Query–Key 打分；这让模型可以学习位置关系，但不保证距离越近，分数就越高。

相对于不使用显式位置编码的 RNN，采用 RoPE 的 Attention 增加了位置表示的计算与工程成本：

* 额外旋转运算。
* 位置与旋转系数管理。
* 长上下文适配。当使用范围超过训练时的位置范围，旋转频率、位置缩放等设置可能影响效果，需要相应的训练和验证，不能只扩大位置编号就假定能力自动延伸。

多层因果 Attention 可以通过不同位置的可见前缀，间接形成顺序线索，RoPE则显式的把相对位置直接纳入注意力计算，即将相对位置引入 Query–Key 打分；而 KDA 将顺序的影响体现在状态演化中，即便Chunkwise 并行执行，这种顺序关系也不会消失。因此，是否使用 RoPE，取决于整个架构已有的顺序建模机制，以及额外位置表示的实际收益与成本。下表对比几款模型的选择：

| 模型 | 模型结构 | 位置编码 |
| --- | --- | --- |
| **Kimi K3** | 93 层 = 69 KDA + 24 MLA。基本按每 4 层 3 KDA + 1 MLA 排列，末尾第 92、93 层都是 MLA。 | NoPE |
| **GLM-5.3** | 78 层全 DSA（MLA + indexer）。indexer 为 21 层 `full` + 57 层 `shared` | RoPE |
| **GLM-5.3-Flash** | 45 层 = 34 KDA + 11 DSA。每 4 层 3 KDA + 1 DSA，共 11 组，末尾再加 1 层 KDA | NoPE |
| **Qwen3.8-Flash-Next** | 48 层 = 36 GDN + 12 QSA。每 4 层 3 GDN + 1 QSA | RoPE |
| **Qwen3.8-Max** | 92 层 = 69 GDN + 23 Gated Attention。每 4 层 3 GDN + 1 Gated Attention，共 23 组 | RoPE |

![配图 8](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f89a2b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905GMmicRaVu2fnWsliaSUpVDHOc4r5trjGXeNib5ibvkvxQ1Sp7r5TPCbY0QyjZbEktg73uJxjdMTAIichsUNaibzfvmDgUwka1IZjUM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 从训练的角度理解演进

> [Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174) 从 fast-weight associative memory 的视角解释线性注意力：状态矩阵 *S**t* 不仅是随序列递推的隐藏状态，也可以看成一组在上下文处理中不断更新的快权重，用来存储从 key 到 value 的临时关联。[Kimi Linear](https://arxiv.org/abs/2510.26692) 延续这一视角，并进一步用在线学习、重建损失和快权重衰减统一解释 DeltaNet、Gated DeltaNet 与 KDA。
>
> From the fast-weight perspective, *S**t* serves as an associative memory storing transient mappings from keys to values. - 来自KDA章节：Linear Attention as Online Learning

### Memory As a Model

最基本的线性注意力通过外积将当前 key-value 关联写入状态，并使用 query 读取状态：

![S_t=S_{t-1}+v_tk_t^\top, \qquad o_t=S_tq_t.](https://wechat2rss.bestblogs.dev/img-proxy/?k=a56b4eb2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904Q3sASzahHBZC3A5Qiam12MgmXsSIicSdzIohVld7hmXlPicvqthyn34ZlpkwibZ3FIxxly91lokn0WJEq6ANW2yx6QBsbVdPEQIQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

与推理时通常保持不变的投影参数不同，*S**t* 会随 token 到来而不断变化；但它又像普通线性层的权重矩阵一样，通过矩阵乘法作用于输入。因此，从 fast-weight perspective 看，*S**t* 是一组随上下文快速更新的权重，也是一块动态的关联记忆。

在初始状态 *S*0=0 时，将状态递推展开：

![S_t=\sum_{i=1}^{t}v_ik_i^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=a16d0aca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9077KkNgr87edtNeQ1GMlUFDx9FlcmlspAMXN2Wic3GfvnzNKhMXJWzU5qxA44hFrplw6Eew0WtgZVjaCgpZ25n8fUfFwIr1jHmE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

若 *S*0≠0，右侧还需加上 *S*0，下面的读取式也相应多出 *S*0*q*。

用任意 query *q* 读取时：

![S_tq = \sum_{i=1}^{t}v_ik_i^\top q = \sum_{i=1}^{t}(k_i^\top q)v_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=56813be4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906XKichhSTzEmcia3X9sQW8gbnHUJw282XvVUfUgGic71ricp4JTKPJBLEDCSfiaBibKv4OeA1LSfESvlNVAQ7QeA35kId9bAUTTPQso%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中，*k**i**T**q* 衡量 query 与历史 key 的匹配程度，并决定对应的 value 被取出多少。因此，外积 *v**i**k**i**T* 可以看成向状态中写入一条 key-value 关联，而 *S**t**q* 则按照 key 匹配程度聚合历史 value。

既然 *S* 可以接受 query，自然也可以把一个 key 代入其中：

![Sk=\sum_i(k_i^\top k)v_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4281b15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904BMPymu6Q8RE71QUHibmvW4pnhQpNqrSNAG66uezRdU2mguKLJZCiagtUtpzKBtibqoN1sdHE17P6ibpe7GNV7MdBLxWPHPztBTcM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它表示当前关联记忆根据 *k* 召回的 value。于是，在写入当前关联 (*k**t*,*v**t*) 之前，可以把

![\hat v_t^-=S_{t-1}k_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=c854918e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905CnUpAy4kR1VEyuibXJ2g8oJKqCMY7BqL2L2E9xACQGrZRlP8LK1J5WvQib4GxZNibV5aCNC8JVx5icicnGB2p99ToVNHBv73amLnk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

解释为旧记忆对当前 value 的重建或预测。

### 损失函数

普通线性注意力无论当前关联是否已经存在，都会把 *v**t**k**t**T* 继续累加到状态中：

![S_t=S_{t-1}+v_tk_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=b07eebad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907eXUHTL6669LBDzKcybo4zt3NkVjaJ0G3HvgZbHR9InKxqSuaOZ6WhM3TX4Z95NGZKHe2HEt0icDerDWGtqiaicqB32c2DkfpYbM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先把状态在第 *t* 步的变化记为

![\Delta S_t=S_t-S_{t-1}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=16bb32b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907aiaqI2oibbeUYhMAibKpcujiaSL7KKAvicub7bEkoj1QGtun7o0tVwEBPbUtB9GH2JWvZknOuqIAmyHibWGIRBviauxCicA2ek278QQ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

普通线性注意力的外积更新意味着

![\Delta S_t=v_tk_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3307519&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907o8fbB8PXDQ12yngNWmiavAyg3iakGgc0O1WRDLl84K4bF4tq3yut7ibia37PiafLLCAbtmAdmT93Tpsfbiajy4wQj5gHsPvlI4I6JQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

根据梯度下降公式：

![\Delta \theta = -\eta \nabla L(\theta)](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d50fe84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905icSvfKNhPjMT3SLtNnjMf8FQJFAJy5jH0dBJXiaa0F50SwyENvBly0CCpEAxKHQKfEhIibTfg3Il9J3dLjOZqAk7ZNndgpr7H2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中：

**Δ θ**：参数变化量（有时也用 Δ *w* 表示权重 weight 的变化）。

**θ**（Theta）或 ***w***（Weight）：代表模型中的参数。

**η**（Eta）或 **α**（Alpha）：代表学习率（Learning Rate），控制步长。

**∇ *L*(θ)** 或 **∂ *L*∂ θ**：代表损失函数的梯度。

![\Delta S_t = - \eta \cdot \nabla_S \ell(S)](https://wechat2rss.bestblogs.dev/img-proxy/?k=25778671&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907TSanolrGbDjk0oNe2Pe2oTevGX6Ed8CX6utE1fgzC4GmOUaVktz9cSFmXlEQSwtEgBAzibDA173HOGrUku5efw1ruE4Uq9I8Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为了和普通线性注意力的更新对应起来，先取学习率 η=1。这样，我们需要的梯度就是：

![\nabla_S\ell_t(S)=-v_tk_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=d79279aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904UrvErYJc9g3QUvRUJMgRxoibpDFX3mt3OyDbMONaG1cecyiblXcHSxm6cxdIMCiagm5w8bXbZM6o2d3QgpPfjwDJKpQhqicBDf1A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

那对应的损失函数应该是：

![\ell_t^{\mathrm{corr}}(S)=-v_t^\top Sk_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0a111bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905Fr0xvuWktXLVueyWGItPz7RGLtPdXLNia7ibEicsgyic3vyCrvicSAQLuibHDZDEuL5pdCsiaEF5Bmic7MRAFgMyGMjiaicajXZenTrReo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

前面已经说过，*Sk**t* 是记忆根据当前 key 召回的 value，而 *v**t* 是我们希望记住的目标 value。因此，*v**t**T**Sk**t* 是目标 value 与召回 value 的内积。最小化它的负值，就是鼓励这个内积变大。但是实际上呢，我们的诉求是让召回的 value 接近目标 value，也就是让重建误差趋近于 0，而不是让上面的 Loss 一路降到 -∞。所以，有没有可能搞一个这样的损失函数呢？

### 重建损失函数

DeltaNet 将它改写为一个重建问题：把 *S* 看成从 key 预测 value 的线性模型，要求 *Sk**t* 尽可能接近 *v**t*。当前样本的回归损失为：

![\ell_t(S) = \frac12\|v_t-Sk_t\|_2^2](https://wechat2rss.bestblogs.dev/img-proxy/?k=67d1a16a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9042KwXKK9CjAiadFMQnDiamHDFZkVueZbCXyw3AUBG1C44Loy9s83xqqiaqK33rCuFjkPuBrKpqJAKwGcTsS8XOqYFZnPRotN0oFU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

根据链式法则：

![\qquad \nabla_S\ell_t(S) = (Sk_t-v_t)k_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=22599359&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906CnvwSxqZtZ3xtho6WbzyrzIQ6DaEsVnB4uURXe8BHUTA4ibuwAAE5aWoCTK5iaeuyiaCcGJ5bMfpIRKd7OKSDF6WCicCMy5gEVa4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以 β*t* 为学习率，对当前样本做一步梯度下降，便得到 Delta Rule：

![\Delta \theta = -\eta \nabla L(\theta)](https://wechat2rss.bestblogs.dev/img-proxy/?k=01f5c4d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9070icC9icUvDjIic7HAgVuEfLjbI2IL7xQ5IrLN8RvOhsLZLCY0LXelrmrnyqrBVazSyeqkSwb10FAiaemhb0OFAIWDN61mo2aEKU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![\begin{aligned} S_t &= S_{t-1} -\beta_t\nabla_S\ell_t(S_{t-1})\\ &= S_{t-1} +\beta_t \bigl(v_t-S_{t-1}k_t\bigr)k_t^\top. \end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=1bf7a03a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905EiaoL46l528SICkxhp5X0K9RY0CCznxGjic2BAlIOsrdMQ4qPfmDhG15yQicvRS3KSibVZbn1HH0EHuhV88eyEbZCofKnOL199IQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这说明，Delta Rule 不再把 *v**t* 原样累加进记忆，而是先检查旧记忆已经能够预测出什么，再写入尚未记对的部分。如果 *S**t*-1*k**t*=*v**t*，预测残差为零，就不需要重复写入。

将更新式右乘当前 key，可以更直接地看到这种纠错作用：

![S_tk_t = S_{t-1}k_t + \beta_t\|k_t\|_2^2 \bigl(v_t-S_{t-1}k_t\bigr).](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a0622d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906CUeQA5Zzwq29CUwibSicn7icSiadzgOTJxNBAs5OB9R2vd3oft3ut4TGFfPnAgSuhnrrQwHXnfs5nicshurGxKjqnH3rU0dIvEN90%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当 key 已归一化，即 ‖*k**t*‖2=1 时：

![S_tk_t = (1-\beta_t)S_{t-1}k_t+\beta_tv_t.](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6960bca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906jWXnnyickBz4y1So9TeKaCqibqb9RvBSVRNt9Nc0XX76yHpzJRHhTzWAyIRViaSiazsqmibqgF0U7FBCUCQiaRic6iaIMBS1wLhqgFls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

也就是说，更新后的预测会从旧预测向目标 *v**t* 移动。此时，0<β*t*<1 表示部分修正，β*t*=1 才表示在当前 key 上精确覆写。

需要注意，这并不是字典中互不干扰的独立槽位。对另一个 key *k*'，本次更新造成的变化为：

![(S_t-S_{t-1})k' = \beta_t \bigl(v_t-S_{t-1}k_t\bigr) k_t^\top k'.](https://wechat2rss.bestblogs.dev/img-proxy/?k=f52c9516&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904utL2vCnkvXUlE5cb2ZsL5Kqfj5QNOgQlFucWt8Uz8Tk7FEdLtQMkUYYV41HyAKPAl10hXGmKXB3CfXas4KyEh4quZOVFPw3M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因此，与 *k**t* 相似的 key 也会受到影响；只有与 *k**t* 正交的方向不会受到这次更新的直接影响。

### 从重建误差到正则化

前面，我们把关联记忆 *S* 看作一个在线训练的线性模型：每来一个样本 (*k**t*,*v**t*)，就根据重建损失更新一次：

![\ell_t(S)=\frac12\|v_t-Sk_t\|_2^2.](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce0596ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9067KFwlZr5Q37pj96cOLiad3pSSTVXmDNrmVe2jHoVIRkco9cvAQQoXEHVcCkpWrQvgxZ2thVqytTXl9EgR5RcgjicC8BTuA1ribQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

但重建损失只关心一件事：当前样本预测得准不准。

从训练的角度看，一个自然的扩展是：除了拟合当前样本，还对模型权重施加正则化约束，对较大的权重施加惩罚。在损失函数中加入 L2 正则项：*L**reg* = *L* + λ2 ‖θ‖2，其关于参数 θ 的梯度就是 ∇ *L* + λ θ。代入 SGD 的更新公式：

![\theta_{t+1} = \theta_t - \eta (\nabla L + \lambda \theta_t) = \theta_t - \eta \nabla L - \eta \lambda \theta_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd931b20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907pZJDYvM4PJ7PUpvSVxwtgHMLNEib9yQveJODXmicGUAOo5anPL97VQjJq6lQ9NYQ7NgRyicfjqpYEmbMSwQ70ZKnnprWPfE0ib1U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![\theta_{t+1} = (1 - \eta \lambda) \theta_t - \eta \cdot g_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d630f71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904RtHTEqPHz1MeQjBrT3hgcQowFDNAsf8mPXeIyq949beEicIz0R5mGNaRwboDTiaicjpcL81OibB53icptV4VqibENH3stO6PO6OLe0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*g**t*=∇ *L*(θ*t*) 表示当前数据损失的梯度。只有在 0<ηλ<1 时，1-ηλ 才是介于 0 和 1 之间的衰减因子；ηλ=0 表示不衰减，ηλ=1 表示将旧权重的直接项清零。不能仅凭加入了 L2 正则，就断言任意步长都会产生这种衰减。

据此，对重建损失直接加上 L2 正则项：

![\ell_t^{\mathrm{reg}}(S) =\frac12\|v_t-Sk_t\|_2^2+\frac{\lambda_t}{2}\|S\|_F^2.](https://wechat2rss.bestblogs.dev/img-proxy/?k=db6a2431&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904B0463NQdO8O74ia7ZOibcQ6ah82fy1RQqtibLRTl7QRXoT9PAicSQl3lHQkJeUcw51X2tWDIvCbZnMiaka9Ux9lhXXsickGKMLfXMM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以 β*t* 为学习率，在旧状态 *S**t*-1 上做一步普通 SGD，得到：

![S_t =(1-\beta_t\lambda_t)S_{t-1} +\beta_t(v_t-S_{t-1}k_t)k_t^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a619510&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9076IA8cJNfvmDeYibxkwP1glvqHDmzmrvG6sqibZFJyO07cvNEWCias7nnib1Bd3TgWNYoMQ0iaDVDy4yctliaeadhZaAX12TdwwJBkE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

令 α*t*=1-β*t*λ*t*（若要对应 0<α*t*<1 的遗忘门，需满足 0<β*t*λ*t*<1），则：

![S_t^{\mathrm{L2}} =\alpha_tS_{t-1} +\beta_t(v_t-S_{t-1}k_t)k_t^\top](https://wechat2rss.bestblogs.dev/img-proxy/?k=a148debe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904icGwiaj3FLzxOics0rXBCgGXzbN4ljSvicvm949zVVjJ1IMHIPwKZTRbS5Q3GOVbaOKXXdQgSxiazXTvxwgq1hrZKIxOjCTW9fWn4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看见没，1-ηλ 和 GDN 的遗忘门，在“缩小旧权重”这件事上具有相同的形式。把关联记忆 *S* 看作快权重，遗忘就可以理解为对快权重施加衰减。

但 GDN 还多了一处需要注意的设计：它先衰减旧记忆，再用衰减后的记忆计算重建误差，最后根据误差进行纠正：

![\begin{aligned} \bar S_t&=\alpha_tS_{t-1},\\ S_t&=\bar S_t-\beta_t\nabla_S\ell_t(\bar S_t)\\ &=\bar S_t+\beta_t(v_t-\bar S_tk_t)k_t^\top. \end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=88e9afa5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907D5U8olC3DIl3p1o82xtogDVyib4KoI3B8iaxYAO9D77Lnz3M9mDYngyU8HY2oIqx3t8Tycps1Q0Y4ytbMuo7Y9Gx7Gczmc4e0Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因而，GDN 可以理解为“先做快权重衰减，再做一步重建学习”。α*t* 控制旧记忆保留多少，β*t* 控制当前关联纠正多少。二者承担不同的角色，通常由模型根据输入生成，而不是必须满足某个固定的 α*t*=1-β*t*λ 关系。

## KDA具体实现

对 KDA 而言，Decode 与训练、Prefill 可以采用不同的执行计划：

* **Decode：**

  每次只来一个新 token，直接更新一次状态并读取输出，利用固定状态控制单步成本。
* **训练和 Prefill：**

  整段输入已知，可以提前准备更新系数，通过扫描或 Chunkwise 重排计算，提高吞吐。

在 vLLM v0.32.0 中，GLM-5.3-Flash 的 KDA 层按平台和 `additional_config.kda_prefill_backend`（`auto` / `triton` / `flashkda`，默认 `auto`）选择 prefill 后端：

| 平台 / 配置 | Prefill | Decode 与推测验证 | 内部 prefill checkpoint |
| --- | --- | --- | --- |
| CUDA SM90/SM10x/SM12x，bf16，`head_dim=128`，有界 gate，`auto` 或 `flashkda` | FlashKDA（`torch.ops._flashkda_C.fwd`，L2 Norm、门控、β 的 sigmoid 均在 kernel 内融合） | Triton `fused_recurrent_kda` | 支持：`num_prefill_checkpoint_blocks=1`，`prefill_checkpoint_alignment=16` |
| `kda_prefill_backend=triton` | Triton `chunk_kda_with_fused_gate` | Triton `fused_recurrent_kda` | 不支持 |
| ROCm | AMD 版 `chunk_kda_with_fused_gate` | AMD 版 `fused_recurrent_kda` | 不支持 |

每个请求的每个 KDA 层，都为各个 head 维护独立状态。下面以本文 GLM-5.3-Flash 的 q/k/v 等头数、等维度配置为例，展示全部 heads 合起来的逻辑形状。推测解码采用后文介绍的逐 token 状态快照路径：

| 状态 | 单份 Shape | 开启推测时的逻辑使用方式 |
| --- | --- | --- |
| `conv_state` | `[3 × num_heads × head_dim, conv_kernel − 1 + num_spec]` | 使用一条扩展窗口，根据接受长度选择其中的历史片段 |
| S(`recurrent_state`) | `[num_heads, head_dim, head_dim]` | 保存 `1 + num_spec` 个验证位置对应的状态快照 |

### Prefix Cache

然而理想很丰满，现实很残酷。如果每个请求只保存一份S(`recurrent_state`)，那Prefix Cache就没法做了,扔掉KVCache的成本是巨大的。(因此vLLM是默认开启了Prefix Cache的)

如果仍然每个block\_size保存一份，那Linear Attention节省缓存的效果可就大打折扣了～（显存容量不再是O(1), 显存带宽、计算量还是O(1)），这个如何是好？我们看看vLLM是怎么做的。

首先vLLM中Prefix Cache是以Block为单位的（默认block size 16），利用当前块内的Token序列以及前置块的哈希值，计算出一个唯一的 Hash Key。这种较粗的匹配粒度，经常被拿来与SGLang基于Token级别的 Radix Tree进行对比，虽然实际上几乎没什么影响。(关于prefix cache的基础知识可以参考vLLM官方文档[Automatic Prefix Caching](https://docs.vllm.ai/en/latest/design/prefix_caching/))

然后当前用到Linear Attention的开源模型基本都是Hybrid,这里要怎么设计呢？

#### KV Cache是如何管理的

vLLM 首先需要知道每一层的缓存长什么样，这由 `KVCacheSpec` 描述。同类型的层通常会产生相同的 spec。

但是呢，如果每层根据KVCacheSpec独立管理block table,即便KV cache显存在启动时已经预分配，请求运行时仍需为每层分别维护和分配Block ID，增加调度元数据与管理开销。那怎么办呢？

可以考虑相同的KVCacheSpec层放在一起管理，这便有了KVCache Group,一个KVCache Group对应一个block table，但是由于所有的Group共用一个BlockPool,这里的分配也要考虑不同Block的page size尽可能一致，这样可以有效的减少显存碎片。因此即便KVCacheSpec一致，也可能被分成不同的KVCache Group。

这里还有另外一种场景，比如MLA和Indexer生命周期一致，Spec类也都是MLAAttentionSpec，但是head\_size不一致，单层的page size也就不同。按 bf16、block\_size=64 算，MLA 每 token 1152B，一页72KB；Indexer每 token132 B，一页8.25KB。

怎么办呢？如果按上面的方式分成两个 Group，就要求两者的单层 page 相等。2个办法：

1. 把Indexer padding到跟MLA的page size一致，这样会造成非常大的浪费；
2. 调整Indexer的block size让其page size尽可能与MLA的page size差不多大，但是这样生命周期又不一致了。

怎么办呢？vLLM引入了一种特殊的KVCache Spec - UniformTypeKVCacheSpecs， 合并条件：block\_size 相同，且在注册表里属于同一个 uniform 基类。

```
KVCacheGroupSpec(  
    layer_names=[  
"model.layers.0.self_attn.attn",              # MLA  
"model.layers.0.self_attn.indexer.k_cache",   # Indexer  
"model.layers.1.self_attn.attn",  
"model.layers.1.self_attn.indexer.k_cache",  
        ...                                            # 共 61 × 2 = 122 层  
    ],  
    kv_cache_spec=UniformTypeKVCacheSpecs(  
        block_size=64,  
        kv_cache_specs={  
"model.layers.0.self_attn.attn":            mla_spec,  # 72 KiB  
"model.layers.0.self_attn.indexer.k_cache": idx_spec,  # 8.25 KiB  
            ...  
        },  
    ),  
)  
mla_spec = MLAAttentionSpec(block_size=64, num_kv_heads=1,  
                            head_size=576,          # kv_lora_rank 512 + rope 64  
                            dtype=torch.bfloat16)  
# 单层 page = 64 × 576 × 2B = 73,728 B = 72 KiB  
idx_spec = MLAAttentionSpec(block_size=64, num_kv_heads=1,  
                            head_size=132,          # 128 fp8 + 128/128 × 4B scale  
                            dtype=torch.uint8)  
# 单层 page = 64 × 132 × 1B = 8,448 B = 8.25 KiB
```

合并之后，这些层共用一张 block table，Group 的 page\_size\_bytes 是组内各层 page size 之和：

```
@property  
defpage_size_bytes(self) -> int:  
returnsum(spec.page_size_bytes for spec inself.kv_cache_specs.values())
```

也就是说，vLLM 的 CacheEngine 在向 GPU 显存池申请内存时，分配一个 block ID，直接包含了 61 个 MLA 页和 61 个 Indexer 页的存储位置，合计 61 × (72 + 8.25) KiB = 4,895.25 KiB ≈ 4.78 MiB。

![配图 9](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4b9f9c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907ia7LkCNtVYRbewNk8jVSNXfwkzEnEnaAJaKqHMZaWwWYOEiaISfociafBooS55WTbcUjRDvRPq3VmXhDLZP8GsuBicbNsuWJKNrE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### Linear Attention的Prefix Cache

讲完了 Group，再回到线性注意力。KDA、Mamba 这类层每层每个请求只有一份固定大小的 state，不随 token 数增长。要放进这套 Block 机制，即满足不同group page size一致的诉求，就需要让一份 state 的字节数等于attention 一个 block 的单层 page size。

> 这里解释下为什么让一份 state 的字节数等于attention 一个 block 的单层 page size？
>
> 以Qwen3.8-27B为例，它有一个 16 层 Full Attention KVCache Group，以及三个各 16 层的 GDN KVCache Group：
>
> * Attention KVCache Group每个Block：16 × Attention 单层页大小
> * GDN KVCache Group每个Block： 16 × GDN 单层存储页大小
>
> 所以最终保证：Attention 单层页大小 = GDN 单层存储页大小就好了。

这里到了GLM-5.3-Flash就有点复杂了，因为它涉及到上面提到的`UniformTypeKVCacheSpecs`。它的 KV Cache Group 划分如下（Group 由通用的 `_get_packed_kv_cache_groups` 生成）：

```
[  
# Group 0：MLA + Indexer，合成一个 UniformTypeKVCacheSpecs  11层MLA+Indexer  
    KVCacheGroupSpec(  
        layer_names=[mla.*, indexer.k_cache.*],  
        kv_cache_spec=UniformTypeKVCacheSpecs(block_size=640, kv_cache_specs={  
            mla.i:     MLAAttentionSpec(head_size=512, dtype=bf16),        # 640 KiB  
            indexer.i: MLAAttentionSpec(head_size=132, dtype=uint8,  
                                        tokens_per_state=4),               # 20.6 KiB  
        }),  
    ),  
# Group 1：Indexer 的 kpool tail 环形缓冲，每个请求固定 1 个 block，不参与 prefix caching  
    KVCacheGroupSpec(layer_names=[tail.*], kv_cache_spec=UniformTypeKVCacheSpecs(  
        kv_cache_specs={tail.i: CircularBufferSpec(block_size=ring)})),    # 无 MTP 时 ring=4，2 KiB  
# Group 2..：KDA 层，按一个 block 能装下的 state 数切成4组Group，[9，9，8，8]  
    KVCacheGroupSpec(layer_names=[kda.0, kda.3, ...],  
                     kv_cache_spec=UniformTypeKVCacheSpecs(kv_cache_specs={  
                         kda.i: MambaSpec(page_size_padded=MLA 单层 page)})),  
    ...  
]
```

KDA 的分组数来自打包规则：一个 block 要装下 11 层 MLA + 11 层 Indexer，共 `11 × 640 + 11 × 20.625 = 7,266.875 KiB`，能容纳 `⌊7266.875 / 640⌋ = 11` 份 KDA state，所以 34 层 KDA 切成 `cdiv(34, 11) = 4` 组，每组轮流取层，得到 `[9, 9, 8, 8]`。

![配图 10](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2739e6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907OtQ98IaNdiacSZpZaTR19g6e729tdB6xUo1B71qpoj90OuqynicwOd5oPd5ClK9sQ6Uv92z4Fy9AoBY2sS3GDaVKWaQO6YKWcA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以，其实最终是就得让一份 state占用的字节数等于一层MLA KV Block所占用的字节数。做法是把 attention 的 block\_size 放大，同时把 state padding到相同字节数。

1. GLM5.3 Flash MLA注意力层，每token占用字节数（单层）：

```
attn_page_size_1_token  
  = num_heads × (head_size + head_size_v) × dtype 字节数  
  = 1 × 512 × 2  
  = 1024 B
```

* `num_heads = 1`

  MLA 在 decode 时等价于 MQA，KV 只有一个 head，不随 TP 切分。
* `head_size = kv_lora_rank + qk_rope_head_dim = 512 + 0 = 512`

  GLM-5.3-Flash 的 MLA 是 NoPE 设计（`mla_use_nope = true`），没有 RoPE 部分。
* `head_size_v = 0`

  MLA 只缓存一份 latent 向量，没有单独的 V。
* dtype 是 bf16，2 字节。

> GQA的公式则为： num\_heads × （head\_dim + head\_dim\_v）× dtype 字节数
>
> DeepSeek V3或Hy4Preview带64维RoPE，`head_size = kv_lora_rank + qk_rope_head_dim = 576`，每token是1152B。

1. KDA 层一份 state 的字节数（单层、单请求、单卡、TP=1、num\_spec=0）

| 状态 | Shape | dtype | 字节数 |
| --- | --- | --- | --- |
| `conv_state` | `[3 × num_heads × head_dim, conv_kernel − 1 + num_spec]`  = `[3072, 3]` | bf16 | 18,432 |
| `recurrent_state` | `[num_heads, head_dim, head_dim]`  = `[8, 128, 128]` | fp32 | 524,288 |
| 合计 `mamba_page_size` |  |  | 542,720 |

1. 求 block\_size（`_align_hybrid_block_size`）

```
attn_block_size = kernel_block_alignment_size * cdiv(  
    mamba_page_size,  
    kernel_block_alignment_size * attn_page_size_1_token,  
)  
if cache_config.block_size < attn_block_size:  
    cache_config.block_size = attn_block_size  
    logger.info(  
"Setting attention block size to %d tokens "  
"to ensure that attention page size is >= mamba page size.",  
        attn_block_size,  
    )
```

```
block_size = kernel_block_alignment_size × cdiv(mamba_page_size, kernel_block_alignment_size × attn_page_size_1_token)  
           = 128 × cdiv(542720, 128 × 1024)  
           = 128 × 5  
           = 640
```

* kernel\_block\_alignment\_size 取后端支持的最小 kernel block 与用户配置 block\_size 中的较大者；对 MLA 混合模型，再与 128 取最大值，本例即 128。原因是 TRTLLM/FlashInfer 的 MLA decode kernel 要求物理kernel block 数按 128 / kernel\_block\_size 对齐，因此把 manager 的 block size 设为 128 的倍数，切成 kernel block 后仍满足这一约束。
* 之后还要按所有非 SSM 后端最小 kernel block 的最小公倍数（backend\_block\_alignment）再向上取整一次。本例中 Indexer 要求 index\_kpool × 32 = 128，640 已经是 128 的倍数，结果不变。
* 对齐 page size
* MLA 每个 Block 的字节数：`640 × 1024 = 655,360 B`。
* KDA 的 state 补齐到同样大小：`mamba_page_size_padded = 655,360 B`，大约多出 20.7% 的填充。

|  | 计算 | 结果 |
| --- | --- | --- |
| MLA 每 token | 1 × (512 + 0) × 2B（NoPE，没有 RoPE 部分） | 1024 B |
| KDA 一份 state | conv\_state `[3072, 3]` bf16 + recurrent\_state `[8, 128, 128]` fp32 | 542,720 B |
| block\_size | 128 × cdiv(542720, 128 × 1024) | **640** |
| MLA 单层 page | 640 × 1024 | 655,360 B |
| KDA padding 后 | `mamba_page_size_padded`  = 655,360 B | 多出约 20.7% |

这也是 hybrid 模型启动时 block\_size 经常被调到几百甚至上千的原因。TP 越小，每卡的 state 越大，block\_size 也越大。

| Group | 对应的 Spec 类 | `block_table`  shape |
| --- | --- | --- |
| **Group 0 (MLA + Indexer)** | `UniformTypeKVCacheSpecs` (`MLAAttentionSpec`) | `[max_num_reqs, cdiv(max_model_len, block_size)]` |
| **Group 1 (Tail Group)** | `UniformTypeKVCacheSpecs` (`CircularBufferSpec`) | `[max_num_reqs, 1]` |
| **Group 2~5 (KDA Group 0~3)** *(当 `mamba_cache_mode="align"`)* | `UniformTypeKVCacheSpecs` (`MambaSpec`) | `[max_num_reqs, cdiv(max_model_len, block_size) + num_speculative_blocks]` |
| **Group 2~5 (KDA Group 0~3)** (`mamba_cache_mode="none"`) | `UniformTypeKVCacheSpecs` (`MambaSpec`) | `[max_num_reqs, 1 + num_speculative_blocks]` |

分好 Group 之后，还要决定这些 Group 在物理显存里怎么摆。v0.31.0 及以前，GLM-5.3-Flash 没有复用通用的 Block-outermost 布局，而是专门定制了一套 Layer-outermost 布局；v0.32.0（[#57169](https://github.com/vllm-project/vllm/pull/57169)）删掉了这套定制逻辑，改用通用的 BLHNC（Block-outermost）打包布局（kpool tail 的 `KpoolTailBackend` 只声明支持 `BLHNC`）。先看旧布局：

![配图 11](https://wechat2rss.bestblogs.dev/img-proxy/?k=8385869b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904KbV9A1sibrFxMo45Qfo1YEKHEHH95l7aTsmKkchUNDficjP3tCCGna0t9n5jlfpOwDLIspIYG5BMFFic8RDnic1Fox48CmeayB94%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

之所以当初要定制，根本原因在于稀疏注意力层中Indexer和MLA Kernel各自有着严格的固定步长寻址约束：

1. **第一个 Kernel（DeepGEMM `paged_mqa_logits`，负责读 `Indexer Cache` 打分）**：  
   vLLM的KVCacheManager分配的1 个block包含 640个Token，经 4 合 1 压缩后在`Indexer Cache`中对应 160 个 Pool State（160 × 132 B = 20.625 KiB）。但 DeepGEMM 的`paged_mqa_logits`kernel只接受每页 32 或 64 个 State（SM120 上只有 64），所以实际按32个 State（对应 128 个 Token，占`32 × 132 B = 4.125 KiB`）一页加载。  
   因此，Indexer 无法直接使用 vLLM 全局那张 640-token 粒度的`block_table`，而是必须将每个`20.625 KiB`的大块切分为**5 个 `4.125 KiB` 的小页（`kernel_block`）**，并派生出一张**列宽翻 5 倍、128-token（32-state）粒度的专属细粒度页表 `kernel_block_table`**传给`paged_mqa_logits`。算子在内部循环中从`kernel_block_table`取出整数小页号k，按**`indexer_ptr + k * 4.125 KiB`** 寻址。
2. 第二个 Kernel（Sparse MLA，负责根据 Top-K 读 `MLA Cache` 算 Attention）：

   在拿到第一个 Kernel 筛出的 2048 个离散 Token 索引后，Sparse MLA 核函数将整个MLA Cache视为一张平铺的二维 Token 行表（每行代表 1 个 Token 的完整 KV，占 **`512 × 2 B = 1 KiB`**），通过 `block_table` 将逻辑 Token 位置重映射为全局整数行号r，在算子内部按 **`mla_ptr + r * 1 KiB`** 寻址。

在 `Layer-outermost` 下，由于同一层的各个大块在物理显存中紧挨着存放，相邻大块的间距就是该层自身的单块大小（Indexer 为 `20.625 KiB = 5 × 4.125 KiB`，MLA 为 `640 KiB = 640 × 1 KiB`），**天然就是这两个 Kernel 寻址步长的整数倍**（`block_table`中的大块 [0, 1] 只需简单乘以 5 就能展开为 `kernel_block_table` 中的 [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]），从而天然屏蔽了跨块步长对齐问题。但代价是：`Layer-outermost` 要求同一 Group 内的所有层必须拥有完全相同的page\_size步长，导致不得不为 GLM-5.3-Flash专门定制了一套 Layer-outermost 布局。

从长期维护与架构统一的角度出发，肯定是希望删掉这套定制逻辑，将 GLM-5.3-Flash 收敛到通用的 `Block-outermost`（块内紧凑打包）路径上。而在 `Block-outermost` 下，同层相邻两个大块之间夹杂着其他所有 21 层的数据，跨块间距统一变成了整块总大小`bytes_per_block`（原始有效数据之和为 `7,266.875 KiB`），原有的天然整除被打破。

因此，切到`Block-outermost` 就必须同时满足上述两个独立 Kernel 的步长整除约束：每个 spec 通过 `block_stride_alignment` 声明自己要求的块间步长：Indexer为一个 kernel block的 4.125 KiB，Sparse MLA 为一行1 KiB，`_get_kv_cache_bytes_per_block` 再把整块总大小 bytes\_per\_block向上对齐到 `LCM(4.125KiB, 1KiB) = 33KiB`的整数倍（即 7293 KiB），使相邻大块间距同时成为 DeepGEMM 小页（4.125 KiB）的 1768 倍与 MLA Token 行（1 KiB）的 7293 倍。在此基础上，Worker 侧的AttentionGroup只需在构建 Metadata 时，将block\_table中的每一个大块号b按跨步公式 `1768 * b + [0, 1, 2, 3, 4]`展开写入私有的 5 倍宽 `kernel_block_table`（例如大块 [0, 1] 展开为 [0, 1, 2, 3, 4, 1768, 1769, 1770, 1771, 1772]），而 Sparse MLA 则按 `7293 * b + off` 重映射行号，即可在不改动任何一行底层 CUDA Kernel 代码的前提下，完美实现跨层跳步寻址。`Block-outermost`的布局如下：

![配图 12](https://wechat2rss.bestblogs.dev/img-proxy/?k=63f4347c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906PYKjLicefEe1T60U28dn4ibo0BG3f7ibbIWoJc7ac4q2g6lfV5UAA6HUObzgNWSdvolhFGYbAPGrNLOL3ex53bd6ibS3iax7z3Qe0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同构模型所有层的单页page size相同，采用 Layer-outermost 即可使同层各块物理连续、单层步长天然对齐；而 Hybrid 模型包含多种单页字节数不同的异构缓存层（如 640 KiB 的 MLA、20.625 KiB 的 Indexer、2 KiB 的 Tail），采用 Block-outermost 将同一 block\_id 下不同大小的层在块内按真实字节数紧凑拼接，并统一对齐块级总步长（bytes\_per\_block），既能用同一套分块规划逻辑兼容任意异构层组合，又能保证单个 block\_id 对应一段物理连续的内存，从而满足按块分配与按块 RDMA 传输的需求。(虽然 KDA 与 MLA 之间由于 \_align\_hybrid\_block\_size 仍保持了单层 640 KiB 对齐，但 MLA（640 KiB）、Indexer（20.625 KiB）与 Tail（2 KiB）之间已无需单层大小相等)

#### S 到底存几份？

所以：S 到底要存几份？每 `block_size` 个 token 都保存一份 S 吗？vLLM 早期确实提供过这种 mamba\_cache\_mode="all" 模式，v0.32.0 彻底移除，`MambaCacheMode` 只剩 `"align"` 和 `"none"`。要知道，缓存块本身是受 LRU 管理的，随时可以淘汰，所以 "all" 模式真正致命的并不是长期占用显存，而是无效的显存写入与算力浪费——它要求算子在一次 forward 中强行导出并向 HBM 写入沿途每一个 block\_size 边界的中间状态，既拖慢了 kernel 执行，又把大量带宽浪费在了根本没人复用的中间状态上。

![配图 13](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9e82432&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907sY8WvHNvHdp6qFJbUV1TBr7VZ1FibyFia8KiaZtXjpTyPIOXCEtIgPe8dQa0K9hvJbicGBloRH4s5oEr14lRgPelmRzKtwibSdQx0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当前开启 Prefix Cache 后，hybrid 模型默认使用 `mamba_cache_mode="align"`。规则是：只保存每个 scheduler step 最后一个 token 的 S，且仅当该 token 位于 `i * block_size` 位置时，才将该 block 注册进前缀缓存。

**调度侧**：`Scheduler._mamba_block_aligned_split` 负责对齐每个 step 的结束位置与 `block_size`（640）：

1. 单步 token 预算充足时，在 last\_cache\_position 处截断：对于 2000 token 的 prompt，如果单步预算够大，既不能一口气跑完 [0, 2000)（否则唯一写出的状态落在 2000，连 1920 处的满块状态都没留存下来），也不会按 640 -> 1280 -> 1920 -> 2000 切碎成 4 个 step；而是只在最后一个可缓存的整块边界 last\_cache\_position = 1920（3 × 640）处截一刀：第 1 步直接运行 [0, 1920)，第 2 步运行剩余的 [1920, 2000)。第 1 步跨过的 640、1280 两个位置不分配物理 block，在 block table 中直接填 null\_block。（若算子支持 num\_prefill\_checkpoint\_blocks > 0 内部导出，则无需在 1920 处截断 step，可一步跑完 [0, 2000) 并由算子在内部将 1920 处的 S 写入预留 block。）
2. **单步 token 预算受限时，中间 chunk 向下取整到 `i * 640`（`aligned_end`）**

   如果当前 step 预算不足以算完整个 prompt，就把 chunk 长度截断为 640 的整数倍；如果剩余预算不足 1 个 640，本步返回 0 暂不调度该请求，避免写出非块边界的中间状态。

**显存侧**：按单个 KDA 层计算，`align mode` 状态块切换期间，每个运行中的请求会暂时同时引用 `2 + num_speculative_blocks` 个状态块，分别用于旧状态、新状态和推测解码。这里统计的是Scheduler 中该请求的 `req_to_blocks` 列表里的非null\_block条目数，也就是本请求仍然引用的状态块数，不包括已经释放本请求引用、但仍保留在缓存池中的历史 S 快照：

* 在同一个 640 块内推进时，通常直接在当前物理 block 上更新 S，不需要为每一步分配新 block。
* 切换到下一个状态块时，`MambaManager` 分配新的物理 block；Worker 在 forward 前通过 `preprocess_mamba` 将旧 S 拷贝到新 block，再在新 block 上继续计算，避免覆盖旧块中可复用的快照。在交接完成、安全释放旧块之前，当前请求会同时持有旧块和新块的引用。
* 更早、不再被当前请求需要的 block，由 `MambaManager.remove_skipped_blocks` 从 Scheduler 维护的请求 block 列表中移除，并以 `null_block` 占位，同时将对应物理 block 的 `ref_cnt` 减 1。**只有没有其他引用时，`ref_cnt` 才会归零。** 已注册hash的块ref\_cnt归零后仍可带着S和hash留在BlockPool的空闲队列中，供其他请求命中，也可按缓存淘汰策略被重新分配并覆盖。

```
请求 2000 token 的 prefill（block_size = 640，示意）：  
情况 A：单步预算充足（在 last_cache_position = 1920 处截断，2 步跑完）  
step 1 [0, 1920)      KDA block table: [null, null, B2]       640/1280 跨过不存，B2 存 S@1920  
step 2 [1920, 2000)   KDA block table: [null, null, B2, B3]   B2 留在池中可命中，B3 存 S@2000  
情况 A'：单步预算充足，且后端支持内部 checkpoint（v0.32.0 GLM-5.3-Flash 默认的 FlashKDA）  
step 1 [0, 2000)      KDA block table: [null, null, B2, B3]   kernel 内部把 S@1920 导出到 B2，B3 存 S@2000  
情况 B：单步预算受限（例如每步最多算 1 个 block，4 步跑完）  
step 1 [0, 640)       KDA block table: [B0]                   B0 存 S@640  
step 2 [640, 1280)    KDA block table: [B0, B1]               B1 存 S@1280  
step 3 [1280, 1920)   KDA block table: [null, B1, B2]         B0 摘除回池（带 hash），B2 存 S@1920  
step 4 [1920, 2000)   KDA block table: [null, null, B2, B3]   B1 摘除回池（带 hash），B3 存 S@2000
```

**命中侧**：`MambaManager.find_longest_cache_hit`**从右往左**查找，只取最后一个命中的 block，前面全部用 `null_block` 占位。因为线性注意力只需要断点处的那一份 S，前缀上的历史 S 没有用。Full Attention 层则正常从左往右匹配。两边命中长度不一致时，`HybridKVCacheCoordinator` 会循环取最小值，直到所有 Group 收敛到同一个命中长度。

所以这里其实这里可以看到，在开启Prefix Cache `align mode`下，确实可以只保留 2 + num\_speculative\_blocks（导出内部 checkpoint 的那一步再加 1）。其他的block释放回到BlockPool, 仍可能被命中，当然也可能因为显存不足而被驱逐。区别于full attention,请求未结束时，必须要确保所有的kv不被释放，即ref\_count>0。

PS：为了减少"为了保存可缓存的 S 而额外拆出来的分段"。比如，上面的例子：

* **不支持内部 checkpoint**

  `[0, 1920)`、`[1920, 2000)`，需要 **2 次 forward**。
* 支持且满足内部导出条件：`[0, 2000)`，只需 1 次 forward，同时保存 `S@1920` 和 `S@2000`。

不过，仔细想想这套大 `block_size`（640）+ 只在 `last_cache_position`（1920）存一份 `S`的解决方案其实不够完美。放到真实的在线业务中会遇到两个典型场景的痛点：

1. 长 System Prompt + 不同用户问题（共享前缀在中间分叉）：在单步预算充足的常态下，调度器只在整个 Prompt 的尾部附近last\_cache\_position（1920）截断并保存 `S`，中间跨过的 640、1280 全是 `null_block`。如果多个请求共享前 1300 token 的 System Prompt、后面接各自不同的用户问题，第一个请求在 1920 存下的 `S` 已经混入了它自己的用户问题，而中间 1280 处又是 `null_block`，后来的请求连一个整块都命中不了。
2. **Agent 多轮对话 / 相同请求重试（`block_size = 640` 匹配粒度太粗）**

   即便在尾部续写或重试的场景下，由于 `block_size` 从 16 膨胀到了 640，匹配粒度粗了 10 倍以上。任何不足 640 个 token 的短前缀、或者整块之后的尾部余数（如 2000 token 中的 `1920 ~ 2000`），都无法被缓存复用，必须重新做 Prefill 计算。  
   下面我们看看 vLLM 是如何依次解决这两个问题的。

#### 共享前缀分叉点（Marconi-style APC）

先看第一个问题：对于“一段很长的 System Prompt 后面拼接各自不同的用户问题”的场景，共享前缀在 Prompt 中间就结束了；第一个请求登记的尾部缓存点（1920）落在后面不共享的用户问题上，后来的请求命中不了。这就尴尬了——难道为了这个诉求，又要回退到每 `block_size` 个 token 都保存一份 S 么～

按照前面的例子：第一个请求到来时，系统确实不知道前面哪一段是公共的 System Prompt；但别忘了，Mamba 虽然只保存了 1920 处的 block、跳过了中间的 640 和 1280（填了 `null_block`），**Full Attention 却把 640、1280、1920 三个满块的 KV 和 hash 全都登记进缓存池了**。

![配图 14](https://wechat2rss.bestblogs.dev/img-proxy/?k=5384af09&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906caGOiblSQzDribIJicMiayMa6Kc1N1jq4hDODohAXpFyUOuz3ABqibxqOUb3WBZjRg1Y9hlac2M6yb3iaMdw4thEtrkXJopzABTmCY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

那完全可以利用Full Attention中的命中长度作为下一次的缓存边界，vLLM 借鉴了 Marconi 的思路：第一个请求不去猜，等第二个请求到来时，直接从 Full Attention 的命中结果里反推出公共前缀的分叉点，让第二个请求在计算时顺路把分叉点处的 `S` 存下来，供第三个及以后的请求直接复用。具体实现分为三步：

1. 第二个请求到达时，探测：`KVCacheManager.get_computed_blocks` 里，如果 full attention 命中的长度比 Mamba 长（多出的部分记为 `num_uncached`），就取最长的单组命中作为分叉点，记到 `Request.shared_prefix_boundary`：

```
  shared_prefix_boundary = num_new_computed_tokens + num_uncached
```

其中 `num_new_computed_tokens` 是所有 Group 对齐后的共同命中长度（此时被 Mamba 拖住，比如为0）。由于 Full Attention 在中间只按满块登记了 hash，中间分叉点天然落在 `block_size`（640）的整数倍边界上（若分叉恰好命中前序请求的尾部，则对齐到 `hash_block_size`）。

1. 第二个请求调度时，截断：轮到第二个请求执行时，`Scheduler._mamba_block_aligned_split` 会把 `shared_prefix_boundary` 加入强制停点列表 `stops`（默认对齐到 `block_size`，开启 `--enable-mamba-shared-prefix-checkpoint` 时支持停在块内细粒度分叉点），让当前 step 的 chunk 刚好在分叉点（junction）处结束，kernel 跑完自然就产出了该位置的S。
2. **保留**：`cache_blocks` 在登记缓存时会将该分叉点加入 `reachable_boundaries`（以及 `_cache_partial_tail_block` 的放行条件），确保即使开启了稀疏保留策略（`retention_interval`），这份特意在分叉点存下的S 也不会被当作普通中间状态跳过或丢弃。

![配图 15](https://wechat2rss.bestblogs.dev/img-proxy/?k=aaa71171&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FKVER9adz9045rl3OlY1yyaicuIP8tWVgOQkOibhLWoholRIvuAWQ9HyS8Bp3X3wQINuRPP6UKn0EicvNLzKOPIhsWq2icWsf0H60UqibKRPppcN0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

用前面的数字代入（block\_size = 640，未设置 `--prefix-match-unit`）：

```
请求 A：2000 token，一个 chunk 0 → 1920，再 1920 → 2000（FlashKDA 内部 checkpoint 时一步跑完）。只有 1920 处有 S。  
请求 B：和 A 共享前 1300 token。  
        full attention 命中 1280，Mamba 命中 0（640、1280 处没有 S）  
        → 整体命中 0，B 从头计算  
        → shared_prefix_boundary = 0 + 1280 = 1280  
        → B 的 prefill 截成 0 → 1280、1280 → ...，1280 处的 S 被缓存  
请求 C：和 A、B 共享前 1300 token。Mamba 命中 1280，整体命中 1280。
```

这个机制默认开启，B 自己吃不到收益，它负责为后来者把分叉点的 S 存下来。

#### 解决block\_size变大的问题

解决了中间满块边界（1280）和尾部满块边界（1920）的 S 留存问题后，再看第二个痛点：block\_size 从 64 变成 640，Prefix Cache 的block size的匹配粒度也就粗了 10 倍。即只有当两个请求的公共前缀长度至少达到 640 个 token（或 640 的整数倍）且完全一致时，才能命中一个完整的缓存块；任何不足 640 个 token 的匹配部分（或尾部余数部分）都无法被缓存复用，必须重新进行 Prefill 计算。这就不能像前面说的忽略了～

怎么办呢？其实也没那么复杂，原来计算hash的维度和block\_size是绑定的，那是不是可以将两者解耦：保持物理显存分配的 block\_size 不变，但引入更小、且能整除 block\_size 的 hash\_block\_size 作为哈希计算的步长（即一个物理块内包含多个哈希单元）。这样一来，即使最后一个物理块没有填满，只要它凑够了至少一个 hash\_block\_size，就可以用块内最后一个哈希边界的 hash 值将这个未满的物理块缓存起来——也就是所谓的 cache\_partial\_block（部分块缓存）。当然，受限于 CPU 哈希计算与块内查表的开销，以及底层算子的对齐要求，hash\_block\_size 也不能无限小。

**以下两个细粒度例子的配置假设：**物理 `block_size` 仍为 640，但显式设置 `--prefix-match-unit=64`，使 `hash_block_size = 64`。

![配图 16](https://wechat2rss.bestblogs.dev/img-proxy/?k=52c58cae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9071OR5IDGu6hfKTf2tBvFR81nZw3NzEquGQicKUtOsbichNicfcLohicMWSRtP648GHrmyO5xEvTcq1sNawb7r57UBLLGxUYPNfuhs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将这套细粒度哈希与 `cache_partial_block` 机制应用到前面说的**两种场景**中（同时还需要考虑 EAGLE/MTP 投机解码强制回退一个 `hash_block_size` 重算的要求），分别对应了调度器里的两个细粒度停点：

1. **Agent 多轮会话 / 相同请求重试（Prompt 尾部停点 `tail_boundary`）**

在这类场景下，复用边界就在上一轮 Prompt 的末尾。在上述`--prefix-match-unit=64`配置下，不使用内部 checkpoint 时，`Scheduler._mamba_block_aligned_split`会计算出 Prompt 尾部最后一个对齐`hash_block_size`（64）的位置`tail_boundary`：未开启 EAGLE/MTP 时，2000 token 对应 1984 = 31 × 64；若开启 EAGLE/MTP，由于匹配时会回退一个hash\_block\_size，这里会主动提前回退一格到 1920 = 1984 - 64。

```
   tail_boundary = (  
       get_mamba_prefill_checkpoint_position(  
           request.num_prompt_tokens,  
self.hash_block_size,  
self.use_eagle_block_drop,  
       )  
ifself.mamba_partial_cache_hit andnot use_internal_checkpoint  
else0  
   )
```

在上述未开启 EAGLE/MTP 的 64 粒度例子中，调度器在 `tail_boundary`（1984）处多截一刀，Full Attention 和 Mamba 都通过 `_cache_partial_tail_block` -> `cache_partial_block` 将未满块B3（以及 `S@1984`）注册在h31下。下一轮对话或重试请求到来时，就能直接命中到1984（并通过 Copy-on-Write 拷到私有新块继续往后写），把原本1920 ~ 1984的尾部余数也省下来。

若走 GLM-5.3-Flash 默认的 FlashKDA，由于支持内部 checkpoint（1984 - 0 是 16 的倍数），调度器不再多截这一刀：一次 forward 跑完 [0, 2000)，kernel 在内部把 `S@1984` 导出到预留 block，再由 `MambaManager._cache_partial_tail_block` 把该 block 按1984重新登记 hash。

1. **长 System Prompt + 不同用户问题（分叉点细粒度停点 `--enable-mamba-shared-prefix-checkpoint`）**：  
   回到前面的 Marconi 共享前缀分叉点场景：如果开启了 EAGLE/MTP（或前序请求留下了细粒度尾部），第二个请求在 Full Attention 命中到1280后，会被 EAGLE 退掉一个 `hash_block_size`（64），导致探测出的分叉点 `junction = shared_prefix_boundary` 落在了物理块内部的1216！
2. 默认情况下，Mamba 在中间只认640的整块边界，会把1216 向下取整到640，导致第三个请求只能命中640（因为 EAGLE 退了 64，白白丢掉 576 个 token）。
3. 开启 `--enable-mamba-shared-prefix-checkpoint`后，调度器的 `junction_stop` 不再向下取整到 640，而是直接停在块内的细粒度分叉点1216处；同时 `MambaManager._cache_partial_tail_block` 放行该分叉点，调用 `cache_partial_block` 将S@1216缓存下来，让第三个及以后的请求在1216处实现细粒度命中。

这里特别需要注意的是： “长 System Prompt + 不同用户问题”的中间分叉场景下，`--prefix-match-unit` 并不能让分叉点也按 64 细粒度命中。因为full attention下，只有尾部的block是允许cache partial的，中间部分仍然都满的，所以得到的junction\_stop也一定是block size的倍数。cache.enable-mamba-shared-prefix-checkpoint 只不过是缓解eagle/MTP的丢掉block带来的问题，只丢掉一个小的hash\_block\_size。

align模式下，因为 Prefill 可以一个大 chunk 跨过好几个 `block_size`，中间全填 `null_block`；但 Decode 是逐个 token 往前生成的，它必然会走到每一个 `i * block_size`（640）的边界。每当 Decode 跨过一个 640 边界时：

1. 刚填满的旧块会被注册进 Prefix Cache（以便多轮对话时连模型生成的回答也能作为下一轮的前缀命中）；
2. 为了不覆盖旧块里的快照，必须分配一个新物理块，并在下一步 forward 前通过 `preprocess_mamba`（`precopy_mamba_align_fused_kernel`）把所有层的状态S从旧块完整拷贝到新块，再在新块上继续原地更新。

这里的读写S会成为瓶颈，而且大量写S可能还会把缓存池里真正高频复用的 Prompt 缓存冲刷掉。为此，vLLM 又进一步演化出了两条优化路线：

* 稀疏缓存保留（`prefix_cache_retention_interval`）：过滤掉非必要的中间块注册，只保留 Prompt 尾部、Marconi 分叉点或指定大间隔的S快照，防止长 Decode 冲刷缓存池；
* ReplaySSM：在 Decode 阶段引入小环形缓冲区，缓存近期的递推输入，通常不逐步将完整S写回 HBM，而是在缓冲窗口满或需要保存 checkpoint 时 flush 写回，缓解 Decode 阶段高频写S的带宽瓶颈。vLLM 的 Mamba2 实现通过 `--use-replayssm` 开启，默认缓冲窗口为 16 步。

> **方法适用性不等于当前实现覆盖范围：**ReplaySSM 的“缓存输入并重放”和 RecoverSSM 的“保存验证窗口的修正量，接受后恢复并提交状态”，在方法上都可以用于 GDN 和 KDA；不能简单说 ReplaySSM“不适用于 GLM-5.3-Flash 的 KDA”。具体能否直接启用，要看 vLLM 是否已为该模型、kernel、后端和配置接入了相应实现。

![配图 17](https://wechat2rss.bestblogs.dev/img-proxy/?k=a58cf12f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907xDWKu3Slq4OL3R2ngRBfpswsnQXx45GibFVNm2c97xGCicuqAic6cfLOHzJNyQoVVmfIzuiclEQJWOFOhAtpIu9jGyTHTF3yyTEs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![配图 18](https://wechat2rss.bestblogs.dev/img-proxy/?k=d132af5f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907icRBr0caFMgjGqT4Bk3lnXQAqOA5WGbl1dIA4ocSZjLcp0HVJaq4ibPYxUndfbXiaxeYJWbfRnbXnqhd8ZwEeibSRufnPdPbYW5g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 推测解码：验证后如何恢复状态

线性注意力的推测解码与 Full Attention 差异很大：

Full Attention 的 KV Cache 和线性注意力里的 短卷积状态 conv\_state，存的都是各个 token 独立的向量（conv\_state 只需把滑窗拓宽为 conv\_kernel - 1 + num\_spec，把候选 token 依次追加在窗口末尾，下一步按 num\_accepted\_tokens - 1 偏移读取即可），被拒绝的 draft token 不会污染前面的历史状态。

![配图 19](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ad204a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906tKZOQtK7O03ENY2Iu0sOHKCBlDMUicVjAyYvibCvMYX8jUlibBGImAibb3bFDzy6lZowZ0ExDLuUqm7icvk22PYcboKmY6qNg6HYs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

唯独线性注意力的递归状态 S（recurrent\_state）：所有 token 都原地混合更新到同一个矩阵 [num\_heads, head\_dim, head\_dim] 中，一旦把最终被拒绝的 draft token 更新进去，历史状态就被不可逆地污染了。因此，默认方案必须为每个请求额外分配 num\_speculative\_blocks 个物理块，将每个候选 token 更新后的 S 分别落盘到不同槽位，以便拒绝采样后回滚到 num\_accepted\_tokens - 1 对应的干净状态。在已接入相应实现的模型中，也可以采用 ReplaySSM / RecoverSSM，在验证后仅提交接受部分的状态更新；GDN/KDA 都可以采用这些思路，但本文基准版本中的 GLM-5.3-Flash 尚未接入，不能将其当作该模型已有的默认路径（实现范围见上文标注）。

假设目标模型的状态已经处理到前缀 *p*。上轮采样得到了一个确定 token *x*0，但目标模型尚未把它作为输入执行前向；草稿模型又给出了 *d*1, *d*2, *d*3（num\_spec = 3）。这一轮目标模型的实际输入为：

```
[x0, d1, d2, d3]
```

处理 *x*0 的输出用于验证 *d*1，处理 *d*1 的输出用于验证 *d*2，依此类推；最后一个位置的输出可用于全部接受后的 bonus token。验证 kernel 为这四个输入位置分别保存状态：

| 状态列索引 | 本轮处理到的输入 | 保存的递推状态 |
| --- | --- | --- |
| 0 | *x*0 | *S**p*+1 |
| 1 | *x*0, *d*1 | *S**p*+2 |
| 2 | *x*0, *d*1, *d*2 | *S**p*+3 |
| 3 | *x*0, *d*1, *d*2, *d*3 | *S**p*+4 |

假设验证结果是 *d*1, *d*2 被接受，*d*3 被拒绝，并重新采样出修正 token *r*。本轮确认生成的 token 为 `[d1, d2, r]`，而本轮输入中真正有效并算完状态的恰好是 `[x0, d1, d2]`（共 3 个 token），因此下一轮应从 *S**p*+3 开始，把尚未输入过目标模型的 *r* 作为下一轮的第一个确定输入 *x*0'。换言之：采样出了 *r*，不等于目标模型已经计算并缓存了 *r* 的状态。

一般地，若接受了 *a* 个 draft token，还会额外采样出 1 个 recovered token（或全部接受时的 bonus token），因此：

![\mathrm{num\_accepted\_tokens} = a + 1,
\qquad
\mathrm{selected\_column} = \mathrm{num\_accepted\_tokens} - 1 = a.](https://wechat2rss.bestblogs.dev/img-proxy/?k=01202b05&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906eZ3rkwXHjFVpA57QoogE5HlfiazicV8aPTupsmbZDGvQb5ORGSEtoc55msoIIp61MNXUwg92nic7Mt191saribanSOv2xEPewmHA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在实现上，`spec_state_indices_tensor` 为每个请求提供一行物理 slot，形状为 `[num_spec_requests, 1 + num_spec]`，这些物理 slot ID 并不要求连续。例如：

```
spec_state_indices_tensor[request] = [41, 9, 72, 18]  
接受两个 draft（a = 2）：  
num_accepted_tokens = 3  
selected_column = 2  
下一轮初始递推状态 = state_pool[72]（即 S_{p+3}）
```

在没有跨块状态搬移的常规路径中（例如 `mamba_cache_mode="none"`，或 `align` 模式下仍在同一个 640 块内推进时），下一轮 `fused_recurrent_kda` 读取初始状态时直接使用：

```
column = num_accepted_tokens[request] - 1  
slot = spec_state_indices_tensor[request, column]  
S = state_pool[slot]
```

这一步直接通过索引偏移完成了逻辑回滚，不需要先把选中的状态从 `slot 72` 复制回固定的主槽 `slot 41`；随后 kernel 在片上以 `state_pool[72]` 为起点，按新一轮输入顺序重新从第 0 列（`slot 41`）开始依次覆写各状态槽，上一轮被拒绝分支留下的快照（`slot 18`）自然被覆盖。（仅当 `align` 模式下跨过 `block_size` 边界需要封存旧块时，`preprocess_mamba` 才会按 `num_accepted_tokens - 1` 将选中槽位的状态显式拷贝到新分配的块槽位中，并将 `num_accepted_tokens` 重置为 1。）

### KDA实现逻辑概述

```
α[c]  = exp(forget_log[c])                        # 遗忘门，每个 key channel 一个，∈ (e^{-5}, 1)  
β     = sigmoid(write_logit)                      # 写门，  每个 head 一个标量  
γ[c]  = sigmoid(output_b[c])                      # 输出门，每 head 每 channel，∈ (0, 1)
```

其中：

| 变量 | 计算公式 | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- |
| `qkv` | `hidden @ W_q` `hidden @ W_k` `hidden @ W_v` `SiLU(causal_conv1d(qkv))` | qkv权重都是:`[hidden_size, num_heads × head_dim]` conv权重:`[3 × num_heads × head_dim, conv_kernel]` | qkv都是`[num_sched_tokens, num_heads, head_dim]` |
| `β` 写门 | `sigmoid(hidden @ W_β)` | `[hidden_size, num_heads]` | `[num_sched_tokens, num_heads]` |
| `γ` 输出门 | `sigmoid(hidden @ W_γa @ W_γb)` | `[hidden_size, head_dim]` ，`[head_dim, num_heads × head_dim]` | `[num_sched_tokens, num_heads, head_dim]` |
| `α` 遗忘门 | `exp(forget_log(hidden @ W_αa @ W_αb))` | 同 `γ` 两段；另加 `A_log`、`dt_bias` | `[num_sched_tokens, num_heads, head_dim]` |

```
q, k = l2norm(q), l2norm(k)                       # 每 head 独立，沿 head_dim 归一化  
S  ← S ⊙ α                                        # 遗忘：按 key 列缩放  
Δv ← v − S k                                      # 残差  
S  ← S + (β · Δv) ⊗ k                             # 外积写入  
o  ← S (q · head_dim^{-1/2})                      # 读出，注意 scale  
o  ← RMSNorm(o) ⊙ γ                               # 输出，W_o[num_heads × head_dim, hidden_size]
```

`⊙` 广播在 V 轴上，只按 K 通道不同。GDN 和 KDA 的遗忘门都由当前 token 的 hidden 动态生成。关键区别是：GDN 为每个 head 生成一个衰减标量，而 KDA 为每个 head 的每个 key 通道生成独立的衰减系数。

关于遗忘门的处理逻辑这里需要详细说下：

```
x          = forget_b + dt_bias           # forget_b = hidden @ W_αa @ W_αb  
z          = exp(A_log) · x  
forget_log = lower_bound · sigmoid(z)     # 被夹在 (lower_bound, 0)  
α          = exp(forget_log)              # 被夹在 (e^{lower_bound}, 1)  
S          = S * α                        # 每步最多缩到约 0.67%，不会放大
```

| 步骤 | 计算公式 | 输入 Shape | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 加偏置 | `x = forget_b + dt_bias` | `[num_sched_tokens, num_heads, head_dim]` | `[num_heads, head_dim]` ，沿 token 广播 | `[num_sched_tokens, num_heads, head_dim]` |
| 按 head 缩放 | `z = exp(A_log) · x` | `[num_sched_tokens, num_heads, head_dim]` | `[1, num_heads, 1]` ，沿 token、channel 广播 | `[num_sched_tokens, num_heads, head_dim]` |
| 有界 log | `forget_log = -5 · sigmoid(z)` | `[num_sched_tokens, num_heads, head_dim]` | `lower_bound = -5` | 同输入，∈ `(-5, 0)` |
| 遗忘门 | `α = exp(forget_log)` | `[num_sched_tokens, num_heads, head_dim]` | — | 同输入，∈ `(e^{-5}, 1)` |
| 乘到状态 | S = S × α | `S[h,req] [head_dim, head_dim]` ；`α[num_sched_tokens, num_heads] [head_dim]` | — | `S[h]`  同输入；每列最多缩到约 `e^{-5}≈0.67%`，不会放大 |

`A_log` 每 head 一个标量；`dt_bias` 每 head 每 channel 一个。上表省略了 batch 维；当输入使用 `[1, num_sched_tokens, num_heads, head_dim]` 时，`A_log` 的广播形状才是 `[1, 1, num_heads, 1]`。`S`为每请求每 head 一张shape为[head\_dim, head\_dim]的recurrent\_state。

![配图 20](https://wechat2rss.bestblogs.dev/img-proxy/?k=103b2305&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9077kOy6m5bTwvCardibmOMibaUBgZibLmn5Z52HRXqbKLJPLva1dQ4Mwh4LRNe0zXodCKnsxRcY0XWOydPJM5nbQuTqKJnSVP96tA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

---

### vLLM中Decode的实现

#### 融合GEMM Proj

实现里 6 个投影合成一次 `in_proj_qkvbfg_a`。

| 步骤 | 计算公式 | 输入 Shape | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 融合投影 | `hidden @ W_qkvbfg_a` | `[num_sched_tokens, hidden_size]` | `[hidden_size, 3 × num_heads × head_dim + num_heads + 2 × head_dim]` | `[num_sched_tokens, 3 × num_heads × head_dim + num_heads + 2 × head_dim]` |
| split | 按列切开 | 上一行 | — | 见下表 |

| 张量 | Shape | 含义 |
| --- | --- | --- |
| `qkv` | `[num_sched_tokens, 3 × num_heads × head_dim]` | 尚未拆 q/k/v |
| `write_logit` | `[num_sched_tokens, num_heads]` | 写门 logit，**每 head 1 个数** |
| `forget_a` | `[num_sched_tokens, head_dim]` | 遗忘门第一段，**不按 head 切** |
| `output_a` | `[num_sched_tokens, head_dim]` | 输出门第一段，同样不切 |

#### GEMM：遗忘门、输出门升到 per-channel

| 步骤 | 计算公式 | 输入 Shape | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 遗忘升维 | `forget_a @ W_fb` | `[num_sched_tokens, head_dim]` | `[head_dim, num_heads × head_dim]` | `forget_b [num_sched_tokens, num_heads × head_dim]` |
| 输出升维 | `output_a @ W_gb` | `[num_sched_tokens, head_dim]` | `[head_dim, num_heads × head_dim]` | `output_b [num_sched_tokens, num_heads × head_dim]` |
| reshape forget\_b | view | `forget_b` | — | `[1, num_sched_tokens, num_heads, head_dim]` |
| reshape output\_b | view | `output_b` | — | `[num_sched_tokens, num_heads, head_dim]` |

#### 短卷积

通道维独立，所以把 q/k/v 在通道上拼起来做一次 causal conv，和三次分开数学等价。

| 步骤 | 计算公式 | 输入 Shape | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 合并 conv | causal conv1d, SiLU, kernel=`conv_kernel` | `qkv [num_sched_tokens, 3 × num_heads × head_dim]` | q/k/v 原始权重各为 `[num_heads × head_dim, 1, conv_kernel]`；合并后传给算子的权重为 `[3 × num_heads × head_dim, conv_kernel]` | 同输入 Shape |
| split | view | 上一行 | — | `q,k,v`  各 `[num_sched_tokens, num_heads × head_dim]` |
| 拆 head | view | 各投影 | — | `[1, num_sched_tokens, num_heads, head_dim]` |

卷积读/写 `conv_state`，decode 用 `causal_conv1d_update`，prefill 用 `causal_conv1d_fn`。

#### 门控变成 α、β（decode 在 kernel 内）

| 步骤 | 计算公式 | 输入 Shape | 参数 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 写门 | `β = sigmoid(write_logit)` | `[1, num_sched_tokens, num_heads]` | — | 同输入，fp32 |
| 遗忘 | `forget_log = lower_bound · sigmoid( exp(A_log) · (forget_b + dt_bias) )` | `forget_b [1, num_sched_tokens, num_heads, head_dim]` | `A_log [1,1,num_heads,1]` ；`dt_bias [num_heads, head_dim]` | `forget_log`  的 Shape 同 `forget_b`，值落在 `(lower_bound, 0)` |
| 衰减系数 | `α = exp(forget_log)` | `[1, num_sched_tokens, num_heads, head_dim]` | — | 每 head、每 key channel 一个，`(e^{lower_bound}, 1)` |

#### 递推核（每个 head 独立）

kernel 里还会对 q、k 做 L2 norm（`use_qk_l2norm_in_kernel=True`）。

| 步骤 | 计算公式 | 输入 Shape | 状态 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 归一化 | `q, k ← l2norm(q), l2norm(k)` ；`q ← q · head_dim^{-1/2}` | `q, k [head_dim]` | — | 同输入 |
| 遗忘 | `S ← S ⊙ α` | `α [head_dim]`  broadcast 到 V | `S [head_dim_v, head_dim_k]` | 原地 |
| 残差 | `Δv ← v − S k` | `v,k [head_dim]` | 同上 | `Δv [head_dim]` |
| 写入 | `S ← S + (β Δv) ⊗ k` | `β`  标量 | 同上 | 原地 |
| 读出 | `o ← S q` | `q [head_dim]` | 同上 | `o [head_dim]` |

逐 token 扫完后：

```
core  [1, num_sched_tokens, num_heads, head_dim]
```

decode（含推测验证）在各平台都走 `fused_recurrent_kda`；prefill 在本文配置下默认走 FlashKDA，强制 Triton 或不满足 FlashKDA 条件时走 `chunk_kda_with_fused_gate`（分块 + 门控 cumsum），见本章开头的后端表。公式同一套，只是执行计划不同；下一节按 Triton 路径展开。

#### 输出门 + 投回 hidden

| 步骤 | 计算公式 | 输入 Shape | 权重 Shape | 输出 Shape |
| --- | --- | --- | --- | --- |
| 门控 RMSNorm | 每 head RMSNorm，再 `× sigmoid(output_b)` | `core`  与 `output_b [num_sched_tokens, num_heads, head_dim]` | RMSNorm 的 `head_dim` 向量 | 同 `core` |
| 展平 | view | 上一行 | — | `[num_sched_tokens, local_projection_size]` |
| 输出投影 | `flat @ W_o` ，TP 时再 AllReduce | `[num_sched_tokens, local_projection_size]` | `[num_heads × head_dim, hidden_size]` （数学上；RowParallel 按行切） | `[num_sched_tokens, hidden_size]` |

### Prefill中的Chunk微观并行

本节以 Triton FLA 路径（`chunk_kda_with_fused_gate`）为讲解实现，取其 **chunk 长度 *C*=64（`FLA_CHUNK_SIZE`）、子块大小 16×16**。一般公式对任意 *C* 成立；FlashKDA 计算的是同一套代数，但它是独立的融合 CUDA kernel，tile 划分和中间结果的存放以其自身实现为准，不能直接套用这里的分块参数。

> 先约定一个 chunk、一个 head 内的记号。*S*0 是块首状态，*S**C* 是块末状态；*q**i*,*k**i* 均指短卷积及激活之后、已做 L2 归一化的向量，读出时使用 *q*̂*i*=*q**i*√(*d**k*)。本节的 *o**i*、*O* 只表示核心状态读出，尚未经过输出端的 RMSNorm、输出门和投影。定义逐通道的 log-gate 和块内前缀和：
>
> ![g_i=\ln\alpha_i,\qquad G_i=\sum_{t=1}^{i}g_t,\qquad G_0=0,
> \qquad
> D_C=\operatorname{Diag}(e^{G_C}).](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f5d933f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906ccxVr5mRPUvsfaFIPoZeqzQ4ZF0NKHIySW1OfHT7jQBQCXN4QOMpkV5Awy4CtwEPaLHCDAPudhPDBy7QgW5M8PCBrUOhjvyY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
>
> 对数和指数均逐元素计算，前缀和在每个 chunk 开头重新起算。α 连乘和 *e**G* 表达的是同一组衰减：
>
> ![\bigodot_{t=1}^{i}\alpha_t=e^{G_i},
> \qquad
> \bigodot_{t=j+1}^{i}\alpha_t=e^{G_i-G_j},
> \qquad
> \bigodot_{t=i+1}^{C}\alpha_t=e^{G_C-G_i}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=8863e23f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906yjhxNBk8jfXaApdlAcLWnOEI8chI104mjn4XYomDtw4icm5VD6e8ia1MZ3MbMoxARBppogGPsMFkadeyxXFHIibLQCxgROG2AQo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
>
> 上文已经给出三阶段执行方式：不同 chunk 的预计算和输出可以并行，同一请求的块间状态仍按顺序传递。切块本身并没有消除递归依赖，还需要把块内计算组织成适合 GPU 执行的运算。

在 Decode 阶段，每次只来一个新 Token，*S**t*-1→ *S**t* 的更新自然只执行一步。在 Prefill 阶段，一批输入已经给定；如果仍逐 token 执行状态更新，就会受到时间依赖的限制，主要计算也仍是矩阵与向量乘法、外积和归约，难以获得较大矩阵乘法的 Tensor Core 执行效率。

Chunkwise 重排把大量逐 token 运算转成矩阵乘法，使状态和输入能够被多个 token 复用，并增加时间维上的并行机会；同时也引入辅助矩阵和快照等开销。它不要求所有 token 的每一步都同时执行，最终收益取决于这些成本的平衡，需要结合实际 kernel 测量。

这里要算的不只是“这个 chunk 结束后，状态变成什么”，还要算“chunk 里的每个 token 分别读出什么”。因此，接下来的推导有两个目标：

* **块末状态 *S**C***

  传给下一个 chunk，继续维护历史记忆。
* **块内输出 *O***

  包含本 chunk 每个 token 在完成自己的更新后读出的 *o**i*，供后续的归一化、输出门和投影使用。

![o_i=S_i\hat q_i,\qquad
O=\begin{bmatrix}o_1^\top\\\vdots\\o_C^\top\end{bmatrix}\in\mathbb R^{C\times d_v}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c4683fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906nLs0HGqGSZhK4QofpicMEM9Ts2sXHoclacEozU4xt2Wyqujyzic4icNZKZFAStqDeTCpKOUAeSHVgiaJJibcT9b1PV7c2puZhb8UE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

只得到 *S**C*，并不等于已经得到了所有 *o**i*：第 *i* 个 token 需要读取的是自己的 *S**i*，不能统一拿块末的 *S**C* 来读。后面要做的，就是在保留原递推结果的前提下，把状态更新和逐位置读出都改写为下三角系统与矩阵运算，避免为计算输出而逐个生成完整的 *S*1,…,*S**C*-1。

上文中，我们已经得到公式：

![S_t = S_{t-1}T_t + H_t](https://wechat2rss.bestblogs.dev/img-proxy/?k=626f06d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904UwWdxSTVNcpLBycJNAOZ1fgQ3eqAIsicwapyhkOqcsibZXuWicvkaFdp3rwshpInIY12deEXUxaNJ7BcJQsl2bO89sbOcjsQJsk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

已知一个 chunk 包含 *C* 个 token，其块末状态可以写成

![S_C=S_0(T_1T_2\cdots T_C)
+\sum_{i=1}^{C}H_i(T_{i+1}\cdots T_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea33d1a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9071eVAOuOYQhiccOXRticm6VFvNCvTFLr98CfkafgEmSGc6zQ02TB50xxXNicGIJic7TrEzPZqHX7Ccf9W2LYvYNQvuqXO5VqDXpZ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

矩阵连乘按下标递增的顺序从左到右排列；当 *i*=*C* 时，空乘积为 *I**d**k*，因此最后一项就是 *H**C*。

![T_i=\operatorname{Diag}(\alpha_i)-\beta_i(\alpha_i\odot k_i)k_i^\top,
\qquad H_i=\beta_i v_i k_i^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d049dc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904zwmjvg3uPGC4nSicU0w0ibBHPlT5bG7ot2IbalMsvQm6qkqPSCl6QDG8lCtzpPfvrqM9xXpfQwaLURxicaJ6Hzo8eUjydKsibia5g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

缩写为：

![\mathrm{Transition}_{\mathrm{chunk}}=T_1\cdots T_C,
\qquad
\Delta_{\mathrm{chunk}}=\sum_{i=1}^{C}H_i(T_{i+1}\cdots T_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=906436bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904cgqCCGAicaa9xSr1Ey7HH62cIicR588BWOTmTrdOhwdbzqyRkklenTR0eyUCHRmI7C2FMqu6z2YCQnTmWRQBO5xMuXLecgkVDs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![S_C = S_0 \cdot \mathrm{Transition}_{\mathrm{chunk}} + \Delta_{\mathrm{chunk}}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a984b3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907LSibCia5xjicG8vLNJZicA5XNDWW17JNLyzJAI5XsU3dmm4kWI75PT9uH03VW5F3SVibGcrWhtNgiaHtCjVxhnBbBePnKEPAPc9tBs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这条公式把状态的来源分成了两条线：

* **块内新增的信息**

  本 chunk 的 value 写入后，经过后续 token 的变换，最终留下多少？这就是 Δchunk。

![\Delta_{\mathrm{chunk}} = \sum_{i=1}^{C} H_i \left( \prod_{j=i+1}^{C}T_j \right).](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e164f6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906bP3qx60EShgdmvnGIxweehs2PloBibogleroo5lLM8ialZ898s6TJOca9uuemxd9C7QBqh16t94IXDanbibKp2FwGqm9JZibj1XU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* **块外传入的信息**

  已有状态 *S*0 经过本 chunk 后，变成什么？这由 Transitionchunk 描述。

![\mathrm{Transition}_{\mathrm{chunk}}=T_1T_2\cdots T_C
=\prod_{i=1}^{C}\Big(\operatorname{Diag}(\alpha_i)-\beta_i(\alpha_i\odot k_i)k_i^\top\Big).](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd0576b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905BsicBTFQLsXU2SNHXwOlR10IwWicpgl1kLsU0nNvpBL1SwOnZYPDwqC0ACpnrxu0tZu2PrYVBaFOyhUicRyz0iaMyEQKOKLDf83E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因此，接下来按以下顺序推导：

1. 计算 Δchunk：它按定义不包含 *S*0，因此只追踪本 chunk 的 value 写入及其后续变换。
2. 计算 Transitionchunk，再拆成两部分：
3. a. *D**C* 遗忘门 α 对 *S*0 的直接衰减。
4. b. 本 chunk 各 token 的残差更新，对 *S*0 的进一步修正。
5. 把两条线重新合并，得到块末状态 *S**C*，用于块间传递。
6. 计算块内输出 *O*：复用前面求出的实际写入残差，把每个位置的 *o**i*=*S**i**q*̂*i* 整理成矩阵乘法，无须逐个生成完整的中间状态。

输出部分最终会得到：

![O=\underbrace{\hat Q_{\mathrm{in}}S_0^\top}_{\text{从衰减后的块首状态读取}}
+\underbrace{ME}_{\text{从当前及历史实际写入读取}}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=25de6728&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907tvZzbErBadwwgB3Iibgic1ZVwuichCN9CW1ibiaicqYqUfbPqPUBwthicxNLjegOLyOgCoia7rvtaojb70pQDckFFRK5rjZdiaGcczts0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里先记住各项的作用：*Q*̂in 是带上块首到当前位置衰减的 query；*E* 按行存放每个 token 的实际写入残差，已经包含写门 β；*M* 是包含对角线的下三角读取矩阵，保证每个 token 只读取自己及之前的写入。具体形式会在后面的“块内输出”中展开。

下面多次使用两条对角矩阵恒等式：

![\begin{aligned}
\operatorname{Diag}(\alpha_a)\operatorname{Diag}(\alpha_b)
&=\operatorname{Diag}(\alpha_a\odot\alpha_b),\\
k^\top\operatorname{Diag}(x)&=(k\odot x)^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2927438&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904u1BepBRiaRtibC4cI1CqKXIODzic9K0pdLgHYsbR538swwjlXk0Gp2ib7ILZlJqY1YfBEMYibCvibtEXibujPKwUWtic0lqBdPmmrszk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

只有对角衰减可以这样合并；一般的 *T**i* 不能交换顺序。

#### 计算 Δchunk

**1. 只考虑块内写入，重新表示每次写入**

**因为 Δchunk 不包含 *S*0，本节只计算块内写入的累积，不计入传入状态的影响。** 这等价于从零状态开始执行同样的更新，而不是要求实际传入状态为零。

先用四 token 的缩小示例展开：

![\begin{aligned}
\Delta_{\mathrm{chunk}}
&=
\underbrace{
\beta_1v_1k_1^\top\,
\operatorname{Diag}(\alpha_2)(I-\beta_2k_2k_2^\top)\,
\operatorname{Diag}(\alpha_3)(I-\beta_3k_3k_3^\top)\,
\operatorname{Diag}(\alpha_4)(I-\beta_4k_4k_4^\top)
}_{\text{Token 1}}\\
&\quad+
\underbrace{
\beta_2v_2k_2^\top\,
\operatorname{Diag}(\alpha_3)(I-\beta_3k_3k_3^\top)\,
\operatorname{Diag}(\alpha_4)(I-\beta_4k_4k_4^\top)
}_{\text{Token 2}}\\
&\quad+
\underbrace{
\beta_3v_3k_3^\top\,
\operatorname{Diag}(\alpha_4)(I-\beta_4k_4k_4^\top)
}_{\text{Token 3}}\\
&\quad+
\underbrace{
\beta_4v_4k_4^\top
}_{\text{Token 4}}.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee6bcf16&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9060tCiaXyv9OW4p2viaqtPfYdBZicXB0FAgeUmXy1gdRuHYK3dMojIMx7XdMH2eiajicYlvByZzVUUiarfsqUw1iclkEYO2ia1EAia9nXDg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将从零状态出发、只包含本 chunk 写入的状态记为 *S**i*loc，其中 *S*0loc=0，块末有 *S**C*loc=Δchunk。将对应的残差 value 记为 *u**i*：它用当前 *v**i* 减去此前块内写入产生的预测，再乘更新强度 β*i*，不包含实际传入状态 *S*0 的影响。包含旧状态影响的实际残差仍记为 *r**i*：

![u_i=\beta_i(v_i-S_{i-1}^{\mathrm{loc}}\operatorname{Diag}(\alpha_i)k_i),
\qquad
S_i^{\mathrm{loc}}=S_{i-1}^{\mathrm{loc}}\operatorname{Diag}(\alpha_i)+u_i k_i^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cd88e28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9057LbSWI8vbRCfhaUPljnia9Ix83CqTkkBa2qIWLW3dOia4IgZVXKPLANXpa7p7fTECMcKOOibroNT50qEjXctuzhHFygBnfQ0wIQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

从这个纯衰减 + 残差写入的递推展开：

![\begin{aligned}
S_1^{\mathrm{loc}}&=u_1k_1^\top,\\
S_2^{\mathrm{loc}}&=u_1k_1^\top\operatorname{Diag}(\alpha_2)+u_2k_2^\top,\\
S_3^{\mathrm{loc}}&=u_1k_1^\top\operatorname{Diag}(\alpha_2)\operatorname{Diag}(\alpha_3)\\
&\quad+u_2k_2^\top\operatorname{Diag}(\alpha_3)+u_3k_3^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=15760946&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904c6v5P0gKh9micIkj4kmAvdRuI7akZfm3hOEx9GXQMxdh1ytOVoAuqTicoua3LL6HRr44ibcxDiclrN4395xiacxhFgOzrrnJibXATI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

推广到任意的 *i*，即在 token *i* 已完成衰减、尚未写入时，

![\begin{aligned}
\bar S_i^{\mathrm{loc}}&=S_{i-1}^{\mathrm{loc}}\operatorname{Diag}(\alpha_i)\\
&=\sum_{j<i}u_jk_j^\top\operatorname{Diag}(\alpha_{j+1})\cdots\operatorname{Diag}(\alpha_i).
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=605b3ec4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905gfd0HNjA0Y0DjxqPAWuU2xLRxIXCelQJSqUibqtmGMVa5BoZZPaKsK10By28p4azvcqJNBktCtg9BrePoLd5yLDmO5ibue0hXI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**2. 从当前读取推导 *A**ij***

历史 token *j* 对当前局部读取 *S*̄*i*loc*k**i* 的贡献为

![\begin{aligned}
u_jk_j^\top\operatorname{Diag}(\alpha_{j+1})\cdots\operatorname{Diag}(\alpha_i)k_i
&=u_j\left[
\left(k_j\odot\bigodot_{t=j+1}^{i}\alpha_t\right)^\top k_i
\right].
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d5abe4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904GicDddIIfz6DlvZjbD4wY5pv1b36iclvbUbuBLh9ZaHlFI79GseibAgDatty8oZwJSxibanOpSyjJyII6qHwSYR2ZcjrD3H4Mbwk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

中括号里是标量，表示历史 key 衰减到当前读取位置后，与当前 key 的对齐程度。把所有历史贡献相加，再代入残差定义：

![u_i=\beta_i v_i
-\sum_{j<i}\left[
\beta_i k_i^\top\left(k_j\odot\bigodot_{t=j+1}^{i}\alpha_t\right)
\right]u_j.](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c3815b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906gGz9633eNica3fCyMDlNRa2Eibnibw34jZeicicJFFgdopDWMnHwrtSUHKY6HT3r3BNWZ7NnoFjeticFmHicicIBT7yEhS0YDxjNa0Zg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

现在才把中括号里的系数命名为 *A**ij*：

![A_{ij}=
\begin{cases}
\displaystyle\beta_i k_i^\top\left(k_j\odot\bigodot_{t=j+1}^{i}\alpha_t\right),&j<i,\\[4pt]
0,&j\ge i.
\end{cases}](https://wechat2rss.bestblogs.dev/img-proxy/?k=12e76cde&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905cELjXJKicI6ibh78ibqJQyOUVaE9qXdMvWC2aic9ou5w7NKrMVVgLNM2ia8Uu5aO8AZPCMzEaQiaXbHAxDFoZECYYKOhib2G6P3ppc8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*A* 是一个**记录“前面的 token 对当前 token 有多大预测贡献”的系数矩阵**。于是

![u_i=\beta_i v_i-\sum_{j<i}A_{ij}u_j.](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a6fa3bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904Gu3kjHn9MEqT8iaswrnP7sbfVpVVfib5pm8TFgp9T9ibvzQr9vjP7jQ2rJOXPEPiaMmFIiau8NBC65cXgIffPKOhcU2OhUeJjaXpc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里有三个容易混淆的细节：

* 衰减从 *j*+1 开始，因为 *u**j**k**j**T* 是在 token *j* 自己的衰减之后才写入的。
* 衰减包含 *i*，因为 token *i* 先衰减，再读取历史状态。
* 系数乘当前的 β*i*，而不是再乘一次 β*j*；历史更新强度已经包含在 *u**j* 中。

*j*≥ *i* 时置零来自因果顺序，不是对 key 正交性的要求。

**3. 把递推整理成单位下三角系统**

为便于展示，下面用四 token 的缩小示例（*C*=4）：

![\begin{aligned}
u_1&=\beta_1v_1,\\
u_2&=\beta_2v_2-A_{21}u_1,\\
u_3&=\beta_3v_3-A_{31}u_1-A_{32}u_2,\\
u_4&=\beta_4v_4-A_{41}u_1-A_{42}u_2-A_{43}u_3.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=22bca953&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904SuflyshCKwezj0pNC8tChic7hiahyCQK9biciaFiclMZ4JyZwBMN8P2WKjY1iczP9ENDx9rhTnmjianvwgiaygk68sKL8HefkCz8OktM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

把所有 *u* 项移到左边，并把列向量的转置按 token 排成行，定义

![U=\begin{bmatrix}u_1^\top\\\vdots\\u_C^\top\end{bmatrix},
\qquad
V=\begin{bmatrix}v_1^\top\\\vdots\\v_C^\top\end{bmatrix},
\qquad
B=\operatorname{Diag}(\beta_1,\ldots,\beta_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=a25fce61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9074TTSsQCs9PUl2PZMuQFGPrEicaC1iaxCmnMQJJa7kROq98tibo11yBTAKbBicjFJYKI1koUGcKX3pORtDEpiaKttuDggSwWAbhBjM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

上述四条方程就变成

![\underbrace{\begin{bmatrix}
1&0&0&0\\
A_{21}&1&0&0\\
A_{31}&A_{32}&1&0\\
A_{41}&A_{42}&A_{43}&1
\end{bmatrix}}_{I+A}
\begin{bmatrix}u_1^\top\\u_2^\top\\u_3^\top\\u_4^\top\end{bmatrix}
=\begin{bmatrix}\beta_1v_1^\top\\\beta_2v_2^\top\\\beta_3v_3^\top\\\beta_4v_4^\top\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=bcd45888&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9070gBXZZteHhn9dOEfQPCzlgoYicGZ48s1hQjM5Ff0X0kHdA2gF0f9IibfeFLQJHJxawrDldCO3UJPQCOIBQrpmF04L4JTmibmya8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因此，对任意 *C* 都有

![(I+A)U=BV,\qquad U=(I+A)^{-1}BV.](https://wechat2rss.bestblogs.dev/img-proxy/?k=970028a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904h3bVkdibKF7OjWfewueK7bibF0tDCtsMEvsib6HUTEYCTB4QibN99M42RJte8c6RmOGDXPKyFl8a8g4v9XpLygTZbfczjbZUfXrA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对角线上的 1 来自每行自己的 *u**i*；严格下三角的 *A* 则记录对历史残差的依赖。*I*+*A* 对角全为 1，所以总是可逆，不要求 key 之间线性无关。

写成逆矩阵是数学表达；实际计算可以直接解单位下三角系统，也可以先得到逆矩阵，再与右端相乘。两种方式求解的是同一个关系。

**下三角系统仍有依赖，为什么这样改写能更快？**

单纯写成 (*I*+*A*)-1 并不会让依赖消失。如果仍按行直接前向代入，就仍有逐行依赖。工程上的做法是进一步分块：小块内部保留短递推，跨子块的合并则尽量改成矩阵乘法。

令 *L*=*I*+*A*，把它分成两组 token 对应的块：

![L=
\begin{bmatrix}
L_{11}&0\\
L_{21}&L_{22}
\end{bmatrix},
\qquad
L^{-1}=
\begin{bmatrix}
L_{11}^{-1}&0\\
-L_{22}^{-1}L_{21}L_{11}^{-1}&L_{22}^{-1}
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=59bdd097&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904Zt944Yuf84agpiaDJia8sD2oDibOYVKEBbcGuILXECa1NahS3d9ZUKNkHKwpjZ2IoJ09SWkpKWvibsuXJqftUicnC2Ezoib4p8644w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*L*11-1 和 *L*22-1 可以独立准备；两者就绪后，左下角通过矩阵乘法合并。这个公式可以递归应用，将长的逐行依赖拆成短的子块递推和若干矩阵乘法阶段。

本文核对的 vLLM Triton [solve\_tril 实现](https://github.com/vllm-project/vllm/blob/v0.32.0/vllm/third_party/flash_linear_attention/ops/solve_tril.py)使用 16×16 子块，并提供合并到 32×32、64×64 等尺寸的路径。子块内部仍有循环，跨子块部分使用矩阵乘。

得到 *R*=(*I*+*A*)-1 后，可以通过矩阵乘法计算 *U*=*R*(*BV*)，后面计算旧状态修正方向 *W* 时还能复用同一个 *R*。收益来自子块和 chunk 间的并行、矩阵乘法的数据复用，以及求解结果的复用；求逆和保存辅助矩阵本身也有成本，chunk 大小需要结合硬件和精度选择。

**4. 把每次残差写入送到块尾**

求出的 *u**i* 对应写入时刻。它在块末展开式中的对应项，还需要包含写入之后的衰减。定义

![k_{g,i}=k_i\odot\bigodot_{t=i+1}^{C}\alpha_t,
\qquad
K_g=\begin{bmatrix}k_{g,1}^\top\\\vdots\\k_{g,C}^\top\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cd44df8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907app0pF22vQtY2YtzAMiaKqplqiatCSxVe4oSt3bz7Ughx3OjXoDYMrtzQUtgBKolOMu2QJib0V7AaozToJyzIEnicAyXE6W5Xdso%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里的空逐元素乘积为全 1 向量，所以 *k**g*,*C*=*k**C*。在4 token 的缩小示例中，

![K_g=\begin{bmatrix}
(k_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_3\odot\alpha_4)^\top\\
k_4^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=230b8cb6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906hJQZ3xmhHAqWnwfyth0bXllD9uWHzZXgDXzLD59rM9HW60icqulH0t6L4reZQI9icSxKiclLUQ3g27eybod1Y6t046Z0OmrTHsI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

本节只累计块内写入，因此到块尾得到的就是 Δchunk。仍以四个 token（*C*=4）为例，把矩阵乘法完整展开：

![\begin{aligned}
\Delta_{\mathrm{chunk}}
&=\sum_{i=1}^{4}u_i k_i^\top\operatorname{Diag}(\alpha_{i+1})\cdots\operatorname{Diag}(\alpha_4)
=\sum_{i=1}^{4}u_ik_{g,i}^\top\\
&=\underbrace{\begin{bmatrix} u_1&u_2&u_3&u_4 \end{bmatrix}}_{U^\top}
\underbrace{\begin{bmatrix}
(k_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_3\odot\alpha_4)^\top\\
k_4^\top
\end{bmatrix}}_{K_g}
=U^\top K_g.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=586181d0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904SW3ECFgG15ghYyGZsicibnlwPXtZhiblumiaw9jYJAwwlxxYjy3wLaKgG3vY5qx9ZcXBa9QE8r96TgFTZOf8DBXaYFvDISUjkNWE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后一步不是额外假设，而是矩阵乘法的定义：*U**T* 的第 *i* 列为 *u**i*，*K**g* 的第 *i* 行为 *k**g*,*i**T*，乘起来就是这些外积的总和。

这个关系对任意 chunk 长度 *C* 都成立，因此第一条线的结果为

![U=(I+A)^{-1}BV,
\qquad
\Delta_{\mathrm{chunk}}=U^\top K_g.](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f5ae6cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904BCib5TdBylCiaWeGxticMdAZfGLuLknX6OcfVjsA3ibKMejXOnOVInFVngx5icfEGIls5nh4TelPCyfjDXSdyLSfY3JAtAbx522ibs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### 计算 Transitionchunk

前面算的是不含 *S*0 的块内增量，现在计算传入状态 *S*0 的影响。以下 *S**i* 表示完整实际状态，与前面的局部状态 *S**i*loc 区分。这一条线只回答：**旧状态经过整个 chunk 后，留下什么？**

从单 token 的公式

![\begin{aligned}
S_i&=S_{i-1}\operatorname{Diag}(\alpha_i)\\
&\quad-\beta_i\big(S_{i-1}\operatorname{Diag}(\alpha_i)k_i\big)k_i^\top
+\beta_i v_i k_i^\top
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=77272c0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906W3zQsNnQffmuZbaqML6lS3P3LMGQukQFC92sPCZppW6C1lrXiaU0ohG6FY1IW2BTCFYpKr3CiaOJGvjSA0cia6TqsEbklZOHGDQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以看出，旧状态受到两种不同操作：

* 遗忘门对状态的 key 列做直接缩放。
* 当前 token 读出已有预测，再沿当前 key 的外积方向扣除该预测，以便写入目标 value。

***D**C* 遗忘门对 *S*0 的直接影响**

先提取展开式中 *S*0 只经过各次门控衰减的直接项：

![S_0\operatorname{Diag}(\alpha_1)\operatorname{Diag}(\alpha_2)\cdots\operatorname{Diag}(\alpha_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=2d03816e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904LricGHSb4lib7OYxXpOicsISbQ2Libydnr3WELjKXlibjsQQSK0HWvNMN50HwOamZicmMFxjr2gAON7WD9FIp9hdmTcw0sNc4DJBL8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因为 Diag(α*i*) 是对角矩阵，这些衰减可以逐维相乘：

![\operatorname{Diag}(\alpha_1)\cdots\operatorname{Diag}(\alpha_C)
=\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ef68098&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905odKZvOIegWzF08pAXn0ZvHS8x1coyb0SwRNgr0aYiaouicqGcwaZic8j4NuI1C8JS7ABQ9Ehn3Hga8IANkQjZYHJmmQujQKY0vk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

就得到

![\text{旧状态的纯衰减结果}=S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=82d94f82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905WGVvEWAcvBbvmleNxehxpgcZic2ibRibNMKKkFGbfQy59gRvjhVKIUWZbDPjIC4kH7gGicUDvic4vl7GevZ4z4jWHrC6l3XcYicZc4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对状态的第 *b* 列而言，缩放因子就是 ∏**t**=1**C**α*t*,*b*。这部分只依赖遗忘门，与 key、value 和 β 无关。

但它还不是完整的 *S*0Transitionchunk：即使 α*i* 全为 1，后面的残差更新仍然可能改变旧状态。

**后续 token 的残差更新对 *S*0 的进一步影响**

**1. 先求旧状态到当前位置的直接读取**

token *i* 从旧状态的纯衰减项中读到的是

![S_0\operatorname{Diag}(\alpha_1)\cdots\operatorname{Diag}(\alpha_i)k_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc631ec1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907iaLUVVxmZTKk5V0yEoDn4190omDukyHEthyLgmWoeVUucMaxDYm7Kg5v7JJ1fsVXFnsvWAnSjLACZGAfbgy5G4fw0r7Dl91Z8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

定义

![p_i=\left(\bigodot_{t=1}^{i}\alpha_t\right)\odot k_i,](https://wechat2rss.bestblogs.dev/img-proxy/?k=44346cdd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906FSb3VgKyDsEzaWh8gzcyYs8Mo9BpxXztfyqdq7wTkG84fb3WiblkqsS99lF1SFw6PxPrGjyibBo3hQHGiaS4MRMbhbib3Q6pDvFo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

上式就成为 *S*0*p**i*。这里的衰减从块首一直覆盖到当前 token，包含 α*i*，因为读取发生在当前衰减之后。

例如

![p_1=\alpha_1\odot k_1,
\qquad
p_2=\alpha_1\odot\alpha_2\odot k_2.](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc8c52d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906CVUMhdX6mDLhZyVzwp5ZltOTCeGffDcxWF8TMdUo4Pa3y0oM5n1NL3tibem70tLanhweEzBRrpU1DAEwtGIdOlreCJmmxiaIhU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

注意：*S*0*p**i* 只是旧状态未经前面残差修正时的直接读取，**还不是旧状态对当前位置的完整影响**。前面的 token 已经根据旧状态改写过自己的残差，当前 token 还会读到那些改写。

**2. 在完整实际残差中分离 *S*0 的影响**

将一般情况下的递推 *S**i*=*S**i*-1Diag(α*i*)+*r**i**k**i**T* 展开，在 token *i* 读取之前有

![\begin{aligned}
\bar S_i
&=S_0\operatorname{Diag}(\alpha_1)\cdots\operatorname{Diag}(\alpha_i)\\
&\quad+\sum_{j<i}r_jk_j^\top\operatorname{Diag}(\alpha_{j+1})\cdots\operatorname{Diag}(\alpha_i).
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=e00cfc21&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904Azh3VusQtuSLEwnxRbPG0rX0picWehplO9w3AkU76vMGfTf31H4z75oZ2lXlkQTL7zNhic9hMQBrLbj1SuxjkvZPm7Q6wHHJaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

右乘 *k**i*、代入 *r**i*=β*i*(*v**i*-*S*̄*i**k**i*)，得到

![r_i=\beta_i v_i-\beta_i S_0p_i-\sum_{j<i}A_{ij}r_j.](https://wechat2rss.bestblogs.dev/img-proxy/?k=20013401&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9070ePib95PzONfy5SwS9gmtXGTxRiasF6h2rLEcAxn2qdPIhDcoAZZoCoFmx3nnbw024ZaqowzVzw8OVAJcuxMU0ME0RHQNDo1j4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里出现的 *A* 与计算 Δ 时完全相同。原因是：无论历史残差来自什么，历史写入 *r**j**k**j**T* 到当前位置的衰减与读取过程都相同。

与前面只追踪块内增量时得到的局部残差公式对照：

![\begin{aligned}
u_i&=\beta_i v_i-\sum_{j<i}A_{ij}u_j,\\
r_i&=\beta_i v_i-\beta_i S_0p_i-\sum_{j<i}A_{ij}r_j.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8b8aed9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905x4rRWs0QcpEy8gA89hBxQ1llbica4GmuJWSESQnbMdqbajnL7e65zONaCickP2ktes9vtRw6mibJUpf0lYKFShOmd0sOJlnwLDA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

两式相减，原始 value 项抵消：

![u_i-r_i
=\beta_i S_0p_i-\sum_{j<i}A_{ij}(u_j-r_j).](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9cb6901&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906oqolvWphZErNUGDM5oPnJCcTh0gia4FmnQrmg5YnicicQ35sicClwvlpgYEHMcV1bbic7WMWOOlYQ8hV9ibyIiaBMHe8ezicQMUUjDQM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这就是“传入旧状态会怎样改变每次残差”的完整递推。它既包含当前对旧状态的直接读取，也包含前面修正的间接影响。

**3. 提取与 *S*0 无关的修正方向 *w**i***

第一个 token 没有历史残差，因此

![u_1-r_1=\beta_1S_0p_1=S_0(\beta_1p_1).](https://wechat2rss.bestblogs.dev/img-proxy/?k=5de6dff4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904wX4IicumdGhsOm07xbXIniauROXTFsib0xEGdZib3BGc6nDmNhCaPKY40pMaRgB4mMI6XiarKKTibU01XN5nfbnr0JrMTXhZqO11sU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

于是定义 *w*1=β1*p*1。若此前已经有 *u**j*-*r**j*=*S*0*w**j*，那么

![\begin{aligned}
u_i-r_i
&=\beta_iS_0p_i-\sum_{j<i}A_{ij}S_0w_j\\
&=S_0\left(\beta_i p_i-\sum_{j<i}A_{ij}w_j\right).
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=ed4da9b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906z6M2cs0OEYapBE5zadibT6DkhsVDibHHe9khmqLbAtbwSmiaNaEurNdv7XRpCemTrEeMoWNS4IkQoiaMxCib3ZPTES9HKfXicGSKxY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

由此定义并归纳得到

![w_i=\beta_i p_i-\sum_{j<i}A_{ij}w_j,
\qquad r_i=u_i-S_0w_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=1768a63d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907ibsyK5R9noINMKJq361LfLQklR472wbia3Fl76cZicAN4z7Pcciaf3t0vaiba9maNuWME161jlR0tATJBFMjq1gf21VxnD3ap23Os%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里并没有对 *S*0 求逆，也不要求 *S*0 满秩。*w**i* 是长度为 *d**k* 的方向向量，只由 key、遗忘门和 β 决定；将局部残差 *u**i* 补全为实际残差 *r**i* 时，需要扣掉的旧状态相关 value 是 *S*0*w**i*。

以四个 token 为例：

![\begin{aligned}
w_1&=\beta_1p_1,\\
w_2&=\beta_2p_2-A_{21}w_1,\\
w_3&=\beta_3p_3-A_{31}w_1-A_{32}w_2,\\
w_4&=\beta_4p_4-A_{41}w_1-A_{42}w_2-A_{43}w_3.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=40fc09dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904UrmEuYDbibicEL3m1xG4Q4UYbql4wSibhyD1SLKhzSjkxMsgQXicKLyTTBImj5mvlE84gqywK72EMm9FNuvx5wjAehicfUPIJ3gPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为什么不能直接令 *w**i*=β*i**p**i*？以第二个 token 为例，token 1 的实际残差 *r*1 相对局部残差 *u*1 已经有了 -*S*0*w*1 这项修正；token 2 会读到这一差异，所以它的净修正要减去 *A*21*w*1。后面各步依此类推。

因此，每次修正都不是把原始 *S*0 独立擦除一次。此前 token 已经改变了后续 token 将读到的旧状态影响，这些相互作用由 *A* 的递推完整记录。

**4. 为什么计算 *W* 可以复用计算 *U* 的下三角系统**

上一节得到的是逐 token 的递推：

![w_i=\beta_i p_i-\sum_{j<i}A_{ij}w_j.](https://wechat2rss.bestblogs.dev/img-proxy/?k=a838cfc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904L2HrdYJ7c3jrkiaXbp4KIVIMZnKLjFE9xOibx47jNNGal3NlOWJzWq7huOh3web4PxrtnpIMAdPoQYzibJaDwfZuQjzoAIDfeI4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中 *w**i*、*p**i* 都是长度为 *d**k* 的向量，*A**ij* 是一个标量，用来缩放历史向量 *w**j*。下面将这些递推整理成一个矩阵方程，关键是：矩阵乘法的每一行，恰好对应一个 token 的递推方程。

**第一步：把所有含 *w* 的项移到左边。**

![w_i+\sum_{j<i}A_{ij}w_j=\beta_i p_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=be0533d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz90432iaYILED2ibIS8E35nEF9SCZL5xv55oGkXpZENQ8YzRLlUVRsF0vANzAAClgssXUx1pu0PynYK6HMmKTLl4T6ibtQQI8Rq8SSE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

接着上一节的四个 token，移项后分别为：

![\begin{aligned}
w_1&=\beta_1p_1,\\
A_{21}w_1+w_2&=\beta_2p_2,\\
A_{31}w_1+A_{32}w_2+w_3&=\beta_3p_3,\\
A_{41}w_1+A_{42}w_2+A_{43}w_3+w_4&=\beta_4p_4.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe8073ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9071r5zyxR0xIb0RujzahiaYgicnOQuxACicLdXaH9mVCXN9wdCFmib6DcPGIuJSzfIEapQy3hcnqj5WbalkMFneCk8yXVn107lpctM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里每一行中，当前 *w**i* 的系数都是 1，历史 *w**j* 的系数是 *A**ij*，未来 *w**j* 的系数则为 0。这正是一个对角线全为 1 的下三角系数矩阵。

**第二步：按 token 排成行，写出对应的矩阵乘法。**

先明确 *K*in 存的是什么。前面已经将 token *i* 对旧状态纯衰减项的读取写成 *S*0*p**i*，其中

![p_i=k_i\odot\alpha_1\odot\cdots\odot\alpha_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b9dd533&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907yStfHc2n3HOXj4c6x2TyQeqGckPx8WF7TYNHXTu5yS8jv8KkiaooibyX7AHfj7u7xMviafPibAyib3FOWsRYhB48GUcw0nLCHP6do%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

也就是说，可以把从块首到当前位置的门控衰减合并到当前 key 中，再用这个 *p**i* 读取原始传入状态 *S*0。**将所有 token 的这些读取方向按行排起来，就是 *K*in。** 下标 in 表示它用于传入状态的读取。

![K_{\mathrm{in}}=\begin{bmatrix}p_1^\top\\\vdots\\p_C^\top\end{bmatrix},
\qquad
(K_{\mathrm{in}})_{i,:}
=\left(k_i\odot\alpha_1\odot\cdots\odot\alpha_i\right)^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=9827a1dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907cxhVxPz9GK5ASZ3jRDcIgGhiajezOyecyHJ66oSL0At1u43c2ebsvOkqZQ1303ibZbW0W4ia8RV7arwpvdylTpr8iaCZEJU4usmI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

例如，四个 token 时：

![K_{\mathrm{in}}=
\begin{bmatrix}
(k_1\odot\alpha_1)^\top\\
(k_2\odot\alpha_1\odot\alpha_2)^\top\\
(k_3\odot\alpha_1\odot\alpha_2\odot\alpha_3)^\top\\
(k_4\odot\alpha_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb8d9642&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906Pf3z6kXXuykGnoyE7tpZ0UYd8MvJrOF0KQmLIZ3L4cN99EibcWZLVxbOf0yZPJkoIw59Zc3tE8M3VwCJyIMUeC1EsrPOsPlwo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*K*in 只由 key 和遗忘门决定，本身不含 *S*0、value 或 β。它提供的是直接读取方向；结合 β 和历史残差的修正，才得到前面递推中的 *w**i*。将这些修正方向也按行排起来，定义

![W=\begin{bmatrix}w_1^\top\\\vdots\\w_C^\top\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=2dc4188b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904NoMqKPaXyG5adwsAvtiaWHrw3o4qvXaw4oN1icTEibGOnRm7P4lYSzC7ly4QEwUp6Hgs03JUafqqgGU7MOutMMXA5bWssAMDDyM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

两者形状均为 *C*× *d**k*。这里使用转置，只是为了把原来的列向量排成矩阵的一行；因此，上面的每个向量方程也要一起转置。四个 token 的方程就可以合写为：

![\underbrace{
\begin{bmatrix}
1&0&0&0\\
A_{21}&1&0&0\\
A_{31}&A_{32}&1&0\\
A_{41}&A_{42}&A_{43}&1
\end{bmatrix}}_{I+A}
\underbrace{
\begin{bmatrix}
w_1^\top\\w_2^\top\\w_3^\top\\w_4^\top
\end{bmatrix}}_{W}
=
\begin{bmatrix}
\beta_1p_1^\top\\
\beta_2p_2^\top\\
\beta_3p_3^\top\\
\beta_4p_4^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=e86d1802&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904n9ktxT4CjuaHu8gzPP1x4fh4eTD8ylBxq0DAiaryCNXCle6ANJiaODV0RA4uBUq4u00vzQlbPLSyXlG8yvJW4CtCcXVLdNC0B8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

例如，左边矩阵乘法的第 3 行展开就是

![A_{31}w_1^\top+A_{32}w_2^\top+w_3^\top,](https://wechat2rss.bestblogs.dev/img-proxy/?k=d80cb520&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904Rk1CfTIS1F4ZDicyyaO6iaSibSRqWhohcP3kCX7o2Yo47ibnOwmDS7qHBMwiaIH4n5leCiapBIhxqBeFMkRxOo8STiaEv6kJr1YDjmo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

恰好等于右边第 3 行的 β3*p*3*T*。因此，这个矩阵等式只是把逐 token 方程放到一起，并没有改变递推关系。

前面定义的 *A* 是严格下三角矩阵，对角线为 0；加上单位矩阵 *I*，就补上了当前 *w**i* 的系数 1。右边每一行都是 *p**i**T* 乘以对应的 β*i*，所以沿用 *B*=Diag(β1,…,β*C*)，右边就是 *BK*in。

于是，对任意 chunk 长度 *C*，都有

![(I+A)W=BK_{\mathrm{in}}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3ac0854&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906pKeLx8D9COS0wFMWWmLNGicy1G297MxCGbgFS0FSicm3sWZkreHAEPPwgH7fZibhkdTNAsEhZmM6444sRiaEmk6PQ7tc3Q28oPAg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**第三步：复用已经计算的下三角逆矩阵。**

与前面求 *U* 的方程并列：

![\begin{aligned}
(I+A)U&=BV,\\
(I+A)W&=BK_{\mathrm{in}}.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9169657&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907a4oG859WelebBiaQicCTCDVQ9icgp7nudJpQtPic5Ad2HgffvnYvj5iahnmtVrkCVNvDAQoiboMwiaNQeX2FIb9hhEJNYdGiaKPa3ONM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

两式的系数矩阵都是 *I*+*A*，因此可以沿用计算 *U* 时得到的 *R*=(*I*+*A*)-1：

![U=R(BV),\qquad W=R(BK_{\mathrm{in}}).](https://wechat2rss.bestblogs.dev/img-proxy/?k=06d2de70&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905aMYyeJhWNQYxjYuw6kUrKX9lnOiavjpdHK9xsC0QmP8MwHKnp75lcOmd3s7dMGfUH3Uic4nGUp1CicIiccoOqPN1CO1T3tQFyy7k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

计算 *W* 无须重新求逆，只需将同一个 *R* 乘以新的右侧输入 *BK*in。

**5. 把对旧状态的修正传播到块尾**

前面已经得到实际残差与局部残差的关系：

![r_i=u_i-S_0w_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=7b75d479&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9069BbunNQpCiaUicMibIuVsSgvHtmiahY59xoZEVUX59LA37feZDcTmzLqBaYXdrh7zDzv0ZibHxicOlNEYSo4tm1MfTrnutGj2IicIb0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

但残差 value 本身还不是写入状态的矩阵。根据更新规则 *S**i*=*S**i*-1Diag(α*i*)+*r**i**k**i**T*，每次写入都要将残差 value 与当前 key 做外积。因此，两种情况下第 *i* 次写入分别是：

![\begin{aligned}
\text{只追踪本 chunk 局部增量时的写入}&=u_i k_i^\top,\\
\text{包含传入状态影响的实际写入}&=r_i k_i^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=89bacf57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905VFhDp3iaz62vpngPuHOdic9oYwf9QSS8FzoBmzzFjGScibf5owFtQ9YzUbbYfvEwkfhxx9YSDhGpBEiaD70v9jmpDvTiaf21J22bQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

用实际写入减去局部增量写入，就得到 *S*0 引起的写入差异：

![\begin{aligned}
r_i k_i^\top-u_i k_i^\top
&=(r_i-u_i)k_i^\top\\
&=-(S_0w_i)k_i^\top.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b5fb2c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906U4icZxRLcm7iaMj4HiclXnlEOC6rQ3XATmTjBRbDvhpN67nicIeLQvJOGkvNr3VeTYpF7f153hL0JakD1wKAT8aPib40KerKEdOy4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

接下来将这项差异带到块尾。沿用计算 Δchunk 时定义的块尾衰减 key：

![k_{g,i}=k_i\odot\alpha_{i+1}\odot\cdots\odot\alpha_C,
\qquad
k_{g,i}^\top=k_i^\top\operatorname{Diag}(\alpha_{i+1})\cdots\operatorname{Diag}(\alpha_C).](https://wechat2rss.bestblogs.dev/img-proxy/?k=327c48a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905bTgkHrFQVpqoib5RuuzRia72FqyzxCFUfxvVibkJnkGicUtNxmIS71lR9OLe1iauWFrJWOp394dX5pfV7uRfl2icw52QZZ2bDtic2HM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里不包含 α*i*，因为本次写入发生在当前衰减之后；最后一个 token 的 *k**g*,*C*=*k**C*。在残差写入的展开方式下，第 *i* 次写入差异到块尾的对应项为

![-(S_0w_i)k_i^\top\operatorname{Diag}(\alpha_{i+1})\cdots\operatorname{Diag}(\alpha_C)
=-S_0w_ik_{g,i}^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=a83c8eab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906yZgDxYySZjcjcl0PzLMDQ2scsibHsModRXcAXKaBgkicicTkmeUpvgLNu3FrIaiaibZ7yuXicN4iaq6ERlicHKtZtULN4OaCHRzI9KXs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

后续残差对它的进一步响应已经记入后续的 *w**j*，因此这里与计算 Δ 一样，只保留后续纯衰减，不能再乘一次完整 *T*。

将 *k**g*,*i**T* 按 token 排成行，就是前面的 *K**g*；*W* 的第 *i* 行则是 *w**i**T*。因此，矩阵乘法 *W**T**K**g* 恰好等于各次外积之和 Σ**i***w**i**k**g*,*i**T*。把所有 token 对旧状态的修正项加起来，得到：

![\text{残差更新带来的块末修正}
=-S_0\sum_{i=1}^{C}w_ik_{g,i}^\top
=-S_0W^\top K_g.](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b743dd6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906kEcQICPtIiau803IghVqJoU18IibkxnhqsEGjLUMG5Ry2siaR4VawkJ0zzjtwKVBUxsV6ibVAFoGYhWibYdL7E8tE4u4OYcf8D3mE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

于是，Transition 的两部分终于合在一起：

![\begin{aligned}
S_0\mathrm{Transition}_{\mathrm{chunk}}
&=\underbrace{S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)}_{\text{a. 遗忘门的直接衰减}}
\underbrace{-S_0W^\top K_g}_{\text{b. token 残差更新对旧状态的修正}}.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=d19420ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904ucIRNmgHR3L60k0iccDde7DET9pbhpeeYewReP149ia6zoC9aMOTQG6bZLo83SnnFvSgBHXNeux4f2HZYHDTGCml3ZeAavvf6s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一等式对任意 *S*0 成立，因此

![\mathrm{Transition}_{\mathrm{chunk}}
=D_C-W^\top K_g.](https://wechat2rss.bestblogs.dev/img-proxy/?k=467b362e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904KEicNwSTvxYBzXDu1K9nFydnv68us8Vt6iahMdIqYu8MBKSibevN85JKdJiadEwBrlO2OGCZ2fj4ydXl0yN5eqcmtIDvBT5s2yDs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

遗忘在 b 部分是一种定向修正的直观说法，不表示 *W**T**K**g* 的每个元素都非负，也不保证状态每个元素都减小。例如，当 ‖*k**i*‖2=1 且 β*i*=1 时，*I*-*k**i**k**i**T* 会移除衰减后状态在 *k**i* 方向上的分量；一般情况下，应以矩阵公式为准。

#### 合并得到块末状态

对任意 *S*0，展开 *S**i*=*S**i*-1Diag(α*i*)+*r**i**k**i**T*，有

![S_C=S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)+\sum_{i=1}^{C}r_ik_{g,i}^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ba68c20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905ckdNynnSSgb9fuR9B4QViaacK9J1NWwE2GiaSRsWKFTOiaENbKtqr0GibJalzMibp4tOFImbPa97623qk3AGibhZTqBCFWOKrjqhy0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

代入刚刚推导的 *r**i*=*u**i*-*S*0*w**i*：

![\begin{aligned}
S_C
&=S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)+\sum_i(u_i-S_0w_i)k_{g,i}^\top\\
&=S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)-S_0\sum_iw_ik_{g,i}^\top+\sum_iu_ik_{g,i}^\top\\
&=S_0\big[\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)-W^\top K_g\big]+U^\top K_g.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=df913dde&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906eBMiaiaY6bcnj7YTrXzyb4bXIgcEUwBgNynzOpRa3Jp3uBbBlfCqmM8E9WlfIBf9yVuw9sfwTRRxTk0U1icLpkLMNvFAZV8e18g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以最终得到

![S_C=
\underbrace{S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)}_{\text{旧状态的纯衰减}}
\underbrace{-S_0W^\top K_g}_{\text{旧状态引起的残差修正}}
+\underbrace{U^\top K_g}_{\text{本 chunk 的局部增量}}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=e458d826&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904sFFnqiay0ibH0nL4XVOZ4AD6TayZE0oClS3OrtWbEmFrdcV6qsWS5QMNlQfJB8dPPKZrnonQKkb1DHYmgyMINuJkReERAzTDTY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

前两项属于 *S*0Transitionchunk，第三项属于 Δchunk。这是对开头公式的精确重写，没有近似，也没有省略 token 之间的交叉项。

![S_C= S_0\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C) +(U-WS_0^\top)^\top K_g.](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb5caf24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906iaC5In0ryKa1jNj39WydIDsGsR50pmyDlqOv4q5D6P9dg4oyeN0W3Yz4m4y6GdJtNpVF2qPv45rdD8WnObW27k4cKDc4j6o4k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### 块内输出：不物化逐 token 状态的并行读出

前面的合并得到块末状态得到的是 *S**C*。但模型输出要求每个 token 都读一次自己的状态 *S**i*，而 *S*1,…,*S**C*-1 正是 chunk 算法要避免逐个生成的中间状态。

单 token 的完整顺序是：先衰减，再读取残差，再写入，最后读出。

![\bar S_i=S_{i-1}\operatorname{Diag}(\alpha_i),\qquad
r_i=\beta_i(v_i-\bar S_ik_i),\qquad
S_i=\bar S_i+r_ik_i^\top,\qquad
o_i=S_i\hat q_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=554b77af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906Ck53sibIVNTFMFamHonfhkCOevOnAEw7vSoPExqlwpDzibFNVcu9XAZmJibcMPeT5eJRvNJzE1OJLKyHCVY06iaIg503UucBFC7A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将状态递推展开到第 *i* 步：

![S_i=S_0\operatorname{Diag}(e^{G_i})+\sum_{j\le i}r_jk_j^\top\operatorname{Diag}(e^{G_i-G_j}).](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa3b5214&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906UW28ScynkLgibOWOXKM2Qku8jynhia4NvexeExuNiavYmhVN9iaWsjGcm4oY0qwnhYKEzY3QDYV8Qbc1H3hBMvQh2IuyYNakFYicg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

因此，第 *i* 个 token 的输出为：

![\begin{aligned}
o_i
&=
S_0\operatorname{Diag}(e^{G_i})\hat q_i
+
\sum_{j=1}^{i}
r_jk_j^\top\operatorname{Diag}(e^{G_i-G_j})\hat q_i\\
&=
S_0(\hat q_i\odot e^{G_i})
+
\sum_{j=1}^{i}
\left[
\hat q_i^\top\operatorname{Diag}(e^{G_i-G_j})k_j
\right]r_j.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab543708&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904BHpb66zpogFcYIBXcT31ja3cjAJUAWtCqQZIou8Ly8iaC0oAuqgWzF9Xx9NohoaB6fJ3XlYazBEibgsY5pticCKYgO4iag1qAfUY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第一项是从衰减后的块首状态中读取；第二项是从当前及历史实际写入中读取。

定义带有块首到当前位置衰减的 query：

![\hat Q_{\mathrm{in}}=\hat Q\odot e^{G},\qquad(\hat Q_{\mathrm{in}})_{i,:}=\left(\hat q_i\odot e^{G_i}\right)^\top .](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c5287b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904Bhu6zFsUowTyG3hb7cC79yxsKCs69KmQHHXiaOZ419icGxZhDicPE3wElko6wnR9ibktX4lvzjMMsp1HYIEtW0kPl69rNCjWxxa0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为便于展示，下面用四 token 的缩小示例（*C*=4）：

![\hat Q_{\mathrm{in}}=
\begin{bmatrix}
(\hat q_1\odot\alpha_1)^\top\\
(\hat q_2\odot\alpha_1\odot\alpha_2)^\top\\
(\hat q_3\odot\alpha_1\odot\alpha_2\odot\alpha_3)^\top\\
(\hat q_4\odot\alpha_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=d132296b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904W7s8Y5LIpbsDwEl981nZYtfshrhSuv8eLaKenKm5eWw231w2ibwRqW1sswHyGDYOnicN6HvNuV2jXOVwsI4h8jJoTlhCCiaOwms%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

定义包含对角线的下三角读取矩阵 *M*：

![M_{ij}=
\begin{cases}
\hat q_i^\top\left(k_j\odot e^{G_i-G_j}\right),&j\le i,\\
0,&j>i.
\end{cases}](https://wechat2rss.bestblogs.dev/img-proxy/?k=f85ed9b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9054UXa46L1fBTTB8tw31ACMzjAiceLcP8TEqlf9r7Upuwiba523bD2bfuELDcKibLUjicjuZEjLRHeuEUNc3gpictJUlX6Zia4VicIUso%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*M**ij* 表示：token *j* 的写入衰减到位置 *i* 之后，被 *q*̂*i* 读出的比例。

![M=
\begin{bmatrix}
\hat q_1^\top k_1&0&0&0\\[2pt]
\hat q_2^\top(k_1\odot\alpha_2)&\hat q_2^\top k_2&0&0\\[2pt]
\hat q_3^\top(k_1\odot\alpha_2\odot\alpha_3)&\hat q_3^\top(k_2\odot\alpha_3)&\hat q_3^\top k_3&0\\[2pt]
\hat q_4^\top(k_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)&\hat q_4^\top(k_2\odot\alpha_3\odot\alpha_4)&\hat q_4^\top(k_3\odot\alpha_4)&\hat q_4^\top k_4
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6ed01a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906gmeP3oS1Gts8f2lUqqWlmDibZ4jOh7TD1JiaZcvfy4IAhpU476VgzprhXDvfD7OnBKt7Z5dkJ41rbMF7dtDlamOKOxPALNBxpA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

再将实际残差按行堆叠：

![E=
\begin{bmatrix}
r_1^\top\\
\vdots\\
r_C^\top
\end{bmatrix}
=
U-WS_0^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b489ec9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906b9lcSQicbKG0cdWb3djlePXHSE9nIgicAZbZLF4PtL8n1w5iaCWqiaiasKiaSAXllWvHfhicvEnCWOEDmxMDRRAL2mQQBKoCicVEnPVY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

于是，整个 chunk 的输出可以写成：

![O=\underbrace{\hat Q_{\mathrm{in}}S_0^\top}_{\text{跨块历史}}+\underbrace{M\,E}_{\text{块内因果}}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=06f67e86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907QZRgKRYlcNYxXt9fNpbvtT4syqwX2OGYB64oksGWl7lZwWjhtwfShAEczveqLQezdecFLyQaHC4suXyaAHxDhgpA70lQ066s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*E* 的第 *i* 行是实际残差 *r**i**T*，也就是 token *i* 真正写入状态的 value。它和前文的局部残差 *U* 相差 *S*0 带来的修正 *WS*0*T*。其中 *U* 来自局部写入的残差求解，*W* 来自旧状态对残差的修正。

以 *i*=1 验证：*S*1=*S*0Diag(α1)+*r*1*k*1*T*，所以 *o*1=*S*0(*q*̂1⊙α1)+(*q*̂1*T**k*1)*r*1，与公式一致。

把 *E* 展开，就能和前面的块末状态公式逐项对应：

![O=\underbrace{\hat Q_{\mathrm{in}}S_0^\top}_{\text{旧状态的纯衰减}}\ \underbrace{-\,MWS_0^\top}_{\text{旧状态引起的残差修正}}\ +\underbrace{MU}_{\text{本 chunk 的局部增量}} .](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ec0797f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905AvjDf4qNm8yCxHLe4cIabgJKSYX0Z4awHOmA6jNKSnHu6DC2Y7ebNylFe92yOGxGe4ibwbcGWjw8cnnicVG6ZUKibiaKTHTiarwRw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### 完整计算顺序

前面分别得到了块内局部写入、旧状态对写入的修正，以及块内输出。现在把它们合在一起，得到一个完整 chunk 的计算公式。

一个 chunk 需要产生两类结果：

* **块末状态 *S**C***

  传给下一个 chunk；
* **块内输出 *O***

  包含当前 chunk 中每个 token 的输出。

**衰减区间**

| 用途 | 衰减因子 | 对应区间 | 区间 | 对象 |
| --- | --- | --- | --- | --- |
| 块首状态参与第 *i* 步的残差计算与读取 | *e**G**i* | 第 1 步到第 *i* 步 | 旧状态从块首到当前读取前 | *p**i* ，即 *K*in 的第 *i* 行转置 |
| 第 *j* 步写入影响第 *i* 步 | *e**G**i*-*G**j* | 第 *j*+1 步到第 *i* 步 | 历史写入之后到当前读取前 | 构造 *A**ij* 时使用的历史 key，*j*<*i* |
| 第 *i* 步写入汇总到块尾 | *e**G**C*-*G**i* | 第 *i*+1 步到第 *C* 步 | 当前写入之后到块尾 | *k**g*,*i* ，即 *K**g* 的第 *i* 行转置 |

所有边界都来自同一个约定：**先衰减，再读写。**

因为逐元素乘积等于对数之和的指数，所以

![\begin{aligned}
p_i&=k_i\odot e^{G_i},\\
A_{ij}&=\beta_i k_i^\top(k_j\odot e^{G_i-G_j}),\qquad j<i,\\
k_{g,i}&=k_i\odot e^{G_C-G_i},\\
\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)&=\operatorname{Diag}(e^{G_C}).
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=f755695f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906hbpnhYtq0qictjQIQLfPSlXmB1hKvIXIFOL2R9YF3C2mM0EWdmHICep3q4JefXDFprwibJUX1Hq1NTPM2icyaBvmg93JqqrxOicY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里 *G**i*-*G**j* 正好消去前 *j* 项，只留下 *j*+1 到 *i*。同理，*G**C*-*G**i* 只留下 *i*+1 到 *C*。

**计算顺序与形状检查**

现在可以从输入出发，按计算依赖把整个过程串起来。下面只看一个 chunk、一个 head：输入为传入状态 *S*0、按 token 排成行的 key 矩阵 *K*、value 矩阵 *V*、每个 token 的更新强度 β*i*，以及逐维 log-gate *g**i*=lnα*i*。

**第一步：沿 token 维求前缀和，得到 *G*。**

![G_i=\sum_{t=1}^{i}g_t.](https://wechat2rss.bestblogs.dev/img-proxy/?k=f876b758&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907hfpQxkElHFq7GPMnFhESIIogt5aBuB8K3QcMm9NQQOGUYtsjZSRr9Y62ISIAtk3rGiaAFmZZBIOTPCQonnQKtSaeuBKa42RtM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将每个 *g**i**T* 排成一行，四个 token 时就是

![\begin{bmatrix}
1&0&0&0\\
1&1&0&0\\
1&1&1&0\\
1&1&1&1
\end{bmatrix}
\begin{bmatrix}
g_1^\top\\g_2^\top\\g_3^\top\\g_4^\top
\end{bmatrix}
=
\begin{bmatrix}
G_1^\top\\G_2^\top\\G_3^\top\\G_4^\top
\end{bmatrix}
=G.](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b3d8cb0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905FLUrHNAiblXuhcotpn2g8Hqs9LTv9d95qoUp8czSHk9QS1ibWutkxloVJw3Vn8WPTPNoicZybLoKCtvCs4040iaC5TLnSdtUesP8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一步只得到累计 log-gate，还没有得到衰减因子或经过衰减的 key。对 *G**i* 取逐元素指数，才恢复 α1⊙⋯⊙α*i*。

**第二步：由同一份 *G* 构造两种 key，并取出全块衰减。**

对于 *K*in，每行 key 乘上块首到当前位置的衰减：

![K_{\mathrm{in}}=K\odot e^G.](https://wechat2rss.bestblogs.dev/img-proxy/?k=627b0f1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz90446wQlHVJvwVAffsXfz1TcicNp6zgMBawWZYBKfC0OCSRAz8a5Nvtc9Tgt2NKeonKicX97hvcxUSpzgzvUr6F3NwgU3qSqRlNXg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![K_{\mathrm{in}}=
\begin{bmatrix}
(k_1\odot\alpha_1)^\top\\
(k_2\odot\alpha_1\odot\alpha_2)^\top\\
(k_3\odot\alpha_1\odot\alpha_2\odot\alpha_3)^\top\\
(k_4\odot\alpha_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=23a9f07d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906FWg0wQicofhxFJDO6sOia2CUibjhETC66C2aUovIEq7Bd3LgSdgicC1wzDMBrbF58kp1Yd0dZUstCPRWLaT8371mYia775Q3FCOwg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对于 *K**g*，用块尾累计值减去每一行的累计值，再取指数、乘 key：

![(K_g)_{i,:}=k_{g,i}^\top=\left(k_i\odot e^{G_C-G_i}\right)^\top.](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cf181be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906mH2QEVRcYKTNNLC2sRQLKGibOdvnCjdxHgf9XciaxHuvCeqqNzOOVDXRZsTn4IuV0ibzIEF61EicNSKLYfLqeXkYzFwVfy8vQtib4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![K_g=\begin{bmatrix}
(k_1\odot\alpha_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_2\odot\alpha_3\odot\alpha_4)^\top\\
(k_3\odot\alpha_4)^\top\\
k_4^\top
\end{bmatrix}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c95ae03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9046Jyn5apiajBB3UXlniaek14ty2RibNomUtduXer73h4GC6TicfHCpffhRH4JlhGOahX8GX1c4yZDE4Z7MKoVICvnTTZegRl4Ankw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

例如，四个 token 时，*G*4-*G*2=*g*3+*g*4，所以 *K**g* 的第 2 行就是 (*k*2⊙α3⊙α4)*T*。这里复用的是同一份前缀和，不需要再计算一份后缀和。

旧状态的纯衰减也由同一份结果给出：各列的缩放因子为 *e**G**C*。因此，到这一步只使用了 key 和 gate，尚未计算残差。

**第三步：由 key、*G* 和 β 构造 *A*，再求 (*I*+*A*)-1。**

![A_{ij}=
\begin{cases}
\displaystyle\beta_i\sum_{d=1}^{d_k}k_{i,d}k_{j,d}\exp(G_{i,d}-G_{j,d}),&j<i,\\
0,&j\ge i.
\end{cases}](https://wechat2rss.bestblogs.dev/img-proxy/?k=319de14a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905eWiaBCVURB6F3ic7McBibq6PoPbwibgZRRMLb8a4kgW11gYMHmPNO7rC76ian6gcibnUah82AmW2HEo90AGMzy7jqA5Y7P7OiaHa9jA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

具体来说，先计算 exp(*G**i*-*G**j*)，得到历史写入 *j* 到当前读取 *i* 之间的累计衰减因子；将它逐元素乘到历史 key *k**j* 上，再与当前 key *k**i* 做内积，最后乘当前更新强度 β*i*

然后计算

![R=(I+A)^{-1}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb9016a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907rCXSQZxKfUtemezfqdJMAJ6kGClibKriaVaQWmLEiapxjkmdfGB9icZb01yPx6vcdmVgOnicmgTU8rLibkYfqoa4pZflYs7QOartKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里的 *I*+*A* 是残差递推的系数矩阵，不是第一步中用于累加 log-gate 的全 1 下三角矩阵。前缀和与两种 key 只解决了衰减问题；历史写入之间的残差依赖还要通过这个下三角系统处理。

**第四步：用同一个 *R* 分别计算 *U* 和 *W*。**

![U=R(BV),\qquad W=R(BK_{\mathrm{in}}).](https://wechat2rss.bestblogs.dev/img-proxy/?k=52fdec2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz9079FO4LJZsvBdeTRCMibicggXVLeficyIBp3StehSfjXEe1TbdIiaXwQcJTho5bfe9Wmc0Cd2w1NyC6pBu7iamdatTnHUuQZVph6pAE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先给 *V* 和 *K*in 的每一行乘对应的 β*i*，再左乘 *R*。这一步分别得到本 chunk 的局部残差 *U*，以及旧状态引起的残差修正方向 *W*。

**第五步：代入 *S*0，合并残差后更新状态。**

![E=U-WS_0^\top,
\qquad
S_C=S_0\operatorname{Diag}(e^{G_C})+E^\top K_g.](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b514866&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905iasudibvqkyYfANFib4UbC3fTicSEc9cvvh14ZFufp6ianqibr2KI4qeibXyvX5dq7ZtuJsRLkWjc6wxBIkSd1IsicGf7Dj5g4BqykO8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先用尚未衰减的 *S*0 计算实际残差，再将 *S*0 逐列乘全块衰减，最后加上实际残差经 *K**g* 汇总后的写入。不必分别生成纯衰减、残差修正、局部增量三个完整状态矩阵后再相加。

**第六步：引入 query，利用同一份实际残差 *E* 计算块内输出。**

输出还需要按 token 排成行的 query 矩阵 *Q*̂∈ℝ*C*× *d**k*（已做 L2 norm 并乘了 scale）。先复用第一步的累计 log-gate *G*，让每行 query 乘上块首到当前位置的衰减：

![\hat Q_{\mathrm{in}}=\hat Q\odot e^G.](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ee84bc0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904CZQ6egDL7mgVuWzpjMGWqv4YKuPJia4h9nZmtEHTEM4vrIZz235TZ5sqibDiavobWNpew0N9SAJxeknPsJemGgmxevszskAmjmY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

再构造包含对角线的下三角读取矩阵 *M*：

![M_{ij}=
\begin{cases}
\displaystyle\sum_{d=1}^{d_k}\hat q_{i,d}k_{j,d}
\exp(G_{i,d}-G_{j,d}),&j\le i,\\
0,&j>i.
\end{cases}](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d99eb9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904JA9v6CiaIWNciaLXAMiboqHUDK5iczG6W8XLn2qvfuzcjONWINZXHQibJClCheXC71nv8lxib7hXTaUGuZ9hAnG4ygD8mLK64tWic0k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它与第三步构造 *A* 的过程类似，但有三个区别：当前读取向量由 *k**i* 换成 *q*̂*i*，不再乘更新强度 β*i*，并且保留对角线。因为输出是在当前写入之后读取的，所以第 *i* 个 token 可以读取自己的写入：

![M_{ii}=\hat q_i^\top k_i.](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bbd4e46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905SCNb6ya1IH9y8RPH32icuvVM00LEzbruJKaWx5YJWZdpbXkhlMl2l5k9U6bG9dfQEAWlheKeWWv5PKknQfdz7BCMF3BvKF4pM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

然后直接使用第五步得到的实际残差 *E*，计算整个 chunk 的输出：

![O=\hat Q_{\mathrm{in}}S_0^\top+ME.](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e84e904&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906KEgfnLQutiblMJoWMCHGd012eRQC4PsBIVKNYUiatOEBzLL9KXzmyBQnd4MucLt0WkeA2qdNPSt6RD2K6S9mN8MwicISwiaXyPicc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中，*Q*̂in*S*0*T* 是从衰减后的块首状态中读取，*ME* 是从当前及历史实际写入中读取。更新强度 β*i* 已经包含在 *E* 中，不需要在 *M* 中重复乘入。

整条推导的起点是旧状态的变换 + 块内写入的累积。为了真正计算这两部分，先把逐 token 更新改写成纯衰减 + 残差写入。

对新 value，历史读取产生系数 *A*，由此解出不含旧状态影响的残差 *U*，再用块尾 key *K**g* 汇总，得到 Δchunk。

对旧状态，先保留遗忘门带来的 *S*0Diag(α1⊙⋯⊙α*C*)，再追踪旧状态如何改变每一次残差。这个差异经过相同的历史读取关系，因此复用同一个 *A* 解出 *W*，并在块尾形成 -*S*0*W**T**K**g*。

最终2种信息来源通过同一套更新规则传播：

![\begin{aligned}
U&=(I+A)^{-1}BV,\qquad W=(I+A)^{-1}BK_{\mathrm{in}},\\[2pt]
\Delta_{\mathrm{chunk}}&=U^\top K_g,\\[2pt]
\mathrm{Transition}_{\mathrm{chunk}}
&=\operatorname{Diag}(\alpha_1\odot\cdots\odot\alpha_C)-W^\top K_g,\\[2pt]
S_C&=S_0\mathrm{Transition}_{\mathrm{chunk}}+\Delta_{\mathrm{chunk}},\\[2pt]
E&=U-WS_0^\top,\\[2pt]
O&=\hat Q_{\mathrm{in}}S_0^\top+ME.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e79b2ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905Fic437BC7iakEF3l9o0N99g3gmZv8Hd5ib1KwJvQtvaO0mpzRgcjrJ32m19DnpOtEmVyABIicCibsNcPLpIDUiaqy101zta0tTkV0M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 总结

还是那句话，大模型本身更像是一门基于假设的实验科学，而底层的 AI Infra 则是实打实的数学与工程。

从普通线性注意力、DeltaNet、GDN 一路演进到 KDA，核心其实就一件事：在模型表达力、算法并行度（代数结构）和硬件成本（访存与算力）之间做 trade-off。无论是本文讲的 Linear Attention，还是 MLA、DSA、CSA、SWA、IndexCache，本质上都是对全注意力机制的适度妥协，用表达能力上的取舍，换取计算与访存效率的提升。这正是算法与体系架构 **Hardware-Software Co-design** 的核心所在。

本文属于《大模型架构演进：从内存墙到百万上下文》的一篇，其他部分还在筹备中...

## reference

[Attention Is All You Need](https://arxiv.org/abs/1706.03762)

[DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948)

[DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434)

[DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)

[DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence](https://arxiv.org/abs/2606.19348)

[DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf)

[DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models](https://arxiv.org/abs/2401.06066)

[Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention](https://arxiv.org/abs/2502.11089)

[IndexCache: Accelerating Sparse Attention via Cross-Layer Index Reuse](https://arxiv.org/abs/2603.12201)

[Very Deep Convolutional Networks for Large-Scale Image Recognition](https://arxiv.org/abs/1409.1556)

[Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)

[Identity Mappings in Deep Residual Networks](https://arxiv.org/abs/1603.05027)

[Hyper-Connections](https://arxiv.org/abs/2409.19606)

[mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/abs/2512.24880)

[你的deepseek mHC可能不需要"m"](https://zhuanlan.zhihu.com/p/2010852389670908320)

[Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models](https://arxiv.org/abs/2601.07372)

[Universal Transformers](https://arxiv.org/abs/1807.03819)

[Adaptive Computation Time for Recurrent Neural Networks](https://arxiv.org/abs/1603.08983)

[Relaxed Recursive Transformers: Effective Parameter Sharing with Layer-wise LoRA](https://arxiv.org/abs/2410.20672)

[Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation](https://arxiv.org/abs/2507.10524)

[Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach](https://arxiv.org/abs/2502.05171)

[Blockwise Parallel Decoding for Deep Autoregressive Models](https://arxiv.org/abs/1811.03115)

[Speculative Decoding: Exploiting Speculative Execution for Accelerating Seq2seq Generation](https://arxiv.org/abs/2203.16487)

[Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)

[Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318)

[EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty](https://arxiv.org/abs/2401.15077)

[EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees](https://arxiv.org/abs/2406.16858)

[EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test](https://arxiv.org/abs/2503.01840)

[Better & Faster Large Language Models via Multi-token Prediction](https://arxiv.org/abs/2404.19737)

[SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications](https://arxiv.org/abs/2411.04975)

[Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads](https://arxiv.org/abs/2401.10774)

[DFlash: Block Diffusion for Flash Speculative Decoding](https://arxiv.org/abs/2602.06036)

[DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation](https://arxiv.org/abs/2607.05147)

[Speculative Decoding](https://docs.vllm.ai/en/latest/features/speculative_decoding/#speculative-decoding)

[Adaptive Verification in vLLM: DSpark confidence-scheduled verification](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)

[Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453)

[Attention Is Off By One](https://www.evanmiller.org/attention-is-off-by-one.html)

[When Attention Sink Emerges in Language Models: An Empirical View](https://arxiv.org/abs/2410.10781)

[Why do LLMs attend to the first token?](https://arxiv.org/abs/2504.02732)

[gpt-oss-120b & gpt-oss-20b Model Card](https://arxiv.org/abs/2508.10925)

[RadiK: Scalable and Optimized GPU-Parallel Radix Top-K Selection](https://arxiv.org/abs/2501.14336)

[Gated Delta Networks: Improving Mamba2 with Delta Rule](https://arxiv.org/abs/2412.06464)

[Kimi Linear: An Expressive, Efficient Attention Architecture](https://arxiv.org/abs/2510.26692)

[Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174)

[Parallelizing Linear Transformers with the Delta Rule over Sequence Length](https://arxiv.org/abs/2406.06484)

[Eagle and Finch: RWKV with Matrix-Valued States and Dynamic Recurrence](https://arxiv.org/abs/2404.05892)

[Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention](https://arxiv.org/abs/2006.16236)

[The Devil in Linear Transformer](https://arxiv.org/abs/2210.10340)

[Hungry Hungry Hippos: Towards Language Modeling with State Space Models](https://arxiv.org/abs/2212.14052)

[Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752)

[Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality](https://arxiv.org/abs/2405.21060)

[Retentive Network: A Successor to Transformer for Large Language Models](https://arxiv.org/abs/2307.08621)

[Gated Linear Attention Transformers with Hardware-Efficient Training](https://arxiv.org/abs/2312.06635)

[RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)

[LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)

[A Storage Efficient WY Representation for Products of Householder Transformations](https://ecommons.cornell.edu/entities/publication/592a21c4-ab2b-4bee-b804-8dc8b154a1eb)

[Marconi: Prefix Caching for the Era of Hybrid LLMs](https://arxiv.org/abs/2411.19379)

[ReplaySSM: Cache SSM Inputs, Not State](https://arxiv.org/abs/2610.13778)

[ReplaySSM: Rethinking State Storage for Faster Hybrid-Model Decoding](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/)

[Automatic Prefix Caching](https://docs.vllm.ai/en/latest/design/prefix_caching/)

[Hybrid KV Cache Manager](https://docs.vllm.ai/en/stable/design/hybrid_kv_cache_manager/)

[让研究人员绞尽脑汁的Transformer位置编码](https://kexue.fm/archives/8130)

[线性注意力简史：从模仿、创新到反哺](https://www.spaces.ac.cn/archives/11033)

[将Softmax Attention线性化为Gated DeltaNet](https://spaces.ac.cn/archives/11823)

[Linear Attention, Visualized](https://snowchord.com/blog/linear-attention-visualized/)

[Transformer升级之路：2、博采众长的旋转式位置编码](https://kexue.fm/archives/8265)

[YaRN: Efficient Context Window Extension of Large Language Models](https://arxiv.org/abs/2309.00071)

[缓存与效果的极限拉扯：从MHA、MQA、GQA到MLA](https://kexue.fm/archives/10091)

[从 305 GB 到 7.4 GB：大模型 KVCache 架构演进全景](https://km.woa.com/articles/show/659617?from=iSearch)

[算一算 DeepSeek Flash V4.1 的 KVCache 大小](https://mp.weixin.qq.com/s?__biz=MzI2NDQyNjY3NA==&mid=2247484178&idx=1&sn=9e0474f49b532f05549e978292a354ad&scene=21#wechat_redirect)

[Scaling Kimi K3 on AMD Instinct MI355X: Matching NVIDIA HGX B300 Throughput per GPU on AgentX](https://vllm.ai/blog/2026-10-16-kimi-k3-mi355x)

[Kimi K3 Is Here: Efficient Day-0 Support on vLLM](https://vllm.ai/blog/2026-07-27-k3)

## 附1. chunk内 *A*和*M* 的计算

### 1. 为什么不能一次矩阵乘法算完

逐元素写开：

![M_{ij}=\sum_{d=1}^{d_k}\hat q_{i,d}\,k_{j,d}\,e^{G_{i,d}-G_{j,d}},\qquad j\le i .](https://wechat2rss.bestblogs.dev/img-proxy/?k=6cf90105&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905VXHjPBiatwRWXCHBPrB8c71AlhNbXgZnZdm6zNJs9DtZfIhRrQ9AZI4Y9eibDcVODyPbah2Iz8RDibrkqpHiarvlfU5xUXO3iakr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

衰减因子同时依赖 *i* 和 *j*。如果逐通道拆成 *e**G**i*⊙ *e*-*G**j*，在精确算术下就能写成一次矩阵乘法再取下三角：

![M=\operatorname{tril}\!\left((\hat Q\odot e^G)(K\odot e^{-G})^\top\right).](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1a51cf3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904CgsYxcibmXdvj6Zqmltt8EUYIO4c9UmSDye8XCDtjIDzM4efrn6jT9sNZLFXTud1eD2HodRHyKN9BdFAstia9p1mkoR5xsfFhA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里 tril 保留对角线。但 *G* 是负数的累加，一个 chunk 内可接近 64×(-5)=-320，而 *e*320 远超 fp32 上限（约 *e*88.7），会溢出；事后加因果掩码也无法修复已经溢出的有效下三角项。

### 2. 切成 16×16 子块

把 `chunk_size = 64` 切成 4 个子块：

![M=\begin{bmatrix}
D_{0}&0&0&0\\
M_{10}&D_{1}&0&0\\
M_{20}&M_{21}&D_{2}&0\\
M_{30}&M_{31}&M_{32}&D_{3}
\end{bmatrix},\qquad\text{每块 }16\times16 .](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd601f6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904lYsbYpRMia8L2iagLKibjibicnlrhEwZldXlCBhGoS40iaAM0xxNWYkeY2e5Hb6r9EvGEs3aeANd38GURgCbibWB5wial76Ru4yt3O1E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

上三角子块全为 0，直接跳过。

**非对角子块 *M**ab*（*a*>*b*）：用参考点拆成矩阵乘法。** 取行子块 *a* 的第一个 token 作为参考点 *n*：

![e^{G_i-G_j}=e^{G_i-G_n}\odot e^{G_n-G_j},
\qquad
M_{ab}=\underbrace{\left(\hat Q_a\odot e^{G_a-G_n}\right)}_{16\times d_k}
\underbrace{\left(K_b\odot e^{G_n-G_b}\right)^\top}_{d_k\times16}.](https://wechat2rss.bestblogs.dev/img-proxy/?k=51418e9a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz906KLfXpQea01sqeEdgstLREJ4lkoibXyyU7LiafmEYUuC8G3zS7SyXjbG3LZDO48JZEjaxImG23iaAfkV6kPvQKf5n8ESzLRibjCWc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* 拆分是精确的：同一通道的两段指数相加，正好还原 *G**i*-*G**j*。
* 不会溢出：行 *i* 在参考点之后，列 *j* 在参考点之前，即 *i*≥ *n*>*j*。*G* 单调不增，所以两段指数都 ≤0。

**对角子块 *D**a*：逐列直接算。** 子块内的行和列属于同一段 token，找不到"行都在之后、列都在之前"的参考点。设子块首 token 的全局编号为 *n**a*，局部行列编号为 *r*,*s*∈{1,…,16}，对应 *i*=*n**a*+*r*-1、*j*=*n**a*+*s*-1，则：

![(D_a)_{rs}=\begin{cases}
\displaystyle\sum_{d=1}^{d_k}\hat q_{i,d}k_{j,d}e^{G_{i,d}-G_{j,d}},&r\ge s,\\
0,&r<s.
\end{cases}](https://wechat2rss.bestblogs.dev/img-proxy/?k=19f3d8d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905Ka0ic7FfelWID2RiarWkpLiaq13rqSQ6TtGTgWkuPwzTZODMgWdBZYGRmJHVw6waClL3UOJmuIrO2wia9HkwyeCFxdgdXxZVjzAA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

若实现先计算整列再把 *i*<*j* 的行置零，被置零的位置指数为正，但跨度最多 15 个 token；`lower_bound = -5` 时最大约 *e*75，仍在 fp32 范围内。最终结果只保留 *i*≥ *j*，包含对角线。

### 3. 与 *A* 共用同一个 kernel

在同一个子块中，*K**b*⊙ *e**G**n*-*G**b* 只算一次，然后分成两路：

|  | 左乘的矩阵 | 之后 | 保留范围 |
| --- | --- | --- | --- |
| *A* | *K**a*⊙ *e**G**a*-*G**n* | 每行乘 β*i* | *i*>*j* |
| *M* | *Q*̂*a*⊙ *e**G**a*-*G**n* （*Q*̂ 已含 scale） | — | *i*≥ *j* |

所以 *M* 和 *A* 是同一对 kernel 的两个输出，不需要额外再读一遍 key 和 gate。

### 4. *M* 与 *A* 的对照

两者的衰减区间都是 *j*+1 到 *i*，区别只有三点：

|  | *A**ij* | *M**ij* |
| --- | --- | --- |
| 与历史写入做内积的向量 | *k**i* | *q*̂*i* |
| 系数 | 乘 β*i*，用于构成当前残差 | 不乘，写入强度已包含在 *r**j* 中 |
| 对角线 | 不含，因为残差在写入前读取 | 含，因为输出在写入后读取 |

## 附2: 为什么要L2 Norm

### L2 Norm是什么

假设原始的 Key 向量 *k*̃*t* 是一个 *d**k* 维的列向量，即 *k*̃*t* = [*x*1, *x*2, ⋯, *x**d**k*]*T*。

根据 L2 范数的严格数学定义，向量 *k*̃*t* 的长度为：

![\Vert{}\tilde{k}_t\Vert{}_2 = \sqrt{x_1^2 + x_2^2 + \dots + x_{d_k}^2} = \sqrt{\sum_{i=1}^{d_k} x_i^2}](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3a845d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9065jwbLD7Ek6yHhBPeO38Jrta70WfPkvas0MLEhOibdarSTJJljZibJhPy3842Fiad9kgzYpEIuA5cciaDCtRGGRFUWXeiax8cRW38E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我们再来看根号里面的内积 *k*̃*t**T**k*̃*t*。行向量乘以列向量，展开后正是各个元素的平方和：

![\tilde{k}_t^\top \tilde{k}_t = x_1^2 + x_2^2 + \dots + x_{d_k}^2 = \sum_{i=1}^{d_k} x_i^2](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecc17b77&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904bCiaT10ZY3E3w3CHKAmqnwWu2mUuGUyG4328xmTQ1Pj1B1LKQeEaqXW2yP4a480iaXtbQ5hzqIBGXkQ6sEwJFOsOZsP1rOxXfk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

给这个内积套上平方根，就得到了：

![\Vert{}\tilde{k}_t\Vert{}_2 = \sqrt{\tilde{k}_t^\top \tilde{k}_t} = \sqrt{\sum_{i=1}^{d_k} x_i^2}](https://wechat2rss.bestblogs.dev/img-proxy/?k=498885f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904S8f6DMIRNX0uTf7IPRn5TOXibmHUnQgwfbndQdAe2NcibTunkSoZGx8NMvic7nzEu6MMST4L2QZtmk4EupZNaATwcdkK7duiawic4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对非零向量 *k*̃*t*，理想的 L2 归一化操作为

![k_t = \frac{\tilde{k}_t}{\Vert{}\tilde{k}_t\Vert{}_2} = \frac{\tilde{k}_t}{\sqrt{\tilde{k}_t^\top \tilde{k}_t}}](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c20d96b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907RhfWY1wzzY77N7sLl32nibibMOmUrFhfL5eIGOefeTM0iaREzNQxe1neS9iccLPBmQdhe6YoWzIOuxwWbiclYvt4ZZtp2rib9PUzQ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以，在非零输入、精确算术下，归一化后有 *k**t**T**k**t*=1。工程实现会加入 ε 等数值保护，避免零向量除零；此时范数不一定严格等于 1。下面先按理想的单位范数推导，非单位范数时应保留前文公式中的 ‖*k**t*‖22。

### 确保 Delta Rule 转移不放大旧状态

先看不含额外遗忘门的 DeltaNet 更新：

![S_t=S_{t-1}(I-\beta_t k_tk_t^\top)+\beta_t v_tk_t^\top](https://wechat2rss.bestblogs.dev/img-proxy/?k=8af9e3ca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906zxOGNcxhZQIKkW8xIo2W97nSewA2mibciaKS6OqMBWSAUmnBJL4tQ7ap8tXQOTDxBmG0sYeia86I3CEHIzfhGTg4mBHjibnFkvKw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

L2 归一化约束的是旧状态转移矩阵 *I*-β*t**k**t**k**t**T*，并不单独保证带有持续写入的完整状态永远有界，也不保证所有历史关联都不会遗忘。

要验证这一点，我们需要建立一个直觉：**矩阵 *S**t* 是一个记忆库**。测试这个记忆库好不好的最好方法，就是用不同的查询向量（Query）去读取它，看看能读出什么（即计算 *S**t**q*）。

我们需要证明：在 0≤β*t*≤1 时，Delta Rule 的旧状态转移只收缩或保留各方向，而不会将它们放大。它不是 GDN/KDA 中单独的遗忘门 α*t*。

两个方向： 1. 用*k**t*模式匹配*S**t*; 2. 用*k**t*的正交方向模式匹配*S**t*

#### 查询刚刚写入的知识

即用 *k**t* 本身去查询

![S_tk_t =S_{t-1}(I-\beta_t k_tk_t^\top)k_t +\beta_t v_tk_t^\top k_t.](https://wechat2rss.bestblogs.dev/img-proxy/?k=274ef302&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz9043yicBomfbyaDrAHERczkGPS7iaWUHR75TGs220VQcNQicLicY53BJopeVzUsARxCibN8o7qEic2OibkSQtCKOnDsp9BrSdhQpbTCW64%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

利用结合律，把内积 *k**t**T**k**t* 括起来：

![S_tk_t =S_{t-1}\Big[k_t-\beta_t k_t(k_t^\top k_t)\Big] +\beta_t v_t(k_t^\top k_t).](https://wechat2rss.bestblogs.dev/img-proxy/?k=1331eed2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907t0ttl33UYmHic1P5EbBKFnwScIEQLP88Q1tVhiblbiahvicbLicOWYyzQuJ5wbhAKzevWNTB3pnDiaTrWl0ickk7MAdCfcQLLHDSR74%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

代入 *k**t**T**k**t*=1：

![\begin{aligned} S_tk_t &=S_{t-1}(k_t-\beta_t k_t)+\beta_t v_t\\ &=(1-\beta_t)S_{t-1}k_t+\beta_t v_t. \end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=33da04e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz906A2Z45OFibXGzUxmSnGjGrS9EicyOf4ke3LNIEQILiaGHUljyKHCmbyNZjkcibZmSRS3eDxqjHXSBW3icHNcTQ8dtxbXdaaouQDcZQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里：

* *S**t*-1*k**t*

  旧状态在当前 Key 上的读出。
* (1-β*t*)*S**t*-1*k**t*

  旧读出保留 1-β*t* 的比例。
* β*t**v**t*

  写入的新值。

所以，当 0≤β*t*≤1 时，当前 Key 对应的读出，是旧读出与新值之间的加权平均。

#### 查询完全无关的知识

如果我们在存入 *k**t* 之后，用一个与它正交的查询向量 *q* 去读取记忆呢？这里的条件是严格的 *k**t**T**q*=0，不能直接把语义上的“不相关”当作数学上的正交。

我们再次用 *q* 去右乘更新后的记忆 *S**t*：

![\begin{aligned}  S_t q &= S_{t-1}(I - \beta_t k_t k_t^\top)q + \beta_t v_t k_t^\top q \\ &= S_{t-1}\Big[q - \beta_t k_t(k_t^\top q)\Big] + \beta_t v_t(k_t^\top q) \end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=c16d0515&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904K9zziaohA6upceT8PekO5DkWFHlMlT4Ed7mjZLuVHN1iadBEOPCnRsdajSpRHoP3DqjknvZcStZCl0ALckBAA0H0gj463VcW78%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

代入正交条件 *k**t**T**q* = 0：

![\begin{aligned} S_t q &= S_{t-1}(q - 0) + 0 \\ &= S_{t-1}q \end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=d378acfa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907zo3Ek8zUy8wsLsLXUQJdY7zUHxqsJfKHHftmHQk4ia8ruEIWTVQEotSeIomnqA1XP8DzhGpsVD18TXqbO0icaDG82tUzrMFQl8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

结论：在这个不带额外遗忘门的 DeltaNet 更新中，与当前 key 严格正交的查询读出保持不变；非正交方向仍可能受到干扰。单位 key 下，*I*-β*t**k**t**k**t**T* 在 *k**t* 方向的特征值为 1-β*t*，在其正交补空间上为 1，所以旧状态转移的谱范数不超过 1。

对于 GDN/KDA，应把上述推导中的 *S**t*-1 换成已经衰减的 *S*̄*t*。例如 KDA 在 *k**t**T**q*=0 时满足的是

![S_tq=\bar S_tq=S_{t-1}\operatorname{Diag}(\alpha_t)q,](https://wechat2rss.bestblogs.dev/img-proxy/?k=ed6e472e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz905icxtHZkNPWFUiagIPWGicngAHjOY9wUjm01xkJG8XfDUVqSkiaxplgn2ZSCjLcHY5GIxXBu6Q68oib8npclDia7JiboCkpJOoWDFqGA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一般不等于 *S**t*-1*q*。也就是说，正交方向不受本次残差写入影响，但仍会受到遗忘门的作用。KDA 的完整旧状态转移同样不放大：

![\begin{aligned}
T_t&=\operatorname{Diag}(\alpha_t)(I-\beta_tk_tk_t^\top),\\
\|T_t\|_2&\le\|\operatorname{Diag}(\alpha_t)\|_2\,\|I-\beta_tk_tk_t^\top\|_2
\le\max_d\alpha_{t,d}\le1.
\end{aligned}](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e2ba09e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904QhnDs3NAv0jkLauv2Z1H3Lg8GiaxotXAnHJxLVHFY77FZjibCvGVFPkLic8ZjWI2P4FetzN2JoMuUXkjnyvj3tUvzUvR3iaJ4nZY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里假设 0≤α*t*,*d*≤1、0≤β*t*≤1；当数值保护使 ‖*k**t*‖2≤1 时，不放大的结论仍成立，但“β*t*=1 时精确覆写”还需要 ‖*k**t*‖2=1。

## 附3：链式法则

假设 *s*,*k*,*v* 都是普通数字，那么损失是：

![\ell(s)=\frac12(v-sk)^2.](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4010653&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz907hIx8V0YPzCH3HOBPh2QicH63ypibDADiavZ8Faqd99DHU8WEvjicm5pJ1crCXJmuezbTR4QLnMkicsyb4omAywwWe3hIk6KomrROQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对 *s* 求导，要分两层：

* 外层是平方：12*x*2 的导数是 *x*。
* 内层是 *v*-*sk*：对 *s* 求导得到 -*k*。

根据链式法则，把这两部分乘起来：

![\frac{d\ell}{ds} =\underbrace{(v-sk)}_{\text{外层求导}} \cdot \underbrace{(-k)}_{\text{内层求导}} =(sk-v)k.](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2abbd41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904BgZjL9YSE2jOibPYv3B05MmhuWqTgTDreNmIs0IsYZYkFQsic8vD35TyDVziccLXFBVGXtjIqbc7aP2Pet5TPQE3FxwA7TmHetA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 附4: 哈希粒度

在本文配置中，MLA group 和 4 个 KDA group 的 block\_size 都是 640，tail group 不参与 prefix caching 的哈希粒度计算。**未设置 `--prefix-match-unit` 时**：

* `hash_block_size = gcd(640, 640, …) = 640`
* `scheduler_block_size = lcm(…) = 640`

正文中 1984 的尾部停点和 1216 的分叉点示例，另行假设显式设置了 `--prefix-match-unit=64`。此时 `hash_block_size = 64`，而物理 `block_size` 与 `scheduler_block_size` 仍为 640；改变的是哈希匹配粒度，不是物理块大小。

```
group_block_sizes = [  
    resolve_dcp_kv_block_size(g.kv_cache_spec, dcp) for g in groups  
]  
scheduler_block_size = math.lcm(*group_block_sizes)  
...  
hashing_sizes = [  
    block_size  
for group, block_size inzip(groups, group_block_sizes)  
if group.kv_cache_spec.prefix_cacheable  
] or group_block_sizes  
requested = cache_config.prefix_match_unit  
hash_block_size = requested if requested isnotNoneelse math.gcd(*hashing_sizes)
```

|  | `scheduler_block_size` | `hash_block_size` |
| --- | --- | --- |
| 取值 | 所有 group 的 block\_size 的**最小公倍数** | 参与 prefix caching 的 group 的 block\_size 的**最大公约数**；如果设置了 `prefix_match_unit`，就用它 |
| 作用 | 调度器的对齐单位：前缀命中长度、已计算 token 的推进都按它对齐 | 计算 `Request.block_hashes` 的单位：每满这么多 token 算一个链式哈希 |
| 为什么这样取 | 取公倍数，才能保证在这个边界上每个 group 都正好是整数个 Block，命中后各 group 同时可用 | 取公约数，才能保证每个 group 的 Block 都由整数个哈希单位组成。block\_size 较大的 group 每隔 `block_size / hash_block_size` 个哈希取一个即可（`BlockHashListWithBlockSize`），哈希只需算一遍 |

## 附5: 为什么开启 EAGLE/MTP 时，Prefix Cache 命中必须无条件回退一个块（use\_eagle\_block\_drop）？

![配图 21](https://wechat2rss.bestblogs.dev/img-proxy/?k=84b50735&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904MicI92wHeH4aEibrcDaOfGiaibRqGePYJ81ZaicjVmGMATulQFfzALDRmb3Wc7KImSAf5GtXarhGeBz2LWxqyY8CfmsNMqUB0OYb4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Draft KV[i] = f(h[i], t[i+1])，每个位置的 draft KV 都用到了下一个 token。最后一个命中块的块尾位置 k−1 用到的是块外的 t[k]，但 block hash 只覆盖 t[0..k−1]。如果写缓存的请求 A 和后来的请求 B 在 t[k] 上不一样，这个槽位对 B 来说就是错的。多模块 MTP 依赖得更远，块尾最多有 n−1 个槽位受影响。

* 只有分叉点恰好落在块边界上才会真污染。 设分叉点为 d，命中会停在 k = ⌊d/B⌋·B。只有 d % B == 0 时，t[k] 才是分叉后的 token。不对齐时，t[k] 还在公共前缀里，A 和 B 一致，这个块其实是干净的。
* 调度器不存 t[k]，也不存 hidden state，分不出这两种情况，只能按最坏情况处理：无条件回退一个 block（开了细粒度 hash 时回退一个 hash 单位）。
* 共享缓存块是只读的，不能只重写那一个槽位，所以整块重算。

PS:即使整个 prompt 都在缓存里，调度器也要把最后一个 token 重新跑一次前向，因为要拿到它的 logits 才能采样出第一个输出 token。所以命中上限是 num\_tokens - 1。又因为命中按块对齐，这个 −1 会造成两种结果：

* prompt 长度不对齐时，最后一个块本来就没满，不会被命中，−1 没有额外损失。
* prompt 长度正好是 block\_size 的整数倍时，−1 会让最后一个满块整块命中不了，最后这个 token 所在的整块都要重算。比如完全相同的 prompt 重发一次就是这种情况。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14e00c6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYjZ7Hx6Udjjk2BGLzC9ahJq7ibxDd1RGA0c9NYZc1husEsvb3tY4FcWPQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4721ebd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYj5q5PQEOc5ibURPb03vnRibrxC3UR8xzdyATfiawTYRV2vJvBnAIcE1FeQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d2930cba&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYwMjI2MA%3D%3D%26mid%3D2649807939%26idx%3D1%26sn%3D3f07a83e3ddf3f5bd3b97854077f66b1)
