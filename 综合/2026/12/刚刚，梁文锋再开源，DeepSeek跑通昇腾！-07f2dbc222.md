---
title: "刚刚，梁文锋再开源，DeepSeek跑通昇腾！"
source: "智东西"
category: "综合"
score: 86
published: "2026-12-01T21:12:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815553&idx=1&sn=91d20f9a83017942b4f7949bdd987da5"
tags: ["DeepInfer", "昇腾950DT", "V4.1 Flash"]
---

# 刚刚，梁文锋再开源，DeepSeek跑通昇腾！

DeepSeek开源DeepInfer昇腾生产级推理代码，公布98K输入下P50首字时延277ms、单流138 Tokens/s。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815553&idx=1&sn=91d20f9a83017942b4f7949bdd987da5)

## 内容

智东西 2026-12-01 21:12 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2ad43ba2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4AcuqX8KQv0t36sIqokxLUEtGh5MfhP8mZrXzWEHFdmpwQjwGWNjO8MkhSFPQsArNQ1Afgcsw9TaXAxOgvdaibZic1JWXIyCkcC6Gvk%2F0%3Fwx_fmt%3Djpeg)

智东西12月1日报道，刚刚，DeepSeek开源其推理框架DeepInfer在华为昇腾平台上的生产级推理代码。本次开源版本系统性地优化了核心算子、通信与内存管理、推理流程与任务调度等。

DeepInfer是DeepSeek自研的高性能大模型生产级推理框架，于今年10月20日开源，集成了FlashMLA、DeepGEMM、DeepEP等自研底层算子及推测解码、异步调度等机制，是支撑DeepSeek大规模线上服务的核心推理引擎。

DeepSeek称，基于本次已完成的优化，DeepInfer在华为昇腾平台上实现了全球第一梯队的低延迟和经济性，并在生产环境中承接了DeepSeek V4.1 Flash的大规模用户流量。

DeepSeek公布了该模型在华为昇腾950DT-PC16 UBL128机型上的实际线上运行数据：在平均98K Tokens的输入长度下，模型的P50首字时延为277ms，单流输出速度达到138 Tokens/s，折合每卡每小时收入118元（按闲时价格），兼顾了服务质量与商业回报。

开源地址：

https://github.com/deepseek-ai/DeepInfer

DeepSeek称，以昇腾为代表的新一代国产算力按最高标准提供AI推理服务的能力，已在其真实业务中得到验证。DeepSeek希望通过开源全套源代码的方式，帮助更多团队加速完成在国产算力上的部署和优化，推进技术普惠。

从10月开源DeepInfer推理框架，到如今进一步公开华为昇腾平台的生产级代码与真实营收账本，DeepSeek将自身在大规模线上流量中跑通的算子、通信及调度优化经验悉数摊开，为其他团队评估和部署国产算力提供了一份可对照的实测样本。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7d1fc734&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4MTQ4NjQzMw%3D%3D%26mid%3D2652815553%26idx%3D1%26sn%3D91d20f9a83017942b4f7949bdd987da5)
