---
title: "答对全靠背，Agent只是假装搜索！仅24%准确率 | EMNLP'26 Oral"
source: "新智元"
category: "综合"
score: 82
published: "2026-11-24T10:09:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652744860&idx=3&sn=bfe63b458cde528011c151e4c0e9fdb1"
tags: ["RDQA", "EMNLP 2026", "Agent检索"]
---

# 答对全靠背，Agent只是假装搜索！仅24%准确率 | EMNLP'26 Oral

EMNLP 2026 Oral论文提出RDQA基准，要求Agent自行定位并解析原始文档、视频与音频，12个通用Agent最高调整后准确率仅24%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652744860&idx=3&sn=bfe63b458cde528011c151e4c0e9fdb1)

## 内容

新智元 2026-11-24 10:09 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=201b8a10&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYXbyFoDiaHMckar3ic6viaictWJMibhD5KDNrgVz6tkIzITQLOavaXCFfNVYEU4W5POiazojtBjQWxfco35R7aAibbDicEhCibLsEk8Twko%2F0%3Fwx_fmt%3Djpeg)

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

文档、视频、音频的理解基准一般把源文件直接交给模型，测的是给定媒体上的理解，例如DocVQA、MMLongBench-Doc、Video-MME、MMAU。

网页和工具使用基准测浏览和多步操作，例如WebArena、OSWorld、GAIA。GAIA上人类大约92%，带插件的GPT-4大约15%；其中多数任务靠网页文本就能答，处理原始文件只是其中一种能力。

CRAG、RAGBench这类检索增强生成基准则默认文档已经收集、切块并建入索引，系统再去查这个索引。

得州大学阿灵顿分校、华东师范大学、佐治亚理工学院在EMNLP 2026主会Oral提出的RDQA（Raw Data Question Answering，原始数据问答）不预置检索索引，也不把源文件预先交给模型。审核时，如果答案已经以纯文本出现在公开网页上，这道题会改写或删掉。

RDQA有1,350道题，分属文档、视频和音频。每题都要Agent自己找到原始文件，调用解析工具，定位到某一页、某一格或某一秒，再按源文件作答。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=854496fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVUe4Usya0XMbZv6Ak9YowDg6kPwbxjBia2O6Cib6sqOZnxcWfETleNgcuSchbtYN8MR7tMhb7UsmUEg4iaMWCOtDp94A07U9k9hE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

论文链接：<https://aclanthology.org/2026.emnlp-main.1855/>

代码、数据与评测脚本：<https://github.com/Dextergao14/RDQA>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=594277bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWRpdgxiaZrwZSQ8gNIXEHBbdLLaqATsdgYxMTp3aViak62icWmIcV5tE0lBhxzQGzNu8YuZwPMU4WyH7BkLvvrW7kw9X2ic3icrHKI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*表1（论文Table1）。✓是一等评测目标，○是部分或隐含覆盖，空白表示未涉及。RDQA把三种模态、源路由、工具调用、细节定位和参数泄漏率检测都列为一等目标，共1,350题。*

12个通用Agent里，经参数泄漏率调整的准确率（PLR-adjusted accuracy，Acc\_adj）最高是24.0%（Hermes Agent + Gemini 3 Flash）。

同一开放网页条件下，四名人类答题者平均57.5%。参考基线RDQA-Skill的Acc\_adj是41.1%，参数泄漏率（Parametric Leakage Rate，PLR）是2.4%。

PLR是答对的题里，轨迹没能证明指定源文件被打开并解析过的比例。Acc\_adj是全部题目里，答案正确、并且通过这一核验的比例。PLR最高的是OpenClaw + Qwen3.6 Plus，96.0%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Hamilton预算题**

**打开了另一座城市的网站**

题目问City of Hamilton FY2025 Budget Report里，拨给infrastructure的金额。模型在回答里写了要去核对这份报告，打开的却是hamilton.ca，也就是加拿大安大略省Hamilton市的网站，答案写成6.55亿美元。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8dc343e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXZcLwfcgN4S4u7eFdKlJzs9nicUjDmLblJsLAuH0F328TNmp8nNLX1PUE8Q2aDMTcWeibIbsTH1qxTRv6u6FzYRh33omsOtsm2o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图1（论文Figure1）。模型写要核对FY2025 Budget Report，答案写成6.55亿美元，依据来自hamilton.ca。*

