---
title: "国行 iPhone AI 落定，端侧模型的拐点出现了。"
source: "AI产品阿颖"
category: "人工智能"
score: 70
published: "2026-12-04T12:48:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247589089&idx=1&sn=70ef292eae13f7834489d85e87bc2d24"
tags: ["MiniCPM5-15B", "端侧模型", "面壁智能"]
---

# 国行 iPhone AI 落定，端侧模型的拐点出现了。

KOL分析国行iPhone AI落定后的端侧模型趋势，并介绍面壁智能MiniCPM5-15B-A2.5B的端侧Agent能力与解码速度。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247589089&idx=1&sn=70ef292eae13f7834489d85e87bc2d24)

## 内容

原创 阿颖 2026-12-04 12:48 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db919356&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBllJR1y48sgEJia9UhDZTJXrDibVZ3McAqGicrtbRekgkibdsa79gC2clJfjPL9MT60x7fEMILShvjptOkrC06hYbL9m0UH1FDvYs0%2F0%3Fwx_fmt%3Djpeg)

国行 iPhone 的 AI 功能终于落定，12 月就能用了。

再加上最近 Personal Agent 的火热，感觉大家越来越关心 AI 的隐私问题。毕竟，这玩意需要接触的个人隐私数据实在太多。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4a9f73a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBmS5zUia5k64ISVla9qLICw58zAgou32iaiaU3tc79cvxsshzR5xFu6qsAaLTGTFHA69yrrdHibyysMjLQaSibsd61VARI5Xicdu5h5U%2F640%3Fwx_fmt%3Djpeg)

**看来，端侧模型的价值，开始真正显现出来了。**

但现在大家对端侧模型还是存在很深的误解。

有一种非常典型的暴论，就是只要沿着 Scaling Law 不断提高云端模型的智能上限，等模型足够聪明了，再蒸馏出一个小模型就行了，端侧模型根本不需要专门去研究。

但你去看苹果自己的端侧模型技术报告就会发现，即使苹果已经拥有云端大模型，它仍然需要为端侧模型单独设计架构、训练方案，甚至专门构建用于蒸馏的教师模型。

因为端侧模型面临的是一个不同的优化问题。云端模型可以通过扩大参数规模来提高智能上限，但端侧设备的内存、算力和功耗都有非常明确的限制。

**如何在这些限制条件下，尽可能提高模型的智能水平，本身就是一个独立的技术命题。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ce19eae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlNrZseKtl8rapFDpFsErRLn2y5YRgxbQEyiaoibWD0XHBc9V8Wyr1ZEeDWLqPLL2naJJFnIajLibeh45ic6QaQoLu4IBCLwscAZSY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

蒸馏当然是非常有效的技术手段，但它并不能替代端侧模型自身的技术创新。

大家如果关注今年端侧模型的发展，就会发现一个很有意思的现象。

虽然 Agent 能力在云端大模型上已经相当普遍了，**但在 20B 以下、能够在手机等端侧设备上流畅运行的模型中，真正具备实用的通用 Agent 能力的，仍然没有。**

今天我想分享的就是这个方向的新趋势。

面壁智能发布了一个新的  MoE 模型，MiniCPM5-15B-A2.5B，总参数量为 15B，激活参数量只有 2.5B。

面壁智能这家公司，我之前写过，它是国内 All in 专门做端侧大模型的创业公司，过去几年在这个领域做了非常多原创性的技术探索。

MiniCPM5-15B-A2.5B 这个模型同时做到了三件事：

1、具备驱动通用 Work Agent 和 Coding Agent 的能力，可以接入 Codex、Claude Code 等主流 Agent 框架。

2、在 iPhone 18 Pro Max 上，约 3GB 内存占用的情况下，解码速度达到 30 tokens/s。

3、通过 Test-Time Scaling，在今年的 IMO 数学竞赛评测中取得了金牌水平的成绩。

