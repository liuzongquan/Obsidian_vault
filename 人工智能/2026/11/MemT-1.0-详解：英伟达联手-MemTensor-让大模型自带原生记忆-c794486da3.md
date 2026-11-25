---
title: "MemT-1.0 详解：英伟达联手 MemTensor 让大模型自带原生记忆"
source: "AINLP"
category: "人工智能"
score: 82
published: "2026-11-25T20:39:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457628&idx=1&sn=fb15ea63a2a6e62899b45dba2d080c9c"
tags: ["MemT-1.0-Pro", "原生记忆", "Nemotron 3 Ultra"]
---

# MemT-1.0 详解：英伟达联手 MemTensor 让大模型自带原生记忆

MemTensor与英伟达合作推出MemT-1.0-Pro原生记忆模型，554B总参数59B激活，记忆分支与注意力并行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650457628&idx=1&sn=fb15ea63a2a6e62899b45dba2d080c9c)

## 内容

原创 NLPer 2026-11-25 20:39 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4dbee3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvnlI3rKhu9h05UtKEtCPgweSKsPyGExubBT17zUtNRMK0xBwe2Cdqw4n70I3JvxK9MyG58iaA4UscUuLvyUNy9qKKbQlYQOKkec%2F0%3Fwx_fmt%3Djpeg)

原生记忆

MemTensor 最近与英伟达合作推出了 MemT-1.0-Pro，一款基于 Nemotron 3 Ultra 的原生记忆模型，总参数 554B，激活参数 59B。它在 Transformer 内部加入记忆模块，让模型把之前的交互写进持续更新的状态，再在后续回答中调用。

MemT-1.0 的技术报告从上个月的 Nano、Flash 两款模型，一直更新到最近加入的 Pro。最新版覆盖架构、34B token 的记忆训练、11 项记忆评测，以及编码 Agent 的经验复用。最小的 Nano 在 128K 历史下，端到端推理约快 1.86 倍，单条会话的持久状态约为完整历史 KV cache 的 1/66。

