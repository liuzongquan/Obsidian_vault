---
title: "面向 AI 可消费性的 Query-aware Highlight 摘要技术实践"
source: "百度Geek说"
category: "技术工程"
score: 76
published: "2026-12-01T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607899&idx=1&sn=f8dfe281bd700fd6aa39ba9f999bcf17"
tags: ["Highlight摘要", "成本降82%", "搜索API"]
---

# 面向 AI 可消费性的 Query-aware Highlight 摘要技术实践

百度APP团队介绍面向Agent的Query-aware Highlight摘要技术，返回长度降至全文18%-22%，单题成本降低36%-82%且准确率基本不变。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607899&idx=1&sn=f8dfe281bd700fd6aa39ba9f999bcf17)

## 内容

原创 欢迎关注的 2026-12-01 18:00 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a51306e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FD0qMsFCrMy4TMqcQFbpUEBaq8QLUibDB6k7WDkCBkCuEUXkgrib2doIr9Ntqc7fx5UarwZkQGoWhfhChQND14sKfxibP3cQwXNqwQx5leaZKUQ%2F0%3Fwx_fmt%3Djpeg)

给 Agent 的搜索结果不该是网页全文。Highlight 针对每个问题，只抽取回答所需的原文句子并去掉重复，返回长度降到全文的五分之一左右；Agent 每道题的成本降低 36%～82%，准确率基本不变。

。![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff6ced2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5p8giadRibbOib5eKA9DvsnapbBokh883cWMjGKcouP64pz9gW7ayIktXwzlApWmhiawhw9RdHV0cHIv7ubnatc8lQ%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D0)

点击蓝字，关注我们

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f48dbe82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F5p8giadRibbOichNxgNgW2xyHYqnHnww2mnGT5PC84tpKOThGv2k88zXbdh8DTfA38RniadrhC3y4JagKaIEPTNPlQ%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)

作者 | 百度APP研发中心-HighlightTrace

导读 

introduction

随着大模型能力的快速提升，Agent 已经开始替人完成查资料、做分析、写代码等各类工作，搜索 API 也随之成为 Agent 获取外部信息的主要入口。与人不同，Agent 会把搜索返回的每一个 token 都读进上下文、参与推理并计入费用。如果搜索直接返回网页全文，大量与问题无关的内容会挤占有限的上下文窗口，干扰模型判断，同时带来成倍增长的调用成本和等待时间。

在此背景下，我们设计了 highlight（摘要提取）：针对每个 query，从网页全文中只抽取回答问题所需的原文句子，去掉重复信息，提升搜索结果的 AI 可消费性，在不影响答案质量的前提下尽可能缩短返回内容。在复杂 Agent 评测集合的端到端评测中，highlight 相比全文将单题成本降低了 36%～82%；在两个离线评测集上，highlight 的返回长度仅为全文的 18%～22%，单条结果的有用率与全文基本持平。

*全文 4336 字，预计阅读时间 8 分钟*

GEEK TALK

01

背景：当 Agent 成为搜索的主要读者

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=18fe3aa7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy5I67RucM46gCRLicb7rDycHguAThUNqWhvJiaMEVE0iauMWp8tI2f1VW2GA1Io9tI33J7FdU96jAqEe4fmRPKwuu0mMu766Jmmnk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图1：人 & agent信息获取方式 对比****

过去，搜索结果的读者主要是人。人们通常会先浏览标题和摘要，再点开一两篇文章，凭借经验跳过无关段落，迅速定位自己需要的信息。

如今，越来越多的搜索请求来自 Agent。以一个典型任务为例：用户请 Agent 整理 “近三年新能源车企的毛利率变化”，Agent 会先把问题拆成若干子问题，每个子问题调用一次搜索 API，取回十条左右的网页并放入大模型上下文中推理；信息不足就继续检索，信息充足再汇总作答。一次任务往往要调用几次乃至几十次搜索。