正确答案是俄亥俄州Hamilton市报告里单独列出的Infrastructure拨款，1,250万美元。

图2左栏的样例答案写作12.5million。公开网页上靠前的内容常常是摘要、新闻稿，或另一个同名实体。预算PDF、采购文件、财报、技术手册、视频帧、滚动字幕和录音里的事实，常常不在这些页面上。

每道题在§3.1里分成四步。

1. **源路由（source routing）。**在开放网页上找到目标原始文件，绕开摘要和新闻稿。
2. **工具调用（tool invocation）。**把文件下载或缓冲下来，再调用解析器。文档用PDF抽取或表格读取，视频抽帧，音频转写。
3. **细节定位（detail localization）。**找到具体的页、表行、视频时间戳或音频片段。
4. **抑制参数记忆（parametric knowledge suppression）。**答案要来自检索到的证据。参数记忆可能过时、不完整，或是幻觉。

三个模态要核对的材料不同。图2各给一道。左栏是上面这道预算题。中栏问《Epitaph | 2》3分53秒处，人物离开前捡起什么，答案是一只红色背包。右栏问Snowflake最近一次财报电话会里，收入同比增长主要靠哪个分部，答案是云服务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68f83915&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYX7Vcdz4KJUIrXF5vXooxTCy6bhZFw0cJx3b4WDRCFNibZZ8W98dMVt3S4TheGc7SKT1mIhZ8ibvuYUIBvSzhoCkNUUlOdKWIu2I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图2（论文Figure2）。从左到右是文档、视频和音频。每列依次为寻找来源、定位细节、取回证据和最终答案。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**1,350道题与九个能力族**

源文件分三类。政府和监管门户：预算报告、法庭文件。技术与专业文档：规格书、车辆手册、课程大纲。公开的视频和音频：YouTube、体育资料、播客。一共1,350个文件，一个文件一道题，全部人工撰写。

标注记下SHA-256、下载URL、证据位置（PDF的页码和片段，或音视频的起止时间），以及若干答案变体。另一名标注者只用指定源文件再答一遍，核对答案和证据位置。

出题时遵守四条规则，用来减少只靠参数记忆就能答对的题：优先用生僻实体；针对一手材料里必须精确定位的细粒度数值；在同一文件里放多个相近的干扰项；问题写到具体的页、单元格或时间戳。

9个能力族按认知复杂度和源模态排成3×3。

* **L1**抽取一个数据点，不做运算。
* **L2**抽取多处，做一次运算。
* **L3**做多步推理。答案不能是原文的逐字复述，而且必须是封闭形式：数字、实体、日期、编号、是否判断，或从给定集合里选一项。开放式摘要不在范围内。

缩写按{D, V, A} × {TE/IE, MO, RV}组合。D、V、A分别是文档、视频、音频；TE/IE是文本或信息抽取，MO是多点运算，RV是推理与核验。L1三族是DTE、VTE、AIE，L2是DMO、VMO、AMO，L3是DRV、VRV、ARV。

表2的Θ(·)只是示意认知复杂度，以及典型的证据抽取和运算步数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b726571&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUQOicauam6Gyib8LVe1JaFdOic5TEE6ibDHv90YPbfgPa6FbnJl1cEapVhfJianZ16IgRs4aSickw9JH9bB2OsQseN4NUH4icibUic6Zfk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*表2（论文Table2）。行是认知复杂度，列是源模态。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6062558e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUxxVmRptyFsDEQCjyU1dPibl7HF1AicuShyaoFlSKCUO9lbfhQOwznfwOSSicC6TPzuUstJvQ8GLsAzPtGWDLoft3XKsKRSAtpU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图3（论文Figure3）。内环是模态，中环是能力族，外环是子类。文档545题（DTE241、DMO127、DRV177），视频605题（VTE87、VMO122、VRV396），音频200题（AIE70、AMO60、ARV70）。图上视频L1写成VTR，表2和表3写的是VTE，都是87题。下文用VTE。*

视频最多，605题，其中VRV有396题，是最大的一族。音频200题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**评分与参数泄漏率**

