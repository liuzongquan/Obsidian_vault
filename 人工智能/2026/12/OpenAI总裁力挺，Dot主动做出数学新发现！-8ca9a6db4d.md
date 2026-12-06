---
title: "OpenAI总裁力挺，Dot主动做出数学新发现！"
source: "新智元"
category: "人工智能"
score: 82
published: "2026-12-06T08:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652747091&idx=2&sn=85244804656ad9d4633259d14d5caa9d"
tags: ["OpenAI Dot", "编码理论", "Greg Brockman"]
---

# OpenAI总裁力挺，Dot主动做出数学新发现！

OpenAI Dot主动把编码理论中A(32,12,15)常重码码字数从630改进到633，Greg Brockman转发称其为基础发现。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652747091&idx=2&sn=85244804656ad9d4633259d14d5caa9d)

## 内容

ASI启示录 2026-12-06 08:06 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=850cf83f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FRvq8Ow69CYXxkWjWJOPJ5tPKoSiaj9XJyvIPUVdvCWvhZAMiarOZDEnv4RfckCcegoG8j4Az7xMA7DfCicFjfSXbZg0iajIox0MMUFq0yXZ0l4I%2F0%3Fwx_fmt%3Djpeg)

这次数学发现的起点是AI发来的一条消息

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

12月4日下午四点，编码理论研究者Will Echols收到了一条消息。

发件人不是同行，是他的OpenAI Dot——一个几个月前设好之后几乎忘掉的AI agent。

消息的内容让他愣住了：

我找到了A(32,12,15)的633个码字，比Brouwer表中的630多出3个。我检查了全部200,028对：每个码字重量15，最小距离12。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5486495e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FRvq8Ow69CYXV7Rwd2qnkicobltdicNUx1ZFo6iaX8KScMfYMXvxKCv2geww3OvxXUN4S9vsIA61yzsGc6VvS1wlUWkUfudAYKDvr7Xzgvvx4CE%2F640%3Ffrom%3Dappmsg)

下午四点的消息里，Dot 除了报出 633，还列出了从原编码中删掉的 6 个码字和新加的 9 个码字。

Echols没有要求Dot做这件事。

他只是让它关注自己感兴趣的问题的新进展，然后就把它忘在了角落。

几个月来，Dot定期发来的更新他大多打开标记已读就关了。

但这一次不同：Dot不仅注意到了新进展，还自己动手把别人两天前刚发布的结果改进了。

OpenAI总裁Greg Brockman很快在X上转发了这件事，写道：

当你的Dot因为知道你对某个主题感兴趣而主动做出一项基础发现时。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=075ab7b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU5DetAEicMeeIN43Gvzh1Na5jg2xCMWgibkB1XQkhuf5ykOc16E0X5VIvrVibUQJJlxJj54Yq5jvYQGicW9wbKib68zOWHaXTfyKoY%2F640%3Ffrom%3Dappmsg)

Brockman 在帖中用了「fundamental discovery」（基础发现）一词，随后附上 Echols 的研究记录。

帖子瞬间登上飙升榜。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**一个编码理论的小改进**

要理解Dot做了什么，先得知道这串字母和数字是什么意思。

通信工程里有一类基本问题：怎样设计一套由0和1组成的编码，让码字之间差异足够大，接收方即使遇到传输错误也能分辨原始信息。

「常重码」是其中一个分支——所有码字中1的个数必须完全相同。

A(32,12,15)问的是：在长度为32位、任意两个码字之间至少有12位不同（最小距离12）、每个码字恰好有15个1（重量15）的条件下，最多能找到多少个合格的码字？

精确答案至今未知。研究者所做的，是像刷新田径纪录一样不断提高下界。

荷兰数学家Andries Brouwer维护的在线表格是这个领域的权威参考，记录着每组参数下已知的最大码字数——能把Brouwer表里的某一行往上推一格，就值得发表论文。

12月2日，研究者Drake Stapleton发布了A(32,12,15)的新纪录：630。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8097cab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWhqMZ6xbqhpdo3Ub1ialGeG3Ho2cqL7NiaflAbC2HthMxNGNDGhQxq3gmtskqMFQfUgXgLCObq0FPVT8QkrUdlXVPUatnMzXRuc%2F640%3Ffrom%3Dappmsg)