这是他们在 AA 上的成绩：

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fc587e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmorXpusQUUTGFXlicjYOZu6MARJMNq8n7aXh86QXh0yiakfSXXCVpeQYjMuNsxL0lsh8ciaDwWwfudYHTXrSgHMfn9Sv07ibzHZ4g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面这张图是具体的评测数据，我没有截全。大家可以看到，**MiniCPM5-15B-A2.5B 在数学证明、复杂工具调用、软件工程以及办公 Agent 等任务上，优势还是比较明显的。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=77dcb265&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkib2ULnTRIqZD6S5PObjjv3Jic22IgKYvh40P86bCFXd3RExOq2nzsYCFflCoOwIxGDJXRmED1nBdfeRiaScpxVAXGQFysnDthdI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对于端侧模型来说，这个方向很有价值。

因为我们未来希望部署在个人电脑和手机上的模型，越来越需要具备解决实际问题的能力。单纯提高知识问答的正确率，已经不够了。

在此之前，端侧模型已经能够完成知识问答、简单的推理类任务。

**比如让本地模型读取日历、查询天气，再给用户生成一份出行建议，这种任务的执行路径比较明确，对模型智能水平的要求并没有那么高。**

但如果给它几十份文件，让它读取数据、编写 Python 脚本，最终生成一份完整的财务分析报告，这种任务就够呛。

因为这类任务的执行路径并不固定，中途可能出现各种预料之外的问题，模型需要根据实际情况不断调整自己的方案。

我拿了一份电商经营数据，测试下 MiniCPM5-15B-A2.5B 的多轮表格分析能力。

这个工作簿里有 9 到 11 月的订单、退款和投放数据。我想让它帮我搞清楚：11 月的销售额更高，利润贡献是不是也更高？

这个任务还是有一定难度的。**因为工作簿里有专门的业务统计口径，而且部分投放费用是缺失的。**

模型需要自己读懂这些规则，判断哪些数据暂时算不出来，哪些数据仍然可以拿来做比较，最后生成一份 Excel，把月度汇总和各个店铺、渠道的明细都列出来，方便我逐项核对。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=459a7b60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBnias0UXxAlv5iaR2m0H1gBK4aXcBtbxhwrD7iaNo5y7ibLicszLiahBTeMNmEoabvepKiaSiawbicxmBjRH7iatD20srk8iatBRE5ZweLLyU%2F640%3Fwx_fmt%3Djpeg)

这是最后的它生成的结果。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c58cf234&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBlZBPGVa5TQiac7fEvUQJT2Cq25e5icuvlqqgyMDBib0kPxe5Gszx4NhZrswwx5WqnkzZDa3ibuMIZMNBWKmBrmsVgC65teIreibe6g%2F640%3Fwx_fmt%3Djpeg)

**大家可以看一下它中间的分析过程。**

为了弄清楚 11 月的投放前贡献为什么下降，模型算了一下，发现 11 月比 10 月少了 13,100 元，但它找到的两项原因加起来，只能解释其中 5,875.41 元的降幅，还有 7,224.59 元没对上。

**于是它又回头去查原始数据，看看是不是漏掉了某个渠道。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6d804a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBmaGFQNf9l9ibEbMlAN1TpRJ4Aia7oTN0Vg0ylPtr1mGoVSiaQ5YcnW6qedbLzTNULtYKjicrosM6QtJf85t4RuMZAibGuwALL30UTU%2F640%3Fwx_fmt%3Djpeg)

最后，模型生成了一份 Excel，还专门运行了脚本，重新读取文件，确认文件能够正常打开。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=16b69c83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBl9eXVeGTp1ITybHlSx2KwyLm121rniazHD2A5vAv6bhqMcKsOSMaiaYMtNcpIHpf6ue4JHja9WibZGpq4sZqudVKSDk3MH8saiack%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整个 Excel 里有 7 张工作表，包含月度汇总、店铺和渠道明细、投放覆盖情况以及退款处理明细等。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2ae68a8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBkvKn0TeGuLpoJqwdaYUchichNdnEEaeslarA3iaFmftEawCIxvsw7081lT3oxYoQ0vKfrHoACYlML89AnUcJVZ4mg2z4HMQ8t1I%2F640%3Fwx_fmt%3Djpeg)