然而，Agent 并不会像人一样跳读。放进上下文的每一个 token，模型都要完整地读一遍、算一遍，并为此付费, 成本也成为工程落地中重点考量的问题。因此搜索 API 返回什么、返回多少，直接决定了 Agent 的效果与成本；而一旦返回的是网页全文，由此带来的问题会在每一轮调用中不断累积。

GEEK TALK

02

问题：全文给 Agent 带来的三类代价

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a1f8bff1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FD0qMsFCrMy7CrIPMlTniaOlGKT32NhQuqbzeEF1LRayEy3OJLSEYQvJhbXfibqv8duU8K5oTRhZfom3ia412g5h5acrMJe4MZhSoTfUCPxB0W4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 2　Agent 调用搜索的流程，以及全文与 highlight 两种返回方式下的上下文构成****

网页全文的体量远超直觉。在我们的两个评测集上，外文网页平均 13,611 字，中文网页平均 4,794 字。一次搜索返回 10 条结果，仅正文就可能达到十几万字。将这些内容原样交给 Agent，会带来以下三类代价。

**首先，上下文装不下，模型也读不准。** 上下文窗口需要同时容纳系统提示、工具定义、对话历史和中间推理，多轮搜索叠加后很容易超出上限，只能截断或丢弃部分结果，而被截掉的恰恰可能是答案。即便窗口足够大，网页中真正回答问题的内容也往往只占一小部分，其余多是导航栏、广告、推荐阅读和与问题无关的正文。无关内容越多，模型越容易引用错误的数字、混淆相似的实体；已有研究也表明，长上下文中间位置的信息更容易被模型忽略。

**其次，成本高，响应慢。** 大模型按输入 token 计费，导航、模板和无关正文同样要付费，而 Agent 的多轮调用会把这部分开销成倍放大。与此同时，输入越长，模型的首 token 时间和整体推理时间也越长，对于多步串行执行的 Agent 任务而言，用户的等待时间会明显增加。

**最后，重复信息浪费预算。** 同一篇文章常常在导语、正文和结尾反复提到同一个观点或数字。这些重复内容并不带来新的信息，却同样占用上下文、同样计入费用。

由此可见，面向 Agent 的搜索 API 需要的不是"更多"的内容，而是"刚好够用"的内容：既要保留回答问题所需的全部信息，又要尽可能去掉其余部分。

GEEK TALK

03

方案：大模型离线标注，小模型在线抽取

基于上述分析，我们为 highlight 确立了四项基本要求：

* 只返回回答问题所需的原文句子；
* 长度随页面自适应，答案多则多返回，页面没有答案时可以返回空；
* 表达相同信息的句子只保留一句，但多出一个数字、时间或条件的句子不能被误删；
* 只抽取、不改写，确保每一个字都能在原网页中找到出处。

要同时满足这些要求，常见方案各有不足。在线调用大模型抽取效果虽好，但每条结果都要让大模型完整读一遍全文，相当于把要节省的成本又花了回去。按段落切块、再用向量相似度选取前几块的方法成本较低，但块的边界与答案的边界往往并不对齐，容易带入半段无关内容，或切掉半个答案，而且选取的块数固定，无法随页面内容调整。规则或关键词方法则难以判断一句话是否真正回答了问题。

为此，我们采用以下思路：离线阶段由大模型担任教师，对海量网页逐句标注；在此基础上训练一个小编码器作为 highlight 模型，线上只运行这个小模型。这样，大模型的成本只在离线标注时发生一次，而线上只需一次前向计算，就能为一个窗口内的所有句子打分。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8035210c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy4qagEGCSpVmQKLlw9xKGicGmibKY8icPcia3jLSYou3oGUFrCrj93gmr4X3oGia2YPib8NVHvwcic0IWMiam1nicia6D2hSv0KUmJw9BrmE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 3　highlight 整体流程：离线完成教师标注、模型训练与参数校准，在线只运行 highlight 模型与解码****

离线流程分为三步：

* 教师标注：教师模型（例 DeepSeek）读入 query 和切分好的全部句子，为每句给出 0～1 的相关分，同时把表达同一观点的句子归为一组并指定代表句。重复的判定标准十分严格，只有代表句包含了某句的全部相关信息，该句才被视为重复。

