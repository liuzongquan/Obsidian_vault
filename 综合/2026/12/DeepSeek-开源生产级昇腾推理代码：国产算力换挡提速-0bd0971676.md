---
title: "DeepSeek 开源生产级昇腾推理代码：国产算力换挡提速"
source: "DeepSeek"
category: "综合"
score: 88
published: "2026-12-01T20:22:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485923&idx=1&sn=f40cec241cef77420101c605af8e202b"
tags: ["DeepInfer", "昇腾950DT", "277ms首字时延"]
---

# DeepSeek 开源生产级昇腾推理代码：国产算力换挡提速

DeepSeek开源昇腾平台生产级DeepInfer推理代码，98K输入下P50首字时延277ms、单流138 Tokens/s。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485923&idx=1&sn=f40cec241cef77420101c605af8e202b)

## 内容

原创 深度求索 2026-12-01 20:22 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=17152772&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FT5aPbYwzUBMaAuDCHF4orqudP94F0WUWQshQicMjBow0a5wMcXflSbd4mA0HOkXFUVNzK5Dqc79mzOicvVrFSquic0ic2baiaEfiazFLeU3ZCfibzo%2F0%3Fwx_fmt%3Djpeg)

兼顾服务质量与商业回报，加速推进国产算力部署优化

今天，我们正式开源 DeepInfer 在华为昇腾平台上的**生产级推理代码**。本次开源版本系统性地优化了核心算子、通信与内存管理、推理流程与任务调度等。

基于本次已完成的优化，DeepInfer 在华为昇腾平台上实现了全球第一梯队的低延迟和经济性，并在生产环境中承接了 DeepSeek V4.1 Flash 的大规模用户流量。以下是该模型在华为昇腾 950DT-PC16 UBL128 机型上的实际线上运行数据：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9754bbdd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FT5aPbYwzUBP4nMHt9Ps2p2601ibxMia3zgia1SLZP60EuskkHxJu8zlQpqBXgt1RYXQUaMM6mZz7QzdO8bEXHHiaKkcE9nJ8vLtDJBhFRS4LGJo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在平均 98K Tokens 的输入长度下，模型的 P50 首字时延为 277 ms，单流输出速度达到 138 Tokens/s，折合每卡每小时收入 118 元（按闲时价格），兼顾了服务质量与商业回报。以昇腾为代表，新一代国产算力按最高标准提供 AI 推理服务的能力，已在我们的真实业务中得到验证。

**开源地址**：<https://github.com/deepseek-ai/DeepInfer>

我们希望通过开源全套源代码的方式，帮助更多团队加速完成在国产算力上的部署和优化，进而加速推进技术普惠。期待在不久的将来，更强大的智能跨越算力门槛，惠及更多组织与个人。

![图片](https://mp.weixin.qq.com/s?__biz=Mzk0OTYwNzc3NQ==&mid=2247485923&idx=1&sn=f40cec241cef77420101c605af8e202b)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=19e6dc32&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0OTYwNzc3NQ%3D%3D%26mid%3D2247485923%26idx%3D1%26sn%3Df40cec241cef77420101c605af8e202b)