**MiniCPM5-15B-A2.5B 给出的判断是，11 月卖得更多、利润贡献也更高的说法不成立。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f8eab19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBkbb1Vy3Biaa4adSh44h7tQJF8k9a9mWImQFIyodhWnPd4PQxkygrCjMP1PJUh9xAbHgM3aYvSTtfRibml9RyR4oUeNrh2EGEJUU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型发现部分投放费用缺失后，于是我补上了 S03 店铺 11 月的 7,520 元搜索广告费。

模型先回头检查了一下原始数据，确认这笔投放费用之前确实没有记录，然后按照第一轮的统计口径重新计算。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e9cd4165&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBk5udibOia0s2vg9UBzlG109mvZFupgAQqsZEogyDsNcfqYj77BkNnNalvLufkKp0ffcxwZ7epgdole0KfSTExP2mcurrGnVFxA8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

重新计算之后，它推测出了合理的逻辑。这一点还是很不错，**这么小的模型，不断地调用工具，然后推理分析的能力，很惊艳。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d0cb27a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBm4p4PiaUSGX6fY6fmXTyPGH9ibiaATSl2k3Q5BIV4Xuevy32kUGeqib1zCdib83VFIoqRSwM2f5tQHvFZL0nYdtnGyK9GVUjMHto4o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面这个是复测结果 Excel 的效果。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=42e1723e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBmXm9dOUWicibH3hp0dOCjLtSF4icYOfenW00l9odWqs0EkkoJO7icOPibrz5OgW80fnWXNRAXibZasaYib7fPgLqCiaMgfWtWVemIJyJo%2F640%3Fwx_fmt%3Djpeg)

可能有人会感叹，真有那么难吗？现在云端哪怕再拉的模型，完成这种级别的任务，也是小 Case。

是的，**但端侧模型和云端旗舰模型所面临的挑战，有点像两个极端。**

记得高中的时候，学校运动会有自行车比赛，有一项比谁骑得最快，还有一项比谁骑得最慢。当时我就觉得，骑得最慢这还不容易吗？后来自己试了一下，发现还真不容易。

想骑得最快和想骑得最慢，其实都有各自的难处。

做端侧模型也是一样。云端模型可以通过扩大参数规模、增加推理算力来解决。**但手机的硬件资源就那么多，你能调动的内存和算力是有上限的。**

包括我们现在非常熟悉的 Test-Time Scaling，简单理解，就是在模型参数量不变的情况下，通过增加推理阶段的计算量，让模型有更多的时间去探索不同的解题思路，反复验证和修正自己的答案，从而解决更复杂的问题。

**这其实就是用计算量来换取智能。**在云端大模型上已经是家常便饭了，但想在端侧高效地实现，至今仍然有不少技术挑战。

因为模型思考的时间越长，通常就会产生越多的 Token，KV Cache 的内存占用也会随之增加。

如果还需要并行生成多个解题方案，就得保存多路推理状态，这时候内存就成了问题。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=70ad5450&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnoIQh4FRYOliamzp0qrUHJzqN0kngo3TTNTNQhV9g16HKVoATxmK55uBKAUU3eWX0BQ1T75YEu1nudNCY7pHegaAUAE4cpXzoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

而且手机的算力和内存带宽本身有限，还得考虑续航和散热的问题。总不能让模型思考十分钟，结果手机电量掉了一大截，机身还烫得不行吧.......

面壁今年一直在探索端侧模型的 Agent 能力。

今年 9 月，他们发布 MiniCPM5-2B 的时候，官方的描述还是初具端侧通用 Agent 能力。

但这次的 MiniCPM5-15B-A2.5B 模型，已经能够搞定了。而且这个模型在数学推理上的进步也挺大的。**今年的 IMO 数学竞赛评测中拿到了 32 分，超过了金牌线。**

很强，毕竟 IMO 考的都是数学证明题，要求整个证明过程不能有逻辑漏洞。

