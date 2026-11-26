---
title: "让 Hy4 flash 吐字提速 4.2 倍，混元 DFly2 开源"
source: "腾讯混元"
category: "综合"
score: 84
published: "2026-11-26T14:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499116&idx=1&sn=5e8af49c48d4b3c1d7e06b98d6114160"
tags: ["DFly2", "投机采样", "Hy4 flash"]
---

# 让 Hy4 flash 吐字提速 4.2 倍，混元 DFly2 开源

腾讯混元开源草稿模型DFly2，通过KV与Index共享让Hy4 flash长上下文场景最高提速4.2倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499116&idx=1&sn=5e8af49c48d4b3c1d7e06b98d6114160)

## 内容

腾讯混元 2026-11-26 14:33 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=86147a66&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F7avdgR0YVzIpDJn67ygHlErYpEkmLicicmk7OUhn7qBehSSLO4oxrcORZlLQ7syFpPwBOpAcVs1BDI2Qn9CIylicFxRbL0jMiaWRicNv1nbNZbb8%2F0%3Fwx_fmt%3Djpeg)

专攻长文和 Agent

我们把让 Hy4 flash 模型变得更快的秘密武器开源了。

不久前发布的 Hy4 flash 把上下文拉到了百万级——整份长文档、整个代码库、几十轮的 Agent 轨迹，都能一次读进去。模型开源之后，这也成了社区用得最多的场景之一。

而上下文一长，生成速度就成为了新的瓶颈。大模型每吐一个字，都要把整个模型和全部上下文重新过一遍，上下文越长越慢，这是自回归生成的共性问题。成熟的解法是投机采样，让一个又小又快的「草稿模型」（drafter）先猜几个字，大模型一次性批改，对的采纳、错的重写，输出与逐字生成完全一致，省下的就是吐字时间。

今天，腾讯混元团队开源新一代草稿模型 DFly2，它不替换 Hy4 flash，作用更像是挂在旁边的加速组件，可以在保持模型权重不变、输出不变的前提下，让模型吐字速度成倍提升。

DFly2 专为 DSA 类稀疏注意力大模型和长上下文场景设计，适配 Hy4 flash 的权重及完整训练代码同步开源。

衡量草稿模型好坏主要看接收长度：大模型每批改一次能采纳几个草稿字，越大越快。

