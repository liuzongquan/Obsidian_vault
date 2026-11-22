---
title: "Anthropic 上市拿到 916 亿美元的同一周，钱在帮企业训练自己的模型"
source: "硅谷科技评论"
category: "人工智能"
score: 76
published: "2026-11-22T11:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MDU4ODkyNg==&mid=2247513324&idx=1&sn=749f1a1e9f5c99c4957891d5b4dc59ba"
tags: ["Anthropic上市", "企业自训模型", "Noeri融资"]
---

# Anthropic 上市拿到 916 亿美元的同一周，钱在帮企业训练自己的模型

Anthropic上市募资约916亿美元同周，Noeri等三家帮企业训练自有权重模型的公司获融资。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MDU4ODkyNg==&mid=2247513324&idx=1&sn=749f1a1e9f5c99c4957891d5b4dc59ba)

## 内容

原创 SVTR 2026-11-22 11:30 美国

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc52c468&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKy2X3s1TSMWFicq4fcPERadbZPyBNzZG59bbp8YicVFVhPmKFYymL9dv3z0CTMfWPYUibhT3icOr0icc7BF3EAjrPzGJCuXUWQCUQAau0HRbmx4A%2F0%3Fwx_fmt%3Djpeg)

企业租用闭源模型越多，这门生意的原料（智能体跑任务留下的执行记录）就越多。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e11a850&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FmzWokudZp7micUrOe84TDiaTqumQkpfL7Vb3sEWsEhVyBEia7Dmompm28MlYrDy8yHYqtB310645M24BPpW3ctZFwoEa3PCo631T0kguWYwGhw%2F640%3Ffrom%3Dappmsg)

Anthropic 上市拿到 916 亿美元的同一周，Noeri 融资 1.1 亿美元。这家斯坦福教授创办的公司，和巴黎的 Remanence、伦敦的 Sqwish 卖的是同一样东西：用企业自己的数据，训练一套归企业所有的模型。权重在企业手里，企业能拿新数据一直重训；这既不是把闭源模型私有化部署，也不只是做一次定制微调。这门生意不是本周才冒头：据 SVTR AI 创投库，8 月以来同类公司已拿到约 15.9 亿美元，跑得最快的 Applied Compute 成立不到 18 个月，年化收入已到 1 亿美元，11 月 18 日 Palo Alto Networks 宣布以约 45 亿美元收购它。我们认为，企业租用闭源模型越多，这门生意的原料（智能体跑任务留下的执行记录）就越多。

11 月 19 日，Anthropic 在纳斯达克上市，次日完成发行交割，公司自己拿到约 916 亿美元，占本周 AI 已披露融资额的 91.6%。同一周，斯坦福计算机系教授 Yejin Choi 和 Carlos Guestrin 联合创办的 Noeri 宣布融资 1.1 亿美元，门罗风投领投；巴黎的 Remanence 拿到 3000 万美元种子轮；伦敦的 Sqwish 拿到 300 万美元 Pre-Seed 轮。三家都承诺，训练出来的模型归客户。

我们判断：企业把智能体交给闭源模型跑了一年多，攒下的执行记录（智能体每一步调用了什么工具、做了什么、结果对不对，这些日志）开始被当成训练数据；谁能把这些记录和业务数据训成企业持有、可以反复重训的模型，谁就在拿越来越大的钱。企业会有自己的模型，这一点市场没有分歧：FirstMark 合伙人 Matt Turck 说，闭源前沿模型会继续扮演关键角色，同时会有企业自己拥有和控制的模型。我们补的一点是：这门生意的原料，正是企业在 Anthropic 这类公司身上花钱跑出来的。

信号一｜三家卖的不是租用的模型，而是客户自己持有、能一直重训的模型

Noeri 交付一整套会自己改进的 AI 系统。它从企业数据和日常工作里学，边干边调整调用哪些技能和工具、任务分给哪个模型，同时拿企业的工作训练专门模型；每次改动都要人批准。调技能工具、分配模型是它比另两家多做的；拿企业的工作训模型、模型完全归企业，是三家共同的核心。两位创始人共同担任首席执行官：Guestrin 联合创办的 Turi 2016 年卖给苹果，Choi 是麦克阿瑟奖得主。