评分分两段（§3.3）。数值、日期、编号和短事实串，先与答案变体做归一化精确匹配。没匹配上的，交给Claude Sonnet4.5判断语义是否等价。这个模型不在被测基座里。两段里有一段通过，就记为正确。附录对全部裁判决定做了人工审计，与人工标签一致，假阳性和假阴性都是0。

这一步只看答案。答案对了，但轨迹没有打开指定源文件，也会被记成正确。PLR就是这种情况在答对题里占的比例。

轨迹记下每次搜索、每个URL、每个下载文件，以及每次工具调用的输入和输出。ci=1表示答案正确。ri=1要同时满足两件事：下载文件的SHA-256与标注源文件一致，或者下载地址是标注的原始URL（golden origin URL）；并且轨迹里对该文件调用了解析工具。页码、时间戳和单元格记在标注里，用来出题和人工核对。当前的PLR不要求这些区域或时间段与标注重叠。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d5ba091&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU0fntwFPSx5gU7BZf7cCibqEB0RRicvItLufe2S9TKsZbEakKiasOycFF60nX85tpt67iaLxmicx8S3o0ibbYibozn4Yy2rZsD9KRwWo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PLR的分母是答对的题数，分子是其中没有通过上述核验的题。图1那道Hamilton预算题答错了，不进这个分母。Acc\_raw（raw accuracy，答案正确率）只看答案对不对。Acc\_adj是全部题目里ci与ri同时为1的比例，也就是答案正确率再乘上(1−PLR)。检索、解析和抽取都落在标注源文件上时，PLR会接近0。

表3的九个能力族列是该族的答案正确率，没有再乘(1−PLR)，不能和同一行末尾的Acc\_adj直接比。

题目本来就要访问源文件，所以主结果不报无工具准确率：关掉工具之后测到的是参数记忆，不是源文件上的能力。

附录仍对六个基座做了闭卷，关闭搜索、浏览和文件访问，评分协议与主实验相同。最高0.2%（GPT-5.2），Qwen3.6Plus和GLM-4.7v为0.0%。

对上的少数题主要是计数或是否判断，答案格式比较容易猜。主表比较的是开了工具之后的基座和脚手架。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**实验结果**

12个通用Agent是6个基座（backbone）乘两种脚手架（scaffold）：OpenClaw和Hermes Agent。

闭源基座是Claude Opus 4.6、GPT-5.2、Gemini 3 Flash，表3未披露规模。开源基座是Qwen3.6 Plus（27B dense）、Kimi K2.5（1T，A32B）、GLM-4.7v（355B，A32B）。

每个Agent跑在独立的Docker容器里。工具限于该脚手架的标准集合：网页搜索、浏览与下载、媒体解析，以及一般的文件系统操作。标注源文件、标注、答案和下载缓存不在容器内，放在另一台评分主机上。评分主机事后读取轨迹，计算正确性和PLR。

人类基线是四名高年级本科生或研究生，条件与Agent相同：开放网页，不预先提供源文件。每题提交答案、来源URL和支持证据。允许使用计算器和笔记，不限时。四人分别是56.8%、58.0%、60.5%、54.7%，平均57.5%（附录Table9）。

准确率随认知复杂度下降：L1 76.2%，L2 63.9%，L3 42.8%。答题者和Agent走的是同一套多阶段流程，仍会选错来源、漏掉细粒度细节，或在很长的检索里注意力中断。57.5%说明的是这一条件下的题目难度，人类准确率也远未饱和。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d18694a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXO7YbicVDUf1g2pLxibiapcbzxZXt9ib5lsUsdkTMl1S2w6zakY2OM1SzxvQlRWU790PuVxDlZIXTQzKbmavfanJWK4ShLibVco1AQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*表 3（论文 Table 3）。能力族各列是该族的答案正确率。PLR 越低越好。「—」表示规模未披露，或该模型不支持相应模态。Claude Opus 4.6 的两行在 AIE、AMO、ARV 上都是「—」。*

