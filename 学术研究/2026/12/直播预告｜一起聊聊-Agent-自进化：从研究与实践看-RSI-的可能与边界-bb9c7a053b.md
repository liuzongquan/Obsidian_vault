---
title: "直播预告｜一起聊聊 Agent 自进化：从研究与实践看 RSI 的可能与边界"
source: "魔搭ModelScope社区"
category: "学术研究"
score: 60
published: "2026-12-01T21:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516322&idx=1&sn=349d30f29e658c77a379aa9359e8b652"
tags: ["RSI", "Agent自进化", "直播预告"]
---

# 直播预告｜一起聊聊 Agent 自进化：从研究与实践看 RSI 的可能与边界

魔搭等联合举办Agent自进化直播，四位嘉宾分享递归自我改进的能力演化、奖励作弊与评测审计。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516322&idx=1&sn=349d30f29e658c77a379aa9359e8b652)

## 内容

魔搭ModelScope社区 2026-12-01 21:13 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=085c32a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZRjYyg0J4cemu7BZicvyDGcKiaeqExD0XJqP5Vibiak5YM7S4ITVZ0TDhcg5aplb2KZJW5VcicknRVvnIO0icffaoIibn67wN9lBW3N0w%2F0%3Fwx_fmt%3Djpeg)

本周四晚 8-10 点，线上见~

一个 Agent 发现自己经常漏掉任务约束，能不能把这次的教训变成下次执行前的一道检查？如果改完分数涨了，我们又怎么知道它遇到新任务时还管用？

递归自我改进（Recursive Self-Improvement，简称 RSI）研究的，就是怎样让 Agent 参与这个循环。它可以根据上一轮的反馈，提炼能跨任务复用的能力，为后训练补充样例，或者调整科研工作流程。改动落在不同地方，判断有没有进步的证据也会不同。

这期 **AI Insight Live**，由 Hugging Face、ModelScope 魔搭社区、机智流社区、OMDSH 社区联合主办。我们邀请了四位嘉宾分别从能力演化、评测审计、开源调优和科研实践出发，聊聊怎么实现这个循环，以及它在哪些环节容易失效。

**活动主题**　一起聊聊 Agent 自进化：从研究与实践看 RSI 的可能与边界

**直播时间**　2026 年 12 月 3 日（周四）20:00–22:00，北京时间

**联合主办**　Hugging Face、ModelScope 魔搭社区、机智流社区、OMDSH 社区

## 四位嘉宾，四场分享

### 汤维栋

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=484a6cd3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTN3upcxAgz2MhcFWRPw4uYEZ0fwPqibyghGPal34aXPicKwYy19jqqbJxPLGNHv9iaSDwVggsicyicOhicVJr5VTMglZwdGwtfa7icSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**分享主题：**The Trinity：能力驱动的多模态智能体递归自我提升

香港科技大学博士生，InfRec 创始成员兼 CRO

一个 Agent 在某个任务上学会了检查约束、修正计划，这套方法能不能在另一类任务上派上用场？这场分享从「能力」出发，讨论怎样提炼不同任务的共性，并让改进跨任务复用。

论文链接：

<https://www.modelscope.cn/papers/2610.36077>

### 王晓博

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4853a03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQ30oa4Mn4Fr8cVobgBx5krc3r9kPHVXJjILEqZFHbdW0Or8knw3vhj5lL3ViciaLNH0I5ZibGYvhWHmx39Isicz4RXeMp58ThoxP8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**分享主题：**Identifying Reward Hacking in Recursive Self-Improvement

中国科学技术大学博士生，北京通用人工智能研究院实习研究员

当分数成为下一轮优化的依据，Agent 也可能找到获得高分的捷径。这场分享聚焦「奖励作弊」（reward hacking），讨论评测与审计如何识别分数上升背后的问题。

论文链接：

* <https://www.modelscope.cn/papers/2611.07624>
* <https://www.modelscope.cn/papers/>2610.32253（NeurIPS 2026 Workshop）

### 郑耀威

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b359ceb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZRdtia732mcCd6sAB0ydZfqG3WV2o1a9079sZia15oibDRqkLia0HuOOvhLEpPxujxYXSG0dTECFrB0Nd7qRv49rKP8XbYtxIxDcZk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**分享主题：**从许愿式编程到许愿式调优：开源 Agent 统一自进化框架

北京航空航天大学博士，LlamaFactory 作者，PrismShadow CTO

把一句「帮我写个功能」换成「帮我把模型调好」，Agent 要处理的就包括数据、训练和评估。这场分享从开源框架的实践出发，讨论这些环节怎么接成一轮可反复执行的调优流程。

相关链接：<https://github.com/Prism-Shadow/penguin-harness>

### 冯张驰

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b92fb5dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRbECriaV3Thelf8e9k7EaY1ldjdUI1hqLG2N9dMDTstlDdPnZwQNcic1GfbUUDGP91yKsmicdG9Ouvy7GSZ0am4WXkVUq7WXVGBY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**分享主题：**构建RSI时代的科研agent

北京航空航天大学博士生，LlamaFactory 共同作者，SpeedAI CTO

做研究时，一次走不通的实验也能帮助排除假设。从提出假设到验证结果，哪些经验值得留给下一轮，哪些判断需要研究者来做？这场分享把 RSI 放进科研流程里讨论。

相关链接：<https://speedai.com/codar>

---

## 活动议程

**20:00–20:05**　开场与嘉宾介绍

**20:05–21:05**　嘉宾主题分享

**21:05–21:45**　圆桌讨论

**21:45–22:00**　观众问答

如果你正在搭 Agent、跑自动化评测，或者尝试把 Agent 用进自己的研究，欢迎带着一个你遇到过的问题来直播间聊。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9397d803&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZRJ8X94knEZnNLkKGMQXrunD9hu2bhehGLgvH9F0dhDufmSjU4vJ2hPLZKr0q1fDh1holnbfmqLg8fpBhy0LPQM4GrY0uWBJ8U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

---

👇 2026魔搭开发者大会

与全球主流开源模型、AI 工具的核心作者面对面

即刻报名

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=acf2844d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTrq0PLqoibxzCJUCzsLQ6K7TPiaibRpCMraZQ0Tps4kS1BAegxe4ibXxTChp2EqSy0ZTicpibjyODQbfJQnBdibqfNfgfLkB6ITrtsqk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3b8e6501&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516322%26idx%3D1%26sn%3D349d30f29e658c77a379aa9359e8b652)