而这种复杂的逻辑推演和自我纠错能力，恰恰也是 Agent 独立完成复杂任务时非常需要的能力。

尤其是执行路径不确定的任务，模型需要根据每一步的执行结果，不断判断和调整接下来的行动。

同样，这个模型还拿到了今年中国数学奥林匹克竞赛（CMO）的金牌。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cbf00584&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBlJQxkoBEg0ic61E3suzIWgsKvxjpFL4JuIqyMpCh1Pa3tTq1qI4PdicBAv25ukknONlibGodHPx1eIj933AR1ejFELh08msxmEuk%2F640%3Fwx_fmt%3Djpeg)

技术层面，为了提高解题的成功率，面壁这次让模型在给出初步证明之后，再反复检查和修改自己的证明。这其实就是前面提到的 Test-Time Scaling。

但这件事对小模型来说并不容易。**如果模型连自己错在哪里都不知道，给它再多的时间，它也可能沿着错误的思路一直推演下去。**

所以，面壁还在后训练阶段专门筛选和合成了一批难度接近模型能力上限的数学题，通过强化学习来提高模型解决复杂数学问题的能力。

再给大家看一道数学题。

2025 盏灯围成一圈，每次可以同时翻转连续的 6 盏灯（亮的变灭，灭的变亮）。我让模型找出什么样的初始状态可以通过有限次操作让所有灯熄灭，并给出完整的充要条件证明。

这道题主要考察模型的数学建模和逻辑推理能力。

模型需要从看似简单的操作规则中，找到无论怎么翻转都不会改变的数学规律，还要进一步证明这个规律足以判断任意初始状态下的灯能否全部熄灭。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e1269e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmDJYUxuIWsfPy7A5x0Tic39b7qmZseB9hbgGGXFwRUjeahaEXd98bRa93icliaMjHqaibBSIWib6v5uQ3dahRJ2IVh7hCWcQCdFtoc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MiniCPM5-15B-A2.5B 先对问题进行了数学建模，找到了其中的规律，然后沿着这个思路一步步完成证明。

过程中，它先是比较了两次起点相邻的操作。两次操作重叠的 5 盏灯各翻了两次，恢复原状，最后只有相距 6 个位置的两盏灯改变状态。

**这一步 MiniCPM5-15B-A2.5B 知道了灯的编号和翻转规则之间的关系。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=627a0130&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBlf8YtcldPCmXpVENe3JYeuE9BlPws8z0pYlaTOpxcd0AaywwROUs2R3zTKSBCRwdGqOGTJlMSqC2cCuQJlgBIxf3AicR018fVI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型按照灯的编号除以 3 的余数分成三组。每次操作在每组都恰好翻转两盏灯，所以各组亮灯数的奇偶性始终不变。

它进一步证明，能让所有灯熄灭的条件，就是三组一开始各有偶数盏灯亮着。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e548f67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlN37ABTJhJYv1Lta0mjUb2ydibARQsrsVCicZSyTJhHbJJ8VHRib1MtLrgMNFwSkWeFOMOWFLiaNJQ1jmKwatDZEtoPcjgtSQLJLQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第二轮，灯的总数从 2025 改成 2026，每次仍然翻转连续 6 盏，看看首轮的判定条件还成不成立。

**模型重新推导后发现，2025 盏时要看三组的亮灯数是否各为偶数，2026 盏时只需要看亮灯总数是否为偶数。**

它用同一个初始状态做了对照。假设只有 1 号和 2 号灯亮着，2025 盏时，两盏灯分属两组，这两组各有一盏亮，无法全灭。2026 盏时，亮灯总数是偶数，所以可以全灭。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3977bdc6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBm64CD1R73lDDtZKRZb4bnmQDqzcGpqg1ZcwGHTS0sFDHvSyxSb4LAnxibPnttFN5dgSE7Vm5dZ0MaEB9notCiboGufbPeEic0qHI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这道题比较考验模型的抽象思维和逻辑推理能力。

尤其是充分性的证明，光找到规律还不行，你还得证明所有满足这个规律的初始状态都有解。你看，面壁这个端侧模型是可以通过推理搞定这类的问题的。