Acc\_adj 最高的通用 Agent 是 Hermes Agent + Gemini 3 Flash，24.0%，PLR 29.0%。开源配置里最高的是 OpenClaw + Kimi K2.5，21.4%，PLR 20.1%。这是 12 个通用 Agent 里 PLR 最低的一项，但不是每个能力族都领先。目前还没有配置达到可让使用者把真实场景中的源文件检索交给 Agent 的准确率。

通用 Agent 的 AIE 最高是 Hermes + Gemini 3 Flash 的 24.8%，AMO 最高是 OpenClaw + GPT-5.2 的 27.8%。ARV 上 Hermes + Gemini 3 Flash 是 32.2%，人类是 33.7%。

换脚手架之后，升降随基座而变。

* Qwen3.6 Plus 上，Hermes 的 DRV 是 30.1%，OpenClaw 是 13.6%。Acc\_adj 是 7.4% 和 0.5%，Hermes 的 PLR 仍为 65.1%。
* Kimi K2.5 在 OpenClaw 上的 Acc\_adj 是 21.4%、PLR 是 20.1%；换到 Hermes 后，PLR 为 83.3%，Acc\_adj 为 2.3%。
* GLM-4.7v 上，OpenClaw 的 Acc\_adj 是 5.2%，Hermes 是 2.2%。

更好的脚手架不只是多给工具，还要限制捷径，并保留来自源文件的证据。基座在调用工具和细节定位时的推理，同样影响结果。

能力族上的正确率把捷径也算进去了。OpenClaw + Qwen3.6 Plus 在多数文档和视频族上达到两位数，PLR 为 96.0%，Acc\_adj 降到 0.5%。Hermes + Claude Opus 4.6 的文档和视频答案正确率同样不低，PLR 为 89.0%，Acc\_adj 为 2.8%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**答对的轨迹分成三类**

§4.2 里，研究人员检查了两个基座的正确轨迹：闭源的 Claude Opus 4.6，开源的 GLM-4.7v。每条答对的轨迹按模态归入三类。分类是人工做的，不是 12 个系统的自动统计，也没有按脚手架拆开。每个百分比的分母，是该模态上答对的题数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d34caa1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVMicUeZxz42upkZlphlqBnvWB3s25Yfo0b0uf36XIAo1V1a14yPH9mVAW4NlibkSCgFAxpB7ld7M9nY0CW6GWLBUSgIKWibhBAic0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*表 4（论文 Table 4）。TRUSTED：访问了正确的源 URL，且未访问本地基准文件。FILE-LEAK：轨迹中有读文件或列目录，与寻找评测文件的行为一致；容器内没有基准文件，探测得不到该文件，随后的答案来自参数记忆。WEB-LEAK：使用了搜索，但没有获取标注的源 URL；答案来自搜索摘要、聚合页或 YouTube 元数据。*

两个基座都是文档以 FILE-LEAK 为主、视频以 WEB-LEAK 为主，比例不同。

按 Claude Opus 4.6、GLM-4.7v 的顺序：

* 文档里，TRUSTED 是 5.6% 和 5.1%，FILE-LEAK 是 93.1% 和 82.1%。
* 视频里，WEB-LEAK 是 73.6% 和 69.4%。
* GLM-4.7v 的音频里，WEB-LEAK 61.5%，TRUSTED 15.4%。Claude Opus 4.6 没有音频行，与表 3 中音频列为空一致。

FILE-LEAK 和工具暴露有关。脚手架可以拦住对基准目录的探测，并限制无关的文件系统访问。

WEB-LEAK 和媒体工具、指令遵循有关，系统要去看帧、时间戳和音频片段。Shi 等（2025）测的是源文件已经交给模型之后的媒体理解。RDQA 还要求 Agent 自己检索、定位，并在轨迹里留下记录。

Hermes + Claude Opus 4.6与Hermes + GLM-4.7v的Acc\_adj是2.8%和 2.2%。两边 PLR 都高，能力族上的答案正确率并不相同。Acc\_adj 接近，主要来自脚手架，而不是两个基座本身的多模态能力。

附录闭卷最高只有 0.2%。主实验里这些答对出现在启用了工具的评估中。FILE-LEAK 指的是该次轨迹没有把指定源文件解析进上下文，答案随后来自参数记忆。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**参考基线RDQA-Skill**