![论文首页 标题与摘要](https://wechat2rss.bestblogs.dev/img-proxy/?k=3adcb010&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvnPSJicGFDFFeuyJOsUO4myJHiaXrELFkd8K3VhMIXr05tuohcnzp79CspUY4FEJ1QSJegbTgicgiaos37dfbBSb5cxa7S7JGwP3KY%2F640%3Ffrom%3Dappmsg)

MemT-1.0 的目标很明确：把历史存入原生记忆，在后续交互中使用，不必让原始历史一直留在查询上下文里。Pro 相比 Flash，在 BEAM-1M 和 MemoryAgentBench 上分别提高了 4.76 和 6.51 分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7cd19851&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvklyhStUDaWBbMiciahDLKuxn7cz31duUWIrPqlLKvookl9hp8Ds2ydaEqmj4daapsCaEiajty1wHrQCfOFTogKibymVgt33QE0tkw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

三款模型分别在以下基础模型上加入记忆模块：

| 模型 | 基础模型 | 总参数与激活参数 |
| --- | --- | --- |
| Nano | Qwen3.6-35B-A3B | 36B / 3B |
| Flash | DeepSeek-V4-Flash | 288B / 17B |
| Pro | NVIDIA Nemotron 3 Ultra | 554B / 59B |

## 把历史写进模型

给 Agent 接记忆，目前最常见的办法是在模型外面做文章：保存聊天记录，整理成笔记，或者建索引，等新问题来了再检索，挑一些内容放回上下文。长上下文则允许保留更多原始记录，代价是越来越长的输入和 KV cache。

MemT 沿着此前 Metis 的方向，把存储和读取也做进了模型的计算过程。

它保留原来的 Transformer，在选定的层里增加一条与原注意力并行的记忆分支。当前 token 一边通过原注意力处理眼前的内容，一边从记忆状态里取信息；两路结果相加，再送往后续网络。

![论文图四局部 原注意力与记忆分支并行](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5093c9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvkibHEVGia7zOwAYVuTSyHvJBk3PX0lab3sq6Dia6dG7LOh9htfstA3u5QibncyHV4Wud0lRvSoUy0ibPTOOongWylmgslfJDULllKw%2F640%3Ffrom%3Dappmsg)

论文图四局部 原注意力与记忆分支并行

每个记忆模块分成两部分。

**Local Memory 是实际保存经历的动态矩阵。**每条交互轨迹各有一份，新轨迹从零开始，之后随着写入更新。里面保存的是隐空间中的关联，而非一份可以直接打开阅读的聊天文本。

**Hyper Memory 是学出来的读写方法。**它包括 query、key、value 投影，以及控制擦除、写入、遗忘和输出的门。训练时学习这些参数，线上使用时保持固定。

因此，用户继续聊天时，改变的是这份动态记忆状态；原模型权重和 Hyper Memory 权重都不在线更新。一个用户新说的事情，也不会由此进入所有用户共享的模型权重。

## 一轮结束后怎样写入

MemT 把“读”和“写”分开了。

生成一轮回答时，它读取这轮开始前的记忆快照。等本轮结束，再处理本轮输入与输出的隐藏状态，把新增内容写进去，供下一轮使用。

**写入在轮末触发，内部却是逐 token 更新。**它没有先把整轮压成一个向量再一次塞入，而是让不同 token 分别影响记忆。

![论文图四局部 记忆状态与写入过程](https://wechat2rss.bestblogs.dev/img-proxy/?k=b656ddd1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkSQZnGSvbl3LzXskXyMTbXAUe3Ex6cX0rvZahmc95yMb9octsV1WVNee2x2PgsGiahD7ib0ibbmRrsxKd1L7MicicVsqkLyFOKzkC8%2F640%3Ffrom%3Dappmsg)

论文图四局部 记忆状态与写入过程

隐藏状态先被投影成 key 和 value。key 决定沿什么方向建立关联，value 提供要存入的信息。三个门分别控制：旧关联擦掉多少，新内容写入多少，以及旧状态怎样衰减。

它采用的是 Gated DeltaNet-2 一类递归更新，并进一步调整了擦除项的形式。旧写法中的向量门控可能产生放大状态的方向；论文将门控后的 key 用在对称的更新项中，在附录给出稳定性分析，避免记忆反复更新时数值越滚越大。

擦除和写入可以分别控制，也就不必把“忘掉旧信息”和“记住新信息”绑成同一个动作。至于哪些关联值得留下，要靠后面的训练学出来。

## 让记忆参与当前回答

读取时，当前 token 的隐藏状态生成 query，与记忆矩阵相乘，取出与当前计算有关的内容。

读出的结果先做归一化，再通过输出门，最后加入原注意力的输出。输出门决定当前 token 要吸收多少记忆信息；论文还对这个门加了软上限，控制记忆分支的幅度。

![论文图四局部 从记忆中读取信息](https://wechat2rss.bestblogs.dev/img-proxy/?k=82aa7ee5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmB7ZeoVViaxib4AJ4Sb6shsaic69Ruebn12dduqyhcnfe5Uibss7IYJbyIDUibRezxRs02zCNIEosJubkY1JMZeDajrOSsIdHXW3OE%2F640%3Ffrom%3Dappmsg)

论文图四局部 从记忆中读取信息

这也解释了它与普通 RAG 的区别。RAG 找回的通常是文本片段，模型在上下文里重新读；MemT 读取的是之前写入的隐状态，检索结果不必以原文形式出现在这次提示词里。

一段历史可以被压缩到固定大小的状态中，随之而来的问题是容量怎么分。记住新信息，会不会挤掉早先的重要细节？

MemT 给出的扩展办法叫 **Mixture-of-Storage，MoS**：把一个记忆模块扩成多个并行的记忆专家，每个专家有自己的状态和读写参数。

![论文图五 所有记忆专家都参与写入和读取](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b73aba1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkGk3icfHqTOu9MFAOjib4PwQpLwVhibguhDKTaHWxSM7ZBuWG0fvxMVAWYUXvUQfOtBialAnVNiaFwcVQzbn6IZavjNdiaU9Rgjlz68%2F640%3Ffrom%3Dappmsg)

论文图五 所有记忆专家都参与写入和读取

这里采用稠密路由：所有专家都写入，也都参与读取，路由器再按当前 token 对各路读出结果加权。专家越多，记忆容量和读写开销也会增加。

Nano 的消融实验里，专家数从 1 个增加到 2 个、4 个，平均分从 46.97 到 47.50、48.11。容量有帮助，但不同测试的变化并不整齐，有些需要精确找回细节的任务，仍会暴露记忆更新中的损失。

## 训练模型去用记忆

加上矩阵和读写门，只是准备好了结构。模型还得学会：什么值得写，问题来了以后该怎样用。

论文安排了两阶段训练，一共 34B token。

**第一阶段是 20B token 的持续预训练。**长文本被分成不重叠的 2K 片段。处理当前片段时，早先的片段已经写进记忆，模型要依靠当前局部上下文和记忆预测后续内容。这样，记忆的存储质量会直接影响预测损失。

**第二阶段是 14B token 的后训练。**教师模型能看到完整历史，学生模型只能通过记忆访问此前信息。两者在同样的回答前缀上预测，训练让学生逼近教师的输出分布。

这一步尤其重要：记忆不只要保留信息，还要在回答、推理和行动中发挥作用。训练通过回答端的损失，反过来调整早先的写入方式；记忆训练过程中，基础模型的权重保持冻结。

Nano 的消融结果很直观：

| 训练或更新方式 | 11 项记忆测试平均分 |
| --- | --- |
| 完整方案 | 46.97 |
| 改为轮级聚合更新 | 40.98 |
| 去掉持续预训练 | 44.85 |
| 去掉后训练 | 36.28 |

逐 token 写入和后训练，都带来了明显收益。只去掉稳定更新机制、换回普通 GDN-2，平均分则是 46.43。整套方案的效果来自结构与训练配合，不能只归给某一个更新公式。

Flash 还有一项容易混在一起的准备工作：团队先对 DeepSeek-V4-Flash 做了额外后训练，再接记忆模块。论文图二展示的通用 Agent 成绩，是在**尚未启用原生记忆**时测得的。

## 记得怎样

论文把记忆评测分成了两类。

一类在查询时提供原始历史或检索出的文本，包括完整上下文、DenseRAG、Mem0 和 MemOS 等；另一类依靠内部状态或参数化表示，查询时不再提供原始历史。

在后一类方法中，Pro、Flash、Nano 的 11 项平均分分别为 **53.08、50.60、46.97**，排在论文比较的参数化记忆方法前三。Temp-LoRA 为 38.08。

![论文图一局部 上为LoCoMo 下为MemoryAgentBench](https://wechat2rss.bestblogs.dev/img-proxy/?k=e7741978&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvn6xZ7EUodo2z6LrIngg1qsqgXTSwCUgBjWrUuRZUnViaZbnVquITQH80muMFQ5kibuEDLYtjf7dfFedgQia6lkDLjTdh3N5R1Aps%2F640%3Ffrom%3Dappmsg)

论文图一局部 上为LoCoMo 下为MemoryAgentBench

不过，把文本记忆系统放进来，情况就不同了。同样以 Nemotron 为基础模型，MemOS 的平均分为 72.08，Mem0 为 70.23，DenseRAG 为 59.06，仍高于 Pro 的 53.08。

差距在长历史的精确检索中尤其明显。例如 LongMemEval-S，Pro 为 33.80，Nemotron 配合 MemOS 为 80.60；BEAM-1M 上，两者分别为 41.80 和 77.76。

固定容量的隐状态省掉了大量原始记录，却还做不到等价保留每个细节。需要逐条查证旧记录、核对准确措辞的任务，文本仍然很有价值。

团队也往记忆里注入无关信息，观察是否干扰原有能力。Pro 在六项通用测试上的平均变化是下降 0.11 分，Flash 基本持平，但单项会有明显起伏：Pro 的 LongBench v2 下降了 5.17 分，Nano 的 LiveCodeBench v6 下降了 5.8 分。平均分接近，并不意味着每种任务都不受影响。

## 长对话能省多少

效率实验主要针对 Nano，在两张 GPU 上使用 Hugging Face 推理，批量和并发均为 1。

实验先准备历史，再使用统一的 512-token 查询，固定生成 128 个 token。完整上下文基线也会复用准备好的历史 KV cache。论文分别报告包含历史准备的端到端延迟，以及不包含这一步的查询首字延迟。

短历史下，记忆写入的开销还不划算。到大约 32K 时，两种方式接近；历史继续变长，Nano 才逐渐拉开差距：

| 历史长度 | 相对完整上下文的端到端加速 |
| --- | --- |
| 64K | 1.20 倍 |
| 128K | 1.86 倍 |
| 256K | 3.99 倍 |

128K 时，完整上下文约 30.07 秒，Nano 约 16.19 秒；256K 时，则是 94.47 秒和 23.69 秒。

![论文图七 左侧包含历史准备时间 右侧只计查询首字延迟](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d6ea2df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmHDxTWTtaRvicch94NqqoIxl9uTyMCthqadIW7ucGv03ia9iaOgBSklQH9RUTmQ6auUsuDwtU63yfdVlZia7qZQ9iaHf7HMGiaEIgjo%2F640%3Ffrom%3Dappmsg)

论文图七 左侧包含历史准备时间 右侧只计查询首字延迟

如果只看准备完历史之后的新查询，Nano 的首字延迟大致维持在 104—112 毫秒；完整上下文基线到 256K 时约为 445 毫秒。

存储上，Nano 为每条轨迹维持约 **40 MiB 的记忆状态**。在 128K 历史时，约为完整 KV cache 的 1/66；完整上下文到 256K 时，历史状态达到约 5.061 GiB。

![论文图三局部 持久状态占用比较](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3120836&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvmmLRyqormOenicBujhcjrdOm8NGTic4zhjZ4dbRINiaeaUXqxgnZ5zyZA73jfZH1At50Fs71aU4icupcqmLc8HxzzmhsDKpvJsG1g%2F640%3Ffrom%3Dappmsg)

论文图三局部 持久状态占用比较

## 把经验交给编码 Agent

比起记住聊天细节，论文更进一步的实验，是让记忆改变下一步怎么做。

团队从 41,057 条成功编码轨迹中提炼出 1,040 条过程经验。经验会说明适用条件、操作步骤、验证方法，以及容易踩的坑。新任务到来，系统仍先用 BGE-M3 从经验库里检索，再决定何时把经验交给 Agent。

有两种时机：任务开始前；或者先让 Agent 自己执行，遇到命令失败、空观察、连续三次无效操作时再触发。

![论文图十局部 经验写入时机与任务执行](https://wechat2rss.bestblogs.dev/img-proxy/?k=678ce2ca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlJopKlYo4dUjZ3UfqvYIGbN41gtQFveaXc1D4T76ZhEgcCAKwZyR6rcJ3QaibmDCB2CXaVthdI663dxmpgqKd2nHSKU3N6Ryqo%2F640%3Ffrom%3Dappmsg)

论文图十局部 经验写入时机与任务执行

对照组把经验作为文本留在消息历史里；原生记忆组则专门执行一次写入，把经验编码进记忆状态，后续行动通过记忆分支读取。每个任务至多触发一次经验写入，完成后重置状态。

论文给了一个 Django 日期解析问题。没有经验时，Agent 较早开始修改代码，之后才补充复现；有了过程指导，它先建立复现和测试，再检查两位年份的边界行为，修改后重新验证。

评测覆盖 SWE-bench Verified 的 500 个任务和 Multilingual 的 300 个任务，每个任务独立跑三次。以失败后触发经验的 Verified 设置为例：

| 方式 | 三次都成功 | 平均成功率 | 至少成功一次 |
| --- | --- | --- | --- |
| 不提供经验 | 54.00% | 66.07% | 77.60% |
| 经验留在文本中 | 61.80% | 69.13% | 76.80% |
| 经验写入原生记忆 | 62.80% | 69.73% | 77.80% |

![论文表六 编码任务中的经验复用结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=7141b633&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmeYUDVjzVG4RIKsUtzYu48GqwUFiaIXTr7gU2c9iaT9TeLV2SrULSBYBObYwI2Q5HERbicGZTCrtArla1yLCcQWaQ22MGx8pwZbE%2F640%3Ffrom%3Dappmsg)

论文表六 编码任务中的经验复用结果

最明显的改善，是“三次都成功”的比例从 54.00% 到 62.80%。至少成功一次的比例，却只从 77.60% 到 77.80%。经验让已有解题能力发挥得更稳定，新增可解任务的幅度很小。

文本经验也很有效。在 Multilingual 的任务开始前设置中，文本经验平均成功率为 64.22%，原生记忆为 62.89%。MemT 证明了过程指导可以通过内部状态使用，尚未显示它能在所有设置下胜过把经验写进上下文。

## 最后

项目已经提供 Hugging Face 和 SGLang 推理接入，并把记忆作为单独的会话状态管理：共享模型服务，不同轨迹维护各自的记忆；需要保存时，导出状态，后续再恢复。

状态还必须对应正确的模型配置、记忆算法、tokenizer 和聊天模板。它无法像一段普通笔记那样，随便复制给另一个模型就继续使用。部署也仍需加载完整的基础模型，40 MiB 的状态大小不改变 Nano 本身是 36B 模型这件事。

对MemT技术报告英中对照版感兴趣的朋友可以关注 AINLP 公众号，回复 memt 获取。

## 参考链接

* MemT-1.0 技术报告：<https://arxiv.org/abs/2610.26825v5>
* 项目与推理代码：<https://github.com/MemTensor/MemT-1.0>
* MemT-1.0-Pro 模型卡：<https://huggingface.co/MemTensor/MemT-1.0-Pro>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=deea3341&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650457628%26idx%3D1%26sn%3Dfb15ea63a2a6e62899b45dba2d080c9c)