Remanence 三位创始人来自法国模型公司 H，在那里负责开源权重模型 Holo 的后训练（在训好的模型上，用特定任务数据再练一轮）。它接入企业正在用的智能体（多半跑在闭源模型上），把执行记录变成强化学习用的练习场（让模型反复试做同类任务、按结果打分），再挑一个开源权重模型（公开参数、可以下载修改），用这些练习对它做后训练，替换原来租的闭源模型。权重归企业，数据可以留在企业自己的机房。

Sqwish 做决策模型（根据业务数据直接给出该怎么做的模型，而不是生成内容的模型），卖点是客户买回去之后，还能拿自己的生产数据继续调。首席执行官 Ushnish Sengupta 对 TechCrunch 说，客户能用自己的数据把模型调得各不相同，Sqwish 的产品才不会同质化。

**表 1｜2026 年 11 月 14 日至 20 日，帮企业训练自有模型的 3 笔融资**

| 公司 | 金额（百万美元） | 领投方 | 做什么 |
| --- | --- | --- | --- |
| Noeri（美国） | 110.0 | 门罗风投 | 从企业数据和日常工作里持续学习，系统归企业 |
| Remanence（法国） | 30.0 | EQT Ventures、FirstMark | 用智能体执行记录后训练开源权重模型 |
| Sqwish（英国） | 3.0 | 未披露 | 决策模型，客户用生产数据继续调 |

*数据：SVTR AI 创投库，截至 2026-11-20。Noeri 另有英伟达、思科、Snowflake 作为战略投资方。*

信号二｜8 月以来同类公司拿到约 15.9 亿美元，钱变大是因为已经有企业付钱

本周三家不是第一批。据 SVTR AI 创投库，8 月 11 日，xAI 联合创始人 Igor Babuschkin 创办的 River AI 宣布种子轮加 A 轮共 11 亿美元，卖点同样是企业用自己的数据对开源权重模型做强化学习，训出的权重归客户；11 月 2 日，Applied Compute 以 32.5 亿美元估值融资 3.5 亿美元，16 天后 Palo Alto Networks 宣布以约 45 亿美元全股票收购它，交易还要等监管审批。加上本周的 Noeri、Remanence、Sqwish，三个多月 5 笔，合计约 15.9 亿美元。

上一代同行，指 2023 到 2024 年融资、帮企业微调和后训练模型的平台公司。它们做的是同一件事的早期版本，多按单次微调交付；这一代主打持续重训、权重归客户。上一代公司在库里记下的单轮，都不到 3000 万美元：

**表 2｜两代帮企业训练自有模型的公司，库内最大单轮**

| 公司 | 最大单轮（百万美元） | 时间 | 后来 |
| --- | --- | --- | --- |
| Lamini | 25.0 | 2024 年 5 月 | 仍独立 |
| Adaptive ML | 20.0 | 2024 年 3 月 | 仍独立 |
| Predibase | 12.2 | 2023 年 6 月 | 2025 年卖给 Rubrik |
| OpenPipe | 6.7 | 2024 年 3 月 | 2025 年卖给 CoreWeave |
| River AI | 1100.0 | 2026 年 8 月 | 刚融资 |
| Applied Compute | 350.0 | 2026 年 11 月 | Palo Alto Networks 宣布收购，待交割 |
| Noeri | 110.0 | 2026 年 11 月 | 刚融资 |

*数据：SVTR AI 创投库，截至 2026-11-20；River AI 为种子轮与 A 轮合并公布。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2d93102&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FmzWokudZp7kVW1TKCLdIVmXtsicQALkCnIzDFSpQy7JQqEvTeHs413TWjHVLdpK1f7yuQkhkW5ZibaN2bum6b2zqXNzhNnjZiaJqCQA94Ciarkg%2F640%3Ffrom%3Dappmsg)

配图：两代帮企业训练自有模型的公司最大单轮对比，上一代单轮都不到 3000 万美元，这一代最大一轮 11 亿美元

钱变大，是因为有人开始付钱。Applied Compute 在融资公告里说，成立不到 18 个月，年化收入从零做到 1 亿美元，客户包括微软、Shopify、Harvey；它给法律 AI 公司 Harvey 训的模型，回答和引用质量更好，推理成本不到前沿闭源模型的一半。