****这次的 MiniCPM5-15B-A2.5B，应该是面壁过去三年端侧模型探索中，具有里程碑意义的版本。****

回顾过去三年面壁的模型迭代，其实也能看到整个端侧模型行业的变化。

2024 年，面壁发布了第一代 MiniCPM。同一年，Meta 发布了 MobileLLM，苹果也发布了自己的端侧基础模型。

当时整个行业主要探索的是，如何让具备不错智能水平的 LLM 在手机等端侧设备上流畅地跑起来。

**到了 2025 年，DeepSeek R1 火了，深度推理成了整个大模型行业的研发重点。**端侧模型也开始往这个方向走。

比如 Meta 发布了 MobileLLM-R1，专门探索十亿参数以下模型的推理能力上限。面壁也在这一年发布了 MiniCPM4 和 MiniCPM4.1。

而到了今年，随着 Agent 的普及，端侧模型的研发重点也开始转向如何让模型独立完成复杂任务。

面壁今年先后发布的 MiniCPM5-1B 和 MiniCPM5-2B，其实就是在为此做技术积累，探索如何在极其有限的参数规模下，尽可能提高模型的智能水平。

这次，面壁采用了稀疏 MoE 架构，将模型的总参数规模扩大到了 15B。

这样一来，模型有了更大的参数容量，能够学习更多的知识和能力，**同时又能将推理计算量控制在接近之前 2B 级稠密模型的水平。**

但还有一个问题，手机的内存有限，很难将这么大规模的模型权重全部加载到内存中。而如果每次用到哪个专家，再临时从闪存中读取它的权重，推理速度又会非常慢。

为了解决这个问题，面壁其实在上个月就提出了一套叫 LES 的前瞻专家调度技术。

这套技术今天我就不展开讲了。

简单来说，由于 Transformer 相邻网络层之间存在一定的特征相关性，所以在当前层还没有计算完的时候，就可以提前预测下一层可能用到哪些专家，**利用当前层计算的这段时间，把这些专家的权重提前加载到内存中。**

即便预测得不完全准确也没关系，因为 MoE 同一层内的专家可以独立计算。已经加载到内存中且实际需要用到的专家可以先参与计算，同时继续加载剩下的专家权重。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d90e5a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnqorv09C6C7qC7sACFEpXt50hRRRqQ48MIczk6lXZUSVZI6zmIxL9pWJ8rSuKqiaAZhwzZyL18abacrXHp0gVHZs6Itr0xUzR4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其实，云端 MoE 模型也有过类似的专家预取技术。但在显存资源相对充足的情况下，这并不是最核心的优化方向。

以 DeepSeek 为例，它可以将所有专家的权重分布在大量 GPU 的显存中，需要调用哪个专家，就把 Token 发送到对应的 GPU 上进行计算。

**所以 DeepSeek 更需要关注的是 GPU 之间的通信效率。**

但对于端侧模型来说，专家权重的加载效率会直接影响整个模型的推理速度。所以面壁在这个方向上做了比较深入的技术探索。

这次甚至在模型训练阶段，就开始专门优化专家预取的预测能力，让预测准确率平均提高了约 11 个百分点。

**最终，这样一个拥有 150 亿参数的模型，在 iPhone 18 Pro Max 上，约 3GB 内存占用的情况下，解码速度可以达到 30 tokens/s。**

MiniCPM5-15B-A2.5B 这个模型，做端侧的同学可以关注一下。甚至我们都可以本地部署，让它来直接跑一些像剪辑、高频数据分析之类的任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14ffac7e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnyQgJ6HIyiaYGoDyK6xwsLhY8o2TgicsxkW7m9P7FMEGfvJcAooNKXQhpu3HIoxa97MPSicx39kYjQQXjkvJqT1uaYQSchbwpXdY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=03090546&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5Mjc3MjIyMA%3D%3D%26mid%3D2247589089%26idx%3D1%26sn%3D70ef292eae13f7834489d85e87bc2d24)
