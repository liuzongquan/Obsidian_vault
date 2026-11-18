---
title: "推理提速5倍，腾讯 HiGR 详解"
source: "AINLP"
category: "人工智能"
score: 82
published: "2026-11-18T09:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457196&idx=1&sn=e947e900b3af213b699f00995ef39a63"
tags: ["HiGR", "生成式推荐", "推理提速5倍"]
---

# 推理提速5倍，腾讯 HiGR 详解

腾讯TRS推出列表级生成式推荐框架HiGR，采用PCRQ-VAE、HSD与列表级ORPO，未启用KV cache时推理较OneRec-Beam提速超5倍，已上线多场景。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457196&idx=1&sn=e947e900b3af213b699f00995ef39a63)

## 内容

原创 NLPer 2026-11-18 09:26 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a564569&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvlbLwEH8VPRjn5ApLAfGvBnKOwP0cYibTRGiasXfBGh1xEDA7IQxkbnftQBjQdzbyNjaSHQG9oxrP0mu8H3Uc0gQvAibZCkzuGZDA%2F0%3Fwx_fmt%3Djpeg)

生成式推荐的三道关

刚刚结束的 CIKM 2026 大会，腾讯 TRS 团队推出了一套列表级生成式推荐框架 **HiGR**，把用户一次看到的整组内容交给模型规划和生成。这项工作，已经在腾讯资讯、视频、网文等多个场景上线，服务数亿用户。

HiGR 属于TGR 系列模型之一。TGR（Tencent Generative Recommendation）是腾讯 PCG 打造的一体化生成式推荐技术解决方案，已经集成到 TRS 推荐引擎平台：<https://trs.tencent.com>。

TGR 以生成式范式重塑推荐系统，涵盖统一语义 ID、生成式排序、端到端生成、大模型推理增强与推荐系统递归自我改进等方向。目前，TGR 已在腾讯新闻、视频、网络小说等业务的10多个场景规模化落地，助力观看时长、广告收入与新用户转化等核心指标提升；相关成果已在 AAAI、ACL、CIKM 等国际顶级会议发表多篇论文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6f0c55f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmAsDL1sJCbyPam2GFTgicEBlybALUk9KtibmTj7GYWfM81icEb4FXF06Z0wg495Fbkr7aGRQVAqvWPCULRqpmYwWTb4hOjqejOia4%2F640%3Ffrom%3Dappmsg)

HiGR 聚焦的是这些业务中的**列表推荐（Slate Recommendation）**。在视频流、资讯流、小说推荐里，用户一次看到的往往是一组按顺序排好的内容。推荐得好不好，不只看每一条准不准，还要看谁排前面、内容之间能不能搭配，以及会不会过于相似。

工业界常见的做法，仍然是先给候选内容逐条打分，再通过规则或重排拼成列表。每条单独看都值得推荐，放在一起却未必合适：几条高度相似的内容挤在一屏里，单条相关性很高，整组的体验仍可能不好。

HiGR 把列表的组织提前到了生成过程中：模型结合用户兴趣和前面已选的内容，规划下一个位置，再生成对应物品的 ID。它再通过列表级偏好训练，把排序、兴趣匹配和多样性一起纳入优化。

## 生成式推荐的三道关

要直接生成推荐，得先把内容库中的物品变成模型能够生成的表示。生成式推荐用语义 ID（SID）把物品编码成一串离散 token，模型生成这些 ID，再映射回实际内容。

但从生成一件物品，到安排好整组内容，还有三个问题。

**SID 前缀缺少稳定的语义。** 现有编码空间中，语义相近的物品不一定共享相近的前缀。模型即使想控制某个位置推荐什么类型的内容，也难以沿着前缀稳定地规划，整组列表的相关性和多样性就不容易引导。

**逐 token 搜索拖慢列表生成。** 一组列表有 M 个物品，每个物品有 D 个 SID token，就要解码 M×D 个 token。沿整条序列逐 token 做集束搜索（beam search），会带来较高延迟；同时，一件物品内部的语义细节与物品之间的衔接，都混在同一条长序列中建模，缺乏对 item 内 SID 关系和 item 间 SID 关系的建模。