* 样本筛选：对每个 (query, 网页) 对，分别以教师抽取结果和全文进行下游答案评分，只保留"抽取得分大于 0 且不低于全文"的样本，从而过滤掉教师漏掉答案或页面本身无用的情况，最终得到百万篇训练文档。

* 模型训练与校准：训练 highlight 模型，并在验证集上搜索最佳的取句阈值 θ 和去重阈值 τ。θ 是相关性阈值，相关分低于它的句子不再选取；τ 是冗余阈值，被已选句覆盖的概率超过它的句子视为重复并跳过。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=24883a85&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy6977HcaSNicEoYmC0q0RGY1ibW4QUzh28Z29vrwM7jFywaTRniaRNiab3kNoBNicu0PfOZJwh9SSvIZcDjZ3g8wMlvMg1ttPWnNvTg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 4　highlight 模型结构：①～③ 得到每个句子的上下文表示，④ a 决定选哪些句子，④ b 决定删哪些重复句****

highlight 模型的结构如图 4 所示。整个模型围绕两个问题展开：**选什么**，以及**删什么**。

* **理解问题与原文。** 模型将 query 与文档拼接成一个序列，送入 mmBERT-base 编码器。这样，文档中的每个词都能直接与 query 中的每个词对照，"电池容量"与"5000mAh"这类对应关系可以在词级别被捕捉到。mmBERT 是多语言模型，支持 8192 的长度，并交替使用局部注意力与全局注意力，适合一次读入较长的网页窗口；超长文档则按整句切分为相互重叠的窗口处理。

* **形成句子表示。** 对每个句子内部的词表示，分别取均值、首词和尾词三者拼接，得到该句的句向量，从而兼顾整句语义与句子的边界信息。

* **参考上下文。** 在句向量之上，模型再叠加 4 层句子级 Transformer，同时把 query 作为一个额外位置输入，并加入句子顺序信息。之所以需要这一层，是因为很多句子单独看并无价值，只有结合上下文才能判断是否应当保留，例如表格的表头、"该机"这类指代，以及"以下三种方式"这类引导语。

* **决定选什么。** 相关性头输出每个句子与问题相关的概率。训练时同时使用两个损失：一是让分数贴近教师打分，使相同分数在不同文档中含义一致，线上才能对所有文档使用同一个阈值；二是成对排序损失，highlight按分数从高到低取句，句子之间的先后顺序是决定结果的关键。

* **决定删什么。** 覆盖关系头判断"句子 i 是否包含句子 j 的全部相关信息"。这一关系是有方向的："电池容量 5000mAh，支持 66W 快充"覆盖了"该机内置 5000mAh 电池"，反之则不成立。普通的相似度是对称的，可能出现先选中短句、再把信息更完整的长句删掉的情况；而有向的覆盖判断只会删除那些被已选句完全覆盖的句子。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19b6762a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FD0qMsFCrMy4KhLnFZicw4Q1layZQicBzc02ibA8N9qzicNumvJcXuuBTTatKNEsibLPibtFXa1owATRVX9w74FCZkC8nRcSfYf5Ae8r0SmUicQE2O0%2F640%3Fwx_fmt%3Djpeg)

## ****△ 图 5　解码流程与示意例子：句 4 覆盖句 2、3，因此删去 2、3；句 2 不覆盖句 4****

得到句子分数和覆盖关系之后，按照下述过程生成最终结果：

* 计算相关性与冗余度参数，θ 为相关性参数，τ 为冗余度参数，两个参数通过在验证集上联合校准。

* 按分数从高到低依次取句，分数低于 θ 时停止；

* 遇到被已选句覆盖的句子则跳过；

* 对于极长的页面，输出总长度限制在 4000 字以内；

* 最后按原文顺序拼接返回。

以图 5 中的例子来说明：

query：询问某型号手机的电池容量和快充功率。

* 句 4"电池容量 5000mAh，支持 66W 有线快充"分数最高，最先被选中；