信号三｜企业用闭源模型跑智能体越多，这类公司原料越多

智能体每做一步，调用了哪个工具、点了哪里、结果对不对，都会留下记录。过去这些记录是排查故障用的日志。强化学习后训练把它变成了教材：做对的步骤得到奖励，模型在企业自己的任务上越练越准。把执行记录当原料说得最明白的是 Remanence：智能体产生的数据越多，模型就可以随之再训。

企业今天用的智能体，很多跑在 Anthropic、OpenAI 这类公司的闭源模型上。跑得越多，能拿来训练自有模型的记录就越多。SVTR 在写 Anthropic 上市定价的[《Radar #15》](https://mp.weixin.qq.com/s?__biz=MzkyOTY5MzIwNw==&mid=2247488915&idx=1&sn=10c0b60cc9204a816e1d91ca602f5264&chksm=c204feebf57377fd39082e34b0f76a3ce89a6c14fb95dc53c406ec6f15b6f85ed2d3030ae561&scene=21#wechat_redirect)里记录过，5 月融资以来，Anthropic 年化收入从 470 亿美元涨到了 810 亿美元。我们认为，Anthropic 收入增长和这类公司拿到原料，是同一条链上前后两段：企业在 Anthropic 上多花一笔钱跑智能体，就多留下一批执行记录；记录攒够了，企业才有条件把一部分任务换成自己的模型。被换掉的多是重复、量大的任务，新任务和最难的任务仍留在闭源模型上，所以两边可以同时变大。Applied Compute 给数据公司 Clay 做的就是这件事：训一个分流模型，按任务把请求分给自有模型或闭源模型，推理成本最多降了 47%。投资方也是两头都押：Noeri 这轮领投方门罗风投，2024 年领投过 Anthropic 一轮 7.5 亿美元；跟投 Noeri 的思科投资，也在 Anthropic 2025 年 3 月那一轮里。同一批钱，押了链条的前段，也押了后段。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7653f09a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FmzWokudZp7nZ9W7YMopkpurBT2afCKT8zsDicsmTpHzQ4gASkXPDkficzCoQl1zMl8qy5U02DmyObvmiahhZZlSsm7k4cWZwQvXjAibHBLOtpuo%2F640%3Ffrom%3Dappmsg)

配图：执行记录如何变成企业自己的模型：企业租用闭源模型跑智能体，智能体留下执行记录，后训练出权重归企业的模型

信号四｜英伟达押了这条线最大的 3 笔：企业自己训模型越多，GPU 买家越多

River AI、Applied Compute、Noeri 这 3 笔，投资方名单里都有英伟达；River AI 还有 AMD Ventures，Noeri 还有思科和 Snowflake。据报道，入股 Noeri 不代表这几家同意采购或转售它的产品。先看英伟达：自己训练模型的企业越多，买 GPU 的就不只 OpenAI、Anthropic 这类模型公司，英伟达不必只靠模型公司的大额采购。思科和 Snowflake 的账也类似：训练数据要从 Snowflake 这类数据平台里取，在企业机房之间搬数据要靠思科卖的网络。

成因｜断供先例和够用的开源模型，让企业想把权重握在自己手里

闭源模型断供有过先例：SVTR 在[《Signal #46》](https://mp.weixin.qq.com/s?__biz=MzA3MDU4ODkyNg==&mid=2247513276&idx=1&sn=3f4eddbaa87eec84a9c22ea0ef677516&chksm=9f38742da84ffd3bda9019cfe0b7b4d75a8fa77083b10725acb28ce58858771bc647fc503162&scene=21#wechat_redirect)里写过，6 月美国商务部要求 Anthropic 停止向所有外国用户提供 Fable 5 和 Mythos 5。Remanence 在巴黎、Sqwish 在伦敦，对欧洲企业来说，权重握在自己手里，也是一份供应保障。技术上，开源权重模型已经够格当后训练底座：H 公司称 Holo 模型在让模型自己操作电脑界面完成任务的评测（computer use 基准）里超过了主流模型，Remanence 的三位创始人当时就在 H 负责 Holo 的后训练。

影响｜给这类公司定价，先看它离 Applied Compute 的收入曲线有多远

对做智能体产品的创业者，我们认为大客户迟早会要求把执行记录留在自己机房、拿去训自己的模型。先把“记录归客户、可导出训练”做成产品功能，更容易拿下这类客户；创业公司把记录锁在自家产品里，反而可能被客户换掉。

对投资人，定价参照有两条，都不是 Anthropic 这类前沿模型公司。一条是被并购的同行：更早帮企业从头训练自己大模型的 MosaicML，2023 年以 13 亿美元卖给 Databricks，OpenPipe、Predibase 2025 年分别卖给算力云 CoreWeave 和数据备份公司 Rubrik，买家都是数据和算力平台。另一条是已经跑出收入的 Applied Compute：11 月初融资时估值约为年化收入 32 倍，半个多月后 Palo Alto Networks 出价约为 45 倍。买家换成了网络安全公司，看中它能帮企业安全地用上开源和闭源模型。本周这三家要是能像 Applied Compute 那样一年多做出上亿收入，可以按收入倍数谈价，买家名单里也多了安全平台；做不到，最可能的结局是被数据或算力平台买下，参照就是 MosaicML、OpenPipe 这类并购价。

证据一厚一薄。有人付钱这一层，Applied Compute 公布了收入和客户名单，算硬。执行记录是原料这一层，主要靠 Remanence 一家说法；本周三家都还没公布客户和收入，Remanence 只说早期一起打磨产品的试点客户在法律、客服和企业软件行业。如果接下来一个季度，Applied Compute 之外再没有一家公布付费客户，或者 Anthropic、OpenAI 开始让企业带走在它们平台上训练出的模型权重（那样企业不找第三方也能拥有模型），我们的判断就需要修正。接下来盯两件事：

· Noeri 第一批公开客户是谁，Snowflake、思科会不会把它放进自己的销售渠道；

· 这批公司的下一轮由谁领投，是财务基金还是数据平台。

回访｜Signal #32“具身智能的钱，正在离开机器人本体”：兑现（本体厂入股上游一项）

Signal #32 在 8 月 15 日登记了三个指标。“上游能否持续跑赢本体”（比两边每周融资笔数，上游多就算跑赢）已在[《Signal #44》](https://mp.weixin.qq.com/s?__biz=MzA3MDU4ODkyNg==&mid=2247513234&idx=1&sn=a2e0524f193c29a09e0f997f368cc4f1&chksm=9f387403a84ffd1592785459d31d9831752c694a7f6555e942dd60833fa19386291b068da6c6&scene=21#wechat_redirect)回访，部分兑现。另两个 11 月 14 日到期，本期回访其中一个：一个季度内，宇树、傅利叶、智元等本体厂（造整机的公司）对上游零部件或数据公司的出手累计 3 起以上，就说明“造身体的人锁上游”从个案变成了常态做法。

结果兑现。截至 10 月 24 日已记下 7 起，已超过 3 起门槛，此后的交易不影响结论：卧安机器人跟投星际觅元种子轮（8 月 27 日）；自变量机器人同日入股墨现科技、巨蟹智能驱动（10 月 10 日）；智元入股芯际无限、海纳智冷（10 月 19 日）；银河通用与傅利叶同轮入股伊塔动力（10 月 20 日）；智元、自变量与中科第五纪同轮入股乙太科技（10 月 22 日）。结论不打折：指标问的是本体厂有没有出手上游，这 7 起都算。只是 10 月的伊塔动力、乙太科技两笔都是几家整机公司同轮入股，更像《Signal #45》写的“合伙养供应商”：整机公司锁上游的方式是几家一起投，而不是一家独占。另一个指标（中国最大 3 笔具身轮里至少 2 笔落在本体以外）要核完窗口内全部大额轮次，下期单独回访。

[阅读原文](https://svtr.ai/articles/signal-company-owned-models-anthropic-ipo-week?utm_source=wechat%5cx26amp;utm_medium=social%5cx26amp;utm_campaign=article_signal-company-owned-models-anthropic-ipo-week%5cx26amp;utm_content=readmore)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=18f8b2af&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MDU4ODkyNg%3D%3D%26mid%3D2247513324%26idx%3D1%26sn%3D749f1a1e9f5c99c4957891d5b4dc59ba)