**训练目标没有直接对准整组体验。** 只优化下一个 token 的预测概率，并没有直接告诉模型：同一批内容怎样排序更合理、哪些更符合真实兴趣、怎样避免重复推荐。能生成一串合法 SID，不代表这组列表就值得看。

HiGR 对这三个问题分别作了处理：PCRQ-VAE 让 SID 前缀形成可用的语义层次，HSD 将物品之间的规划与物品内部的生成分开，列表级 ORPO 再把排序、兴趣和多样性纳入偏好学习。

在相同模型设置和硬件环境、未启用 KV cache 时，HiGR 相对 OneRec-Beam 实现了**超过5倍的推理提速**。线上 A/B 测试中，人均观看时长提升1.22%，人均视频播放提升1.73%；相同吞吐下，相对 OneRec 的 GPU 需求减少约60%。

下图中，上下文编码器读取用户画像与行为，规划器决定各个位置的偏好，共享的小生成器再把偏好落实为具体物品。

![论文图1b HiGR的整体架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f05163e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlqbN3BKQRmdYJ181FbkRoibwG3cib4j4XPSqkqEYRciajynSceCoIY3viacBFlf2P4llpwic91NSHiaq4YlK7RdYXyLasG66efrCMXs%2F640%3Ffrom%3Dappmsg)

论文图1b HiGR的整体架构

## 给语义 ID 建立层次

HiGR 使用 PCRQ-VAE，将物品的连续表示转换成多层离散编码。

编码器先把物品 embedding 映射到隐空间，残差量化再逐层选取码字：第一层表达一部分信息，后续层继续编码尚未表达的残差。一件物品由此对应一串 SID，多个码字向量相加后用于重构。

论文的实验配置使用3层码本，每层1024个码字。