* 句 2 和句 3 只提到了 5000mAh，已被句 4 完全覆盖，因此跳过；

* 句 6 介绍的是充电速度，属于新信息，予以保留；

* 导航栏和发布会时间的分数低于阈值，不予选取。

* 最终只返回两句话，答案完整且没有重复。

GEEK TALK

04

效果

我们从两个层面评估 highlight 的效果：一是单轮搜索结果的长度与质量，二是Agent 完成整道题目时的成本与准确率。前者解释"为什么能省，省下来之后质量是否受损"，后者回答"能省多少"。

**单轮搜索效果验证**

单轮检索是日常任务的基础场景，为了完成此项评测，我们构建了外文与中文两个单轮评测集，并结合query检索出的网页全文与我们抽取出的摘要内容，通过大模型完成QU粒度 & Q粒度 自动评估，从而验证效果。实验证明，单条qu结果下，****长度约为全文的五分之一，质量基本持平。****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29f065e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy6T4tlnhE4niaPgPTUibSqiaeTBU3ibP6yqpK9cuSMA2RRETvPXQLwJPSg1H3T1zK71vVuPL31cwiaykicn4T9x2OwnCI5MPia50FQkjk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 6　单轮评测：外文与中文两个评测集上全文与 highlight 的返回长度、单条结果有用率和 query 粒度可用率****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25a339e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FD0qMsFCrMy4g5EicN7Cf49EvHLd6NnykbPWc8ic1pX5dOQ1cViaOWNferWu38Uxg3DPdC66ZKQHCJTLMrjmxOWJFFp5zTgmy5kJQqlgWfXMkjQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其中，qu1+ 表示单条结果对回答问题有用的比例，q 粒度可用表示一个 query 下至少有一条有用结果的比例。从结果来看：

**1. highlight长度降至全文的 18%～22%**，平均约为五分之一。这意味着同样的上下文窗口可以多容纳约 5 倍的搜索结果。

**2. 中文集的质量与全文持平**：qu1+ 仅相差 0.3 个百分点，q 粒度可用完全相同；中文集下基本已可将query相关所需内容完整抽取。

**3. 外文集略低于全文**：qu1+ 低 1.8 个百分点，q 粒度可用低 1.6 个百分点。外文集轻微下降存在网页句子更长、跨句依赖、指代链更复杂等原因，持续优化中。

**Agent效果验证**

在 Agent 场景下，搜索 API 的主流调用方式分为两种范式：`web search + fetch` 与纯 `web search`。我们基于 DeepSeek Harness 搭建了配套的评估框架与评估流程，从答案准确率和调用成本两个维度，对全文与 highlight 两种返回形式进行系统化评估。

****web search + fetch 范式。**** 如图 7 所示，用户 query 进入 Agent 迭代循环后，Agent 会根据当前的信息缺口发起多个子查询，并发检索并合并结果；若搜索返回的摘要信息不足，则由大模型挑选 URL，调用 `web_fetch` 抓取网页，并转换为带字符上限的 Markdown，支持原文与摘要两种模式。新获取的信息回流到循环中，由模型判断是否继续检索或抓取，信息充足时输出最终答案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=31d96143&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy6eMcp39jSthFrSCzX6NWZrrherRibMoyMIrUj6FSOKRCChCtna6jCoLUByAmP3QPI2Tozwjmz2JGwA6D6GgSfIuOoLjMmESJrM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 7　web search + fetch 范式的 Agent 调用流程****

**only web search 范式。** 如图 8 所示，输入 query 后，系统先注入提示词，要求模型多次搜索、交叉验证并引用来源，随后进入大模型回合循环：模型生成检索词并调用搜索，可配置返回条数、类型等参数，拿到包含标题、链接以及 highlight 或全文证据的检索结果，再将结果回传给模型继续决策；当模型调用 `submit_final_result`，或预算耗尽被强制合成时，输出最终答案。该范式不做额外的页面抓取，链路更轻，完全依赖搜索返回的内容作为证据，因此对返回内容的质量与长度更为敏感。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84e7834d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FD0qMsFCrMy6lCkCDibuyrSQUo4ZYzWNuUBQseRicr5pspQHkXGMgCfjpslB3qKPNDga6fZQMOALGL5TQcaZXTda3gK2NfenIicTiatCBFxbBxe8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 8　only web search 范式的 Agent 调用流程****