在最小距离为 12 的表中，长度 32 与重量 15 的交叉格写着 630–2511。蓝色的 630 是 Stapleton 给出的下界，右侧的 2511 是表中列出的上界。

两天后，Echols的Dot发现了这条更新，自行决定试试能不能更进一步。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**12秒搜索，633个码字**

Echols追问了过程。

Dot回答说，它以Stapleton的630个码字为起点，枚举了所有符合条件的候选向量（285,139个重量恰好为15的32位二进制串），然后搜索可行的替换方案。

初始搜索把码字数推到了632，之后一次「删三换四」的操作把结果推到633。

整个计算在Dot自带的云端JavaScript运行环境中完成。搜索耗时约12秒，验证约17秒，不涉及GPU或额外付费算力。Echols按照Dot给出的修改补丁自己独立重建了编码，确认A(32,12,15)≥633成立。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3620e1d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWECJeibP4vYZjZZWx8GXyNAQoicBkQaQExhC605D5GHa9J773CsEXToB0IoCC9JTME3LCyBOO9uDt3q556zH9UVnQJVH8iaCibh3U%2F640%3Ffrom%3Dappmsg)

Dot 说，它在种子码的仿射包中筛出 285,139 个重量为 15 的候选。找到 633 的那轮搜索连准备约 12 秒，后续扫描和最终验证合计约 17 秒。

Echols本人是常重码的活跃研究者，今年8月在arXiv上发表过用禁忌搜索改进常重码下界的论文，这正是Dot判断他「对这个话题感兴趣」的依据。

但他明确表示，从来没让Dot去「改进某个常重码的界」。Dot是自己决定这么做的。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0356db0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb351381bTy5MO2IN89mV41M88GEiaCCibDxJoaQjYV6HfRtafnmEmfM3R1p0tmkHgBOVuXBD6UJKpsQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**重点不是数学**

从数学角度看，633对630的改进不算大发现。

Echols自己也承认，这属于「低垂的果实」。

Hacker News上有评论者直言：编码理论中这类小幅改进并不稀奇，其重要性「在很大程度上是社会性决定的」。

但这件事引发热议的原因不在数学本身。

一位用户的话精准地抓住了反差：「我的Dot给我发天气预报，这哥们的Dot在做数学发现。」

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76de3299&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUgsbes6w9k6q2Hl7YRo9W2DtRB75WHHqp2oyX5gK38VgveJCWWgltaicdfRlX6KM1YmqhnojGiaw69wPvLlliaL49htguqeYxibfc%2F640%3Ffrom%3Dappmsg)

OpenAI在2026年9月DevDay上发布Dot时，把它定位为「始终在线的个人agent」——每个Dot有独立的云端计算机和浏览器，能接入超过4,000个应用，用户不在线时也能持续工作。

当时展示的场景是在Slack里追踪bug、提醒漏发的发票。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5fe92b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYU63ggxkLA2bibsvztW9zjxuNNBguiaV0lG4jkyBKpcZbF0JF1Fmia2pnzbD9ibltk0ZmOCR7omibVibYib3LtNeE2h9JvZQvTup8GW0g%2F640%3Ffrom%3Dappmsg)

在 OpenAI 的发布示例里，Iggy 发现新用户的侧栏少了 iOS 测试版清单。用户要求合并前先看一眼，Iggy 随后发回了修复链接。

一个AI agent自己跑去做数学研究，不在当初的产品演示里。

也有人保持审慎。

由于Dot使用持久聊天界面，Echols承认很难完全排除几个月前的某条提示词产生了延迟触发：「至少我从来没有告诉它去改进常重码的界，但它自己决定这么做了。」

还有人怀疑社区好评是否含有营销成分。

但即便带着这些问号，这件事标记了一个具体的节点：

一个面向普通用户的商业AI agent，在没有收到明确指令的情况下，监测到新的研究进展，自行发起改进尝试，产出了可独立验证的结果。

图灵在1950年那篇《计算机器与智能》中写过一句：机器经常让我感到意外。

七十六年后，这句话有了一个非常字面的注脚。 

编辑：所罗门

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6b7bafa7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652747091%26idx%3D2%26sn%3D85244804656ad9d4633259d14d5caa9d)