![论文图1a PCRQ-VAE构造语义ID](https://wechat2rss.bestblogs.dev/img-proxy/?k=08a61ba2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnZkq8H1rgFTaicXfsBviaryI0tRUGvjlr4f4XDIz9DcJzSRohfPYO5FbeZSNoun4edwiakcicpgngelcLceQQns0sp1n7faVoHgyk%2F640%3Ffrom%3Dappmsg)

论文图1a PCRQ-VAE构造语义ID

普通残差量化主要关心重构，语义相近的物品不一定得到相近的前缀。这样一来，规划器即使知道接下来想推荐哪类内容，也不容易在离散空间里找到稳定的方向。

普通 RQ-VAE 逐层优化残差与码字的匹配，前面几层如果把残差压得过小，后面的码本就难以继续表达细粒度信息。PCRQ-VAE 用全局量化损失约束各层码字向量的总和，直接与原始隐表示对齐，让完整编码承担重构目标。

重构之外，模型还需要知道哪些物品应该靠近。

PCRQ-VAE 在前几层增加了基于 InfoNCE 的对比学习。语义邻近或消费共现的物品被拉近，同一 batch 中的其他物品作为负样本，拉开距离。前缀由此更适合表达共享语义，最后一层则保留细粒度区分，不加同样的对比约束。

论文表2将两种能力放在一起检查：Collision 看不同物品挤进相同完整 SID 的比例，Concentration 看共享前缀的类目纯度，Consistency 看前缀组内两两物品的类目一致性。

![论文表2 不同前缀对比约束下的编码质量](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b53583f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkTMiaDYDiawZib7hfvGW3XDE9ONA0JNCbbxPdPGsKrlLSQD8BEP490IabSFVQmuWpxpSqianUwVgIBsiaK8iaYJh0QB1iaq3OMXT5GnA%2F640%3Ffrom%3Dappmsg)

论文表2 不同前缀对比约束下的编码质量

对前两层加入对比约束后，碰撞率从普通 RQ-VAE 的2.98%降到2.37%，类目集中度达到93%，一致性从55.77%升到66.47%。

如果连最后一层也拉近，一致性还能升到69.32%，碰撞率却增至8.73%。共享语义变强了，完整编码分清不同物品的能力却受到损伤。

所以 HiGR 只约束前 D−1 层，给最后一层留下区分身份的空间。规划器由此获得一个有语义层次的空间，后面的生成器也仍能找到具体物品。

## 把规划和生成分开

HiGR 的核心是分层列表解码器 HSD。

一般的 token 级列表生成，需要沿着“物品1的第1个 SID、物品1的第2个 SID……物品2的第1个 SID”持续解码。列表越长，重模型参与的细碎步骤越多。

HSD 把主干的自回归粒度提升到物品级。规划器看到用户上下文和前面物品的偏好表示，预测下一个位置的物品偏好向量；物品生成器以这个向量为条件，再生成该物品的 SID。

具体实现中，Context Encoder 把用户画像与历史行为编码为上下文 C，规划器和物品生成器都通过 cross-attention 读取它，C 作为两阶段共享的 Key 和 Value。规划器输出的偏好向量经过一个轻量线性投影，再交给物品生成器。

![论文图2 分层列表解码器](https://wechat2rss.bestblogs.dev/img-proxy/?k=4fb1e8b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmYs4arur2Aklciblicx8gxQTvdt88oHlLbV8YW8j3YmaH3ibml52ngcAqOlrENx0iaklqNhrgXNJtyWsuxL4nOGpelBVo2Y7691N4%2F640%3Ffrom%3Dappmsg)

论文图2 分层列表解码器

分层列表解码器的推理按如下方式运行：

1. 规划器从 BOS 和用户上下文出发，给出第一个位置的偏好。
2. 小生成器根据这个偏好，依次生成该物品的几个 SID。
3. 这些 SID 对应的 embedding 相加，形成物品表示，进入后续位置的规划。
4. 同一个小生成器继续处理下一个位置，直到列表完成。

各个位置共享生成器，所以可以支持不同长度的列表。自回归仍然存在，只是物品之间的规划和物品内部的编码生成，分别交给了不同的模块。

搜索也随之改变：规划器使用贪心解码，beam search 留在每个物品内部的短 SID 序列里。模型不再需要对整条长列表维持同样庞大的搜索空间。

原来 beam 宽度 B 与整条 M×D 序列的重模型计算绑在一起；分层以后，较重的规划器处理 M 个物品位置，带 beam 的搜索则交给小网络，在每个物品的 D 个 SID 上进行。

规划阶段还有一项列表内多样性约束，降低不同位置偏好向量的相似度，避免在具体物品生成之前，就把几个位置安排得过于接近。

![论文表3 解码器关键组件的消融实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=195c3c71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkpDtX5bFbG4F93Hl2R1QuDPYnNHTM22JAcopMtAZkoM9quLXCfCfZoCu4k1OoyyPVlGzQHnmhnsJzlG9Af24kicPTrRZIZNS30%2F640%3Ffrom%3Dappmsg)

论文表3 解码器关键组件的消融实验

表3把上下文、规划约束和参数共享分别拆开测试。去掉上下文表示，NDCG@5 从0.0753降到0.0664，说明物品生成需要持续读取用户条件。去掉规划层的多样性约束，NDCG 几乎不变，但 ILD 从0.62降到0.59。

给每个位置单独配一套生成器也没有带来明确收益，这组实验的 NDCG 为0.0748。共享生成器既减少参数，也便于处理不同长度的列表。

**计算应该多花在规划，还是多花在落到具体物品？** 论文在总共16层的配置下，做了不同分配。

![论文表5 规划器与物品生成器的层数分配](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e57284c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlrMkPloSiaP8SgckSLFNVUZmdTcx6qcnuLiaRHPkYknw6jxjSz8yfTqnRmkK4AveZnN7qPcT0Ekp0LMTb11p8KTdUQv4zH0Pcjc%2F640%3Ffrom%3Dappmsg)

论文表5 规划器与物品生成器的层数分配

默认配置是14层规划器加2层物品生成器。改成12加4，NDCG@5 从0.0631小幅升到0.0635，但相对延迟增加到1.355倍；继续把层数挪给物品生成器，效果和速度反而一起变差。

对这组实验，14加2取得了更合适的质量与延迟取舍。较重的模型保留在全局规划，已经有明确偏好条件的 SID 生成则可以做得更轻。

## 让反馈针对整组列表

能生成合法 ID，还不等于能生成好的推荐列表。

HiGR 使用列表级 ORPO，把用户隐式反馈转成正负列表对。正列表来自用户实际消费的物品，并按反馈强度排序；负列表则有三种构造方式。

三类负样本分别针对**排序保真**、**真实兴趣**和**列表多样性：**

**第一种只打乱顺序。** 内容没换，让模型学到同一批物品也有更合适的排列。

**第二种替换内容。** 用负反馈或无效曝光的物品替换正列表中的物品，区分用户真正感兴趣和只是被展示过的内容。

**第三种制造重复。** 固定第一个物品，后面不断放入语义最相近的物品，让模型识别内容过于集中的列表。

![论文图1c 列表级偏好对齐](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d10fabf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnW6iaiczRDJ8IllH3Iyia8LG0JjbaN6WWB1SEwLib5Mfeiaf0vibnYyBwxRkaWhfEZCB4tgWlYCGavu4ue8jaN88l5PFc2piaqzgzf5o%2F640%3Ffrom%3Dappmsg)

论文图1c 列表级偏好对齐

ORPO 对同一用户条件下的正负列表计算赔率差。论文先把每一步预测概率转成 log-odds，再沿整条 SID 序列求和，形成列表级比较。训练同时保留正列表的监督学习项，并推动正列表的分数高于负列表。

前一项让模型继续学会生成真实的物品序列，后一项让它区分“都能生成”时哪一组更好。两者在同一个模型中优化，不需要额外加载和运行参考模型，也就省去了参考模型的前向计算和显存占用。

三个偏好目标的作用，可以从表6中分开看。

![论文表6 三种偏好目标各自带来的变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b67b43f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkEFvOeZUk0B03uB18sKK3u4mJcoFQx4trZDqBiaoTLmELWawYowbqficiaJc08FFMfSXNF3yyricvf3qrvA9iczvs8eN4jmz1XkiaW0%2F640%3Ffrom%3Dappmsg)

论文表6 三种偏好目标各自带来的变化

表6中，仅训练多样性目标时，列表内多样性指标 ILD 最高，达到0.64，但 NDCG@5 为0.0780；三个目标一起训练，NDCG@5 达到最高的0.0831，ILD 为0.62。无偏好对齐时，两项分别为0.0753和0.52。

论文还单独比较了不同对齐方法的列表内多样性。工业数据上，DPO 的 ILD 为0.57，ORPO 为0.62；KuaiRec 上分别为0.60和0.63。

![论文表4 不同对齐方法的列表内多样性](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c86eb75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkTYK5os8JMU0Iia3iaXjRcexia8wa3quSoDwZTm8o8JwuoSnPo10AyF5uxXXQ9AjAMERib39te9Fa8wHllbCl3RFzcIHqgTltuEgI%2F640%3Ffrom%3Dappmsg)

论文表4 不同对齐方法的列表内多样性

## 推荐质量的提升

实验使用腾讯工业数据和公开 KuaiRec 数据。工业数据预训练包含10亿条样本，选取其中3%用于后训练；KuaiRec 按时间构造用户序列，采用 leave-five-out 做列表评估。

表1里的 Impressions 指标衡量对曝光列表的建模，Effective Views 和 NDCG 则关注有效观看等正反馈列表。这几列分别对应曝光模式与用户实际消费。

![论文表1 工业数据集部分](https://wechat2rss.bestblogs.dev/img-proxy/?k=d562bcbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmC7tLcVSn4DwrU50UIyVY2L6lYVscgUwu6oh1IR5Jnmdo7PxLd6icmibicMxaichWowialzMgSyLfx6siag4gRSEib8MLTuZpUMib5wPE%2F640%3Ffrom%3Dappmsg)

论文表1 工业数据集部分

先看相同25M参数规模的工业数据结果。对比 OneRec，HiGR 的有效观看 Hit@5 从0.1603升到0.1945，NDCG@5 从0.0589升到0.0714，提升都在21%左右。

其中，尚未做偏好对齐的 HiGR，NDCG@5 已达到0.0631；进一步训练后升到0.0714。结构设计与后训练分别贡献了一部分收益。

公开数据集上的幅度不同。KuaiRec 的 NDCG@5 从0.1496升到0.1574，约提升5.2%。

继续增大 HiGR，100M 版本在工业数据上的 NDCG@5 达到0.0831，高于25M版本的0.0714。论文还把规模扩展实验覆盖到0.05B至2B：随着参数增加，收敛损失下降，NDCG 持续上升。

![论文图4 模型规模与损失及NDCG的关系](https://wechat2rss.bestblogs.dev/img-proxy/?k=46b97abc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvncQLaODSCZ5Uypia7M9Ria86da8GPSA6NzL6adL8Vg9IuDuiaBOak36wjTeuooV2kHpbIwFwIicCGgfj74Kic41nxk4QOXmLeHAnBI%2F640%3Ffrom%3Dappmsg)

论文图4 模型规模与损失及NDCG的关系

## 5倍提速

在相同模型设置和硬件环境下，不启用 KV cache，HiGR 比 OneRec-Beam 快了超过5倍，Recall@5 也高出5%以上。

![论文图3 HiGR与OneRec的质量效率比较](https://wechat2rss.bestblogs.dev/img-proxy/?k=12a165ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkjxNic4TowMdpicK2OWm7TQ1V67ZZM8R5NwBHhSJV2GYc0myiaDKpEkzY11j4nzz5Jug0gn3xL0Fu59vnOOZ12licfKWwVUJoaFQE%2F640%3Ffrom%3Dappmsg)

论文图3 HiGR与OneRec的质量效率比较

图里，横轴越靠右表示吞吐越高，纵轴越高表示 Recall@5 越好。OneRec 改用贪心解码也能跑得快，但召回明显下降；HiGR 把星标推到了右上方。启用 KV cache 后，它仍保持了较好的质量与效率组合。

除了 FlashAttention 和 KV cache，也会优化 beam search，减少搜索中重复的序列复制和计算。

论文部署部分给出的结果是：**相同吞吐下，P99 延迟控制在50毫秒以内，相比 OneRec，GPU 需求减少约60%。**

## 最后

HiGR 已经进入真实业务，在腾讯 TGR 体系中负责列表级生成。训练依次完成 PCRQ-VAE 编码学习、HSD 预训练和 ORPO 对齐；上线后，模型根据实时用户特征生成 SID，经索引取回实际物品，再完成去重、可用性、安全及业务过滤，返回给用户。

论文用腾讯商业媒体平台5%的真实流量做 A/B 测试，对照的是原有多阶段推荐系统。这组实验中，人均停留时长提升1.03%，人均观看时长提升1.22%，人均视频播放提升1.73%，人均请求数提升1.57%。

研发团队公布的其他业务测试中，一组场景的 CTR 提升0.68%、广告收入提升0.56%；另一组场景的人均观看时长提升1.14%、人均视频播放提升0.88%。

![HiGR在三个业务场景中的线上结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=92b81049&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvm3UJCzrs16sDHxNPLBR6COibLDJKGKaJS6ibsSWiaAhfem60meOFkCw951lhZcG50Uibj94EaJ1B93HozGxQicJynbjn2YQhPW1nvI%2F640%3Ffrom%3Dappmsg)

HiGR在三个业务场景中的线上结果

这些流量产生的曝光与消费日志会回到训练链路，也会成为后续列表级偏好学习的依据。

SID 在这里也成为了模型规划列表时可用的语义接口。HiGR 把推荐的组织单位推进到一整组内容，让排序、搭配和多样性能够在生成过程中共同考虑。

HiGR 目前已经在腾讯多个业务场景落地，在提高观看时长和播放量的同时，也减少了部署所需的 GPU。

## 参考链接

* HiGR 论文 v5：<https://arxiv.org/abs/2512.24787v5>
* CIKM 2026 官方主页：<https://cikm2026.diag.uniroma1.it>
* TGR 技术报告：<https://arxiv.org/abs/2609.00986>
* TRS 推荐引擎平台：<https://trs.tencent.com>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=782eb10d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650457196%26idx%3D1%26sn%3De947e900b3af213b699f00995ef39a63)