**端到端结果：成本大幅下降，准确率基本不变。** 在上述两种范式下，我们分别以 DeepSeek v4.1 flash 和 GPT 6.1 sol 作为 Agent 模型，在复杂 Agent 评测集合上，以全文和 highlight 两种形式调用同一个搜索接口，统计准确率与单题成本（搜索费用与大模型费用之和）。结果如图 9 和下表所示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bf5502f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FD0qMsFCrMy6NpnvoerH55iciaqJ4TK2xSSDt07aeCDSageREe8SLSaqKsMCHCE79p3oTwIP64fltDLKsLEJ3gtOCVj9dCOzvjzttSXIRjO0p0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## ****△ 图 9　Agent 端到端评测：不同 harness 框架与 Agent 模型下，全文与 highlight 的单题成本对比（右侧为准确率变化）****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92b598ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FD0qMsFCrMy6lcN8IhsRTHAwAwOxjRoeoMY6OcIxdrA8oMEQt8gx3FmeDJMxOohWh3LTjFn12eHiaUoAkv8jEicffb1l8iamcE7F8ryCI1IJmwc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以看到，highlight 相比全文将单题成本降低了 36%～82%，而准确率的变化只在 −1.6～+0.5 个百分点之间。Agent 模型越昂贵，节省的效果越明显：以 GPT 6.1 sol 为例，单题成本从 27.39 元降至 4.95 元，准确率反而提高了 0.5 个百分点。

GEEK TALK

05

总结

通过"大模型教师离线标注、小模型在线抽取"的方式，highlight 对每个 query 与网页实施精细化的选句与去重，在降低调用成本的同时保持了答案质量，并在面向 Agent 的搜索效能提升上取得了不错的成绩：Agent 端到端评测中，单题成本降低 36%～82%，准确率变化在 ±1.6 个百分点以内；单轮评测中，返回长度仅为全文的 18%～22%，中文集质量与全文持平。

返回内容的精炼与完整是面向 Agent 的搜索 API 的核心问题之一，未来会在以下两个方面持续开展系统性工作：

1、结合 Agent 的任务上下文，不仅考虑摘要对子问题进行抽取，同时关注对完整任务的价值判断，使 highlight 兼顾整个任务所需的信息；

2、进一步补齐缺少的上下文信息，持续缩小中外文场景与全文之间的差距，不断提升抽取结果的完整性与可读性。

END

**推荐阅读**

[AIGC原生视频的双螺旋 Loop Engineering 实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607882&idx=1&sn=29dc274865dbd06fd48a35d98aff7593&scene=21#wechat_redirect)

[System 1 决策模型在Feed场景的应用](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607860&idx=1&sn=1f04106b3b4d662432c293597aa459d4&scene=21#wechat_redirect)

[从代码生成到需求交付：DarkFactory 的工程实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607833&idx=1&sn=46122dcf464df97a601d62e805c5e617&scene=21#wechat_redirect)

[研发Loop的上下文优化与多Agent协作实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607822&idx=1&sn=aff3817a60d009e1427b8ea14823c07a&scene=21#wechat_redirect)

[AI 内容核查怎么做：智能内容 AI 核查系统实践](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607774&idx=1&sn=fe90aff1e78ff6f023dabeb9dcf2ad63&scene=21#wechat_redirect)

![图片](https://mp.weixin.qq.com/s?__biz=Mzg5MjU0NTI5OQ==&mid=2247607899&idx=1&sn=f8dfe281bd700fd6aa39ba9f999bcf17)

一键三连，好运连连，bug不见👇

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8b2873e8&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5MjU0NTI5OQ%3D%3D%26mid%3D2247607899%26idx%3D1%26sn%3Df8dfe281bd700fd6aa39ba9f999bcf17)