![https://wdoc-76491.picgzc.qpic.cn/MTY4ODg1NDI2MDc0ODU2Mw_983606_JH65oSq7-S391kg6_1795666587?w=15000&h=7440&type=image/png](https://wechat2rss.bestblogs.dev/img-proxy/?k=89c5aa8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzKHzqxWzDCN0kkA8MWgNpLl6kJWGictNBF76NsHjUJCtF0fW54iaRbAIWDhwlAujBX7cuvXUnPqPU1l24iczcQYibEkrCias4dBmM8A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

DFly2 实现了：

1、同等训练条件下表现更优

Hy4 flash 在19 个公开评测集上，DFly2 的接收长度与加速比整体优于 DFlash 与 DSpark，长文与 Agentic 优势更明显，平均加速比较 DSpark 分别高约 12% 与 30%，单项最高提速 4.2×。

2、对比开源方案同样占优

与主流开源模型自带的 DSpark 相比，Hy4 flash 的 DFly2 在 Agentic 与真实任务（WorkBuddy）上接收长度领先 10.4% 。

DFly2 最大的亮点是极致复用目标模型：每个 draft 层直接共享目标模型对应稀疏注意力层的  KV cache（KV Share）和 indexer 选出的至多 2,048 个位置（Index Share）。由此带来三点优势：

* 计算开销固定：每个 draft token 至多关注约 2K 个 key，注意力复杂度与上下文长度无关。
* 零额外 KV 显存：无需为 drafter 单独维护 KV cache。
* PD 分离友好：不参与 prefill，P→D 仅额外传输一个末层隐状态。

**目标场景：DSA 稀疏大模型 × 长上下文**

DSA 类稀疏注意力让每个 token 只看 indexer 选出的至多 2,048 个关键位置，上下文因此能拉到百万级，Hy4 flash A12B 采用这一路线。长文档、代码库、多轮 Agent 等长上下文场景最需要投机采样提速，但 drafter 在这里面临两个难题：

1、上下文越长，drafter 算得越贵、存得越多：在整段上下文上做稠密注意力，计算随长度增长；每层还要单独存一份 KV，和目标模型自己的 KV cache 抢显存。

2、目标模型只看关键位置，drafter 却看不准：全量注意力太贵，只看滑窗又会漏掉 indexer 选中的远处位置，而那正是目标模型预测下一个 token 所依据的信息。

在这类场景下，业界现有的草稿模型往往需要在全局视野与计算、显存开销之间做出取舍。而目标模型在前向中已经算好的 KV 与稀疏索引，恰好为兼顾两者提供了可能。

**DFly2：极致复用目标模型，全局视野，算存双省**

![https://wdoc-76491.picgzc.qpic.cn/MTY4ODg1NDI2MDc0ODU2Mw_967572_9fIcrW3YiBX57R4Y_1794915042?w=7260&h=5052&type=image/png](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd281954&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzK9FoDTFsxF2wwrg9iaaia82iaI3EJZ0gLPKw6mQweytaECfvExHStmpHyPlFPsR83h9RPf9JnWKN5nWbLxjdCBSGibYkf3CtJUrbI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

DFly2 沿着这一思路走到底，不只复用 KV 与稀疏索引，连权重和末层隐状态也取自目标模型，drafter 只学自己必须学的部分：

1

KV Share + Index Share，看得远、算得省：直接读目标模型的 KV cache，只看 indexer 从全文挑出的至多 2,048 个关键位置。远处的关键信息照样看得到，注意力开销却不随上下文增长，也不占额外显存。

2

Hidden Correction + 末层隐状态，预测更准：沿用 DFly 的轻量修正头，用前一个 token 逐位修正当前预测；再把目标模型的末层隐状态注入 block 首位，补上复用 KV 唯一缺少、也最直接的预测信号。

3

架构之外，训练上我们提出 DFly-OPD，一种免 rollout 的轻量在线蒸馏：让 drafter 在自己起草的候选上接收目标模型打分，使训练与推理保持一致。相比 Draft-OPD，它省去了整段 rollout，只比 SFT 多一次目标模型前向。

**实测对比：长文与 Agentic 场景优势显著**

### 同等训练条件下：DFlash / DSpark / DFly2

![https://wdoc-76491.picgzc.qpic.cn/MTY4ODg1NDI2MDc0ODU2Mw_99660_w2J8ESRItry31uLL_1795515257?w=2160&h=2070&type=image/png](https://wechat2rss.bestblogs.dev/img-proxy/?k=a28711b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzKMmRxiaCIPEAmtIbeJfMOWNhSvqmdWI9NZlo7ZqEib0w266VmPsq46Xg4X0mADrKnEoYkc42gg5yj5CIVicg9mdjad7u0CZaDdBU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

长文：上下文越长，DFly2 领先越多。 相对 DSpark 的接收长度提升从短文约 4% 扩大到 128K 约 18%，长上下文上仍有约 3.2× 加速。

Agentic：接收长度最高提升 68.5%。 agentlongbench 上 A12B 达 4.20×；4 项平均加速约 3.2×，比 DSpark 高约 25%。

**对比开源方案：DFly2 的接收长度显著更高**

我们还把 Hy4 flash 自带的 DFly2，和主流开源模型的 DSpark 放在同一批评测集上比较接收长度。在 DFly2 重点面向的 Agentic 与真实任务（WorkBuddy）场景，贪心与采样两种解码下 DFly2 的接收长度都更高。

**![https://wdoc-76491.picgzc.qpic.cn/MTY4ODg1NDI2MDc0ODU2Mw_365609_SP47a2eQIrN3Qt9J_1795488537?w=2160&h=1320&type=image/png](https://wechat2rss.bestblogs.dev/img-proxy/?k=d11d8e3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzLibmH0E9ibuVtAHZ8xIMIpjeraNuETGunrBQp6KvO7K97iaEWNm0uDB97E7IzYRwicZCnm8eqviblmJ79r5pzxIs0Siaz89j6nibNopU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**AngelSpec：更高效的训练，更开放的生态**

DFly2 依托 AngelSpec 完成训练。AngelSpec 采用推训分离架构：vLLM 推理集群在线生成目标模型隐状态，经 Mooncake 高速传输至训练集群，两侧独立扩缩。在此基础上，本次围绕训练效率与开源生态带来以下升级：

1. 在线、离线混合训练，隐状态一次生产、多轮复用：新增离线与混合模式。首个 epoch 在线训练时将隐状态无损落盘，后续 epoch 直接回放缓存，不再依赖推理引擎；训练吞吐不再受制于隐状态生产，推理算力也随之释放。
2. DFly-OPD 训练基建：为 OPD 单独拉起 Hy4 flash 打分引擎，训练每步先把主干预填进前缀缓存，再把每条草稿分支作为独立请求复用前缀批量打分。 MTP、DFly2 均已接入。
3. 更大规模训练：通过优化通信与显存瓶颈，配合序列并行策略，支持 256k 上下文下的更大规模训练。

![https://wdoc-76491.picgzc.qpic.cn/MTY4ODg1NDk3NDc0NjAzMA_808103_ENTzXsXw82olEqYK_1795607753?w=2560&h=1476&type=image/png](https://wechat2rss.bestblogs.dev/img-proxy/?k=48a32656&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzLuh6icRs9V0yfpXeBCib9aVlXwjlMtUZ981IpteuPlxc7TNkIoswgs6flzE3sILjArgFVRqj8719SlhcmsRjIMw3XqKDfPPRwH8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**PD 分离部署：KV 零冗余，prefill 零侵入**

在长上下文推理中，Hy4 的单层 MTP 要在 Prefill 端为新处理的 Prompt 位置额外计算一层 KV 和索引缓存，再传到 Decode 端。DFly2 在 Decode 端起草，直接复用主模型的历史 KV 和稀疏索引。

Prefill 端复用主模型的前缀缓存。 MTP 的前缀末端依赖下一个 token，命中后要退回一块重算，DFly2 的 Prefill 端只运行主模型，可直接复用该块，P→D 只传主模型的历史缓存。DFly2 沿用原有的 KV 和首 token 交接流程，以 Hy4 的 FP8 MLA 配置为例，完整传输 128K 上下文时，DFly2 比 MTP 少传 98.5 MiB，约占原历史缓存总载荷的 1.44%，两端也各少存 98.5 MiB。

Decode 端复用主模型选出的历史位置。 DFly2 将五个起草层分别映射到对应的主模型层，沿用验证时在有效前缀末尾选出的 top-2048 索引，直接读取历史 KV，省去重复检索和独立的 Draft 历史缓存。同一服务上，两种方案均起草 4 个 token，输入 32K、输出 512、并发 512 时，DFly2 的端到端输出吞吐比 MTP 高 26%。

**结语**

## DFly2 是腾讯混元在 DSA 稀疏大模型投机采样上的一次探索，它尽可能复用目标模型已有的 KV、稀疏索引与权重，进而能够在长上下文与 Agent 场景中展示出显著的优势，且上下文越长，优势越明显。DFly2 权重已随 Hy4、Hy4 flash 开源，训练代码已集成至 AngelSpec，欢迎大家试用与反馈。

开源地址：

* GitHub：<https://github.com/Tencent/AngelSpec>
* HuggingFace：<https://huggingface.co/AngelSlim>
* Paper: <https://arxiv.org/abs/2611.34776>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=291e8f9b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwODU2OTQyNQ%3D%3D%26mid%3D2247499116%26idx%3D1%26sn%3D5e8af49c48d4b3c1d7e06b98d6114160)