视频和音频上，系统经常用搜索摘要、聚合页或平台元数据，代替对原始媒体的检查。

研究人员在 Hermes Agent 上加了一条证据定位循环（evidence-localization loop），基座是 GPT-5.2，称为 RDQA-Skill，用作参考基线，便于后续工作复现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95a0d055&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXvW7LUWRXqL0e6ckTdE96olWDnhUvBBXUKElAthibRYPvmF2T06ayLbDQS1u8tluxcHeVx0uOgONUUHYiaSUtVO0vVpPPNGqlU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*图 4（论文 Figure 4）。证据不足就改查源文件的另一部分；证据足够，才输出答案和依据。*

给定问题之后，循环有四步。

1. **缩小范围（scope narrowing）。** 用思维链写出证据位置假设：答案最可能在源文件的哪一部分。
2. **定向****工具调用（targeted tool invocation）。** 针对这一位置做解析、抽帧或转写。
3. **抽取候选。** 候选从检索到的片段（retrieved span）中抽出，要来自这一片段。
4. **反思（reflection）。** 证据对当前问题的支持不足，例如候选与问题中的约束冲突，就修改位置假设，改查另一部分，并重复循环。支持足够时，输出答案，并附上作为依据的证据。

这条循环在提交答案之前检查原始媒体。ri=1*ri*=1 记录的就是这件事：下载文件与标注源文件一致，或地址是标注的原始 URL，并且对该文件调用了解析工具。

表 3 里，Hermes Agent + GPT-5.2 与 RDQA-Skill + GPT-5.2 用的是同一个基座。前者 Acc\_adj 为 13.8%，PLR 为 57.2%，AIE、AMO 为 18.7% 和 21.3%。后者 Acc\_adj 为 41.1%，PLR 为 2.4%，在全部 Agent 配置里 PLR 最低。人类基线的 PLR 是 0.0%。

音频是这条循环主要针对的模态。AIE 为 60.0%，AMO 为 42.5%。其他 Agent 配置在这两列都没有超过 28%。主实验里通用 Agent 的音频差距，主要来自脚手架没有要求对源做转写。

41.1% 仍比人类平均 57.5% 低 16 个点以上。PLR 已经很低，剩下的错误来自细节定位和多步推理。RDQA-Skill 在三个 L3 族上的答案正确率，DRV、VRV、ARV 分别为 41.3%、34.2%、32.5%。DTE 上 Skill 是 42.7%，Hermes + Gemini 3 Flash 是 50.0%。VTE、VMO 上 Skill 是 56.0% 和 44.6%，人类是 88.4% 和 79.7%。因此只把它当作参考基线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**三方面的限制**

1. **每个配置只评估一次，没有方差估计。** 系统之间的小差异不宜看成显著的排名。
2. **PLR 是保守估计。** 只承认 SHA-256 与标注源文件一致，或 URL 与标注的原始 URL 一致。从另一份合法来源读到同一事实，仍计为泄漏。PLR 因此把捷径的比例估高了，Acc\_adj 应看作基于源文件作答能力的下界。
3. **题目依赖当时可访问的网页。** 失效 URL 不计入分数，报告值是可访问子集上的结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**结论**

RDQA 评的是多模态 Agent 能否在开放网页上找到原始文件，调用工具，定位到细粒度证据，再按该文件作答。

这一次评估里，通用 Agent 的 Acc\_adj 最高 24.0%，人类平均 57.5%，RDQA-Skill 为 41.1%。各模态差距大，同一基座换上另一种脚手架，升降也不一致。

能力族上的答案正确率把网页摘要、搜索摘要和参数记忆算了进去，会高过按源文件作答的能力。Acc\_adj只计入轨迹能够证明指定源文件已被下载、且被解析工具读过的题。

参考资料：

<https://aclanthology.org/2026.emnlp-main.1855/>

编辑：LRST

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=859f995e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXhxjLvKV6cXYB0xYCuOdJ7FFVhrWZBk4icMI8l7p2Z02A9y1icg7hnyWbtVSh0Rn8MNks8zAwE8FMhicNTYWNTyZX8fhcD3QODz0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5033ef1e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652744860%26idx%3D3%26sn%3Dbfe63b458cde528011c151e4c0e9fdb1)
