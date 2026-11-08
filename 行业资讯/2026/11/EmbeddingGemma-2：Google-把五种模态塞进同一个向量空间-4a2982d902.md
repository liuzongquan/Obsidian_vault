---
title: "EmbeddingGemma 2：Google 把五种模态塞进同一个向量空间"
source: "InfoQ 中文"
category: "行业资讯"
score: 82
published: "2026-11-08T10:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296808&idx=3&sn=5ac7045f9ca79c46cdf514a4d3156c4c"
tags: ["EmbeddingGemma 2", "768维嵌入", "多模态检索"]
---

# EmbeddingGemma 2：Google 把五种模态塞进同一个向量空间

Google发布EmbeddingGemma 2，将文本、代码、图像、视频、音频映射到统一768维嵌入空间。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296808&idx=3&sn=5ac7045f9ca79c46cdf514a4d3156c4c)

## 内容

InfoQ 2026-11-08 10:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f29a97a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNg4APC2lAyagTVxhqt3zbPYO7ibGMRgMY8XIkDmpXj5uTj0Q64L975mBwiaJAA1zWkGRf1su9dhR0lgQOiaCyevTyLpeRPXCyYXYw%2F0%3Fwx_fmt%3Djpeg)

EmbeddingGemma 2 超越文本，支持代码、图像、视频和音频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Sergio De Simone

译者 ｜ 田橙

Google 的 EmbeddingGemma 2 是一款紧凑、开放权重的多模态嵌入模型，基于 Gemma 4 构建，并采用 Apache 2.0 许可证发布。该模型旨在提高语义搜索和检索增强生成（RAG）的效率，同时针对设备端部署优化性能。

> EmbeddingGemma 2 旨在移动设备和笔记本电脑等消费级硬件上运行，可为设备端搜索、检索增强生成（RAG）、分类和聚类等应用提供低延迟的语义表示。

得益于多模态能力，EmbeddingGemma 2 支持广泛的检索任务，包括根据查询查找相关文档、屏幕截图和录音，使用自然语言搜索源代码，以及根据文本描述检索视频内容。

Google 表示，EmbeddingGemma 2 的关键特性是能够在统一的 768 维嵌入空间中表示文本、代码、图像、视频和音频。借助这项能力，开发者可以构建跨不同媒体类型进行搜索的检索系统，而无需为不同媒体类型维护彼此独立且不兼容的嵌入空间。

> 尽管来自不同模态，EmbeddingGemma 2 生成的嵌入仍处于相同的维度空间中，可以根据语义相似度进行比较。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=65e3cd47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjvYSKLNV2jiaOBYnAzLiaXibOh4Vln3QHlnCCPIaaVIYZtslRvyysSuSsdPicQVW7poVf0kbINjccNZrKRoZNxeP3iclvofg96qAW0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

该模型允许开发者只加载应用所需的编码器，其参数规模从用于文本和代码的 2.7 亿扩展到支持完整多模态能力的 7.4 亿。Google 表示，该模型“在代码搜索和技术内容检索方面显著超越 EmbeddingGemma 1，非常适合本地代码库索引和智能体代码搜索”。

EmbeddingGemma 2 支持 套娃表示学习（Matryoshka Representation Learning，MRL），可以将嵌入截断为更短的单位长度向量，从而降低存储需求。例如，以 bfloat16 精度存储 100 万个 768 维向量大约需要 1.5GB 内存，而将其截断到 128 维后只需 250MB，存储占用减少至六分之一。不过，这也意味着需要在检索质量之间作出取舍。因此，Google 建议仅在存储空间或搜索速度确有需要时使用截断。在 128 维下，该模型在文本任务上可保留约 90% 的质量，但在图像、视频和语音检索中的表现会下降到约 75%。

在评论这项发布时，Reddit 用户 Distinct-Target7503 肯定了该模型的多模态能力，同时质疑它在纯文本任务上的提升幅度：

> 这个模型令人印象深刻的地方，是它可以将图像和音频嵌入同一个共享语义空间；但如果只看文本任务，提升并不算巨大。

与此同时，Reddit 用户 Open-Adhesiveness-86 提醒开发者注意正确使用该模型的重要性：

> 初代 EmbeddingGemma 有两点让我踩过坑，而这些问题很可能仍然适用：任务前缀不是可选项。如果在索引文档时使用查询前缀，而不是“title: none | text: ”，召回率会明显下降。此外，如果要为 MRL 截断向量，应先进行切片，再对较短的向量执行 L2 归一化；如果先在 768 维上归一化再截断，就会得到范数不正确的向量。

EmbeddingGemma 于去年推出，重点面向“离线和隐私敏感场景，例如在本地搜索个人文件、使用 Gemma 3n 运行移动端 RAG 流水线，或者构建特定领域的聊天机器人”。EmbeddingGemma 2 已在 Hugging Face 上提供。

原文链接：

<https://www.infoq.com/news/2026/10/embeddinggemma-2-multimodal/>

声明：本文为 InfoQ 翻译，不代表平台观点，也不构成投资建议，未经许可禁止转载。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[顶尖 AI 实验室正在成为“人才黑洞”！Claude Code 团队工程师离职后首次受访](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296771&idx=1&sn=6d60c54425ff1e220c76bc03f96d9e25&scene=21#wechat_redirect)

[2.5小时一个零日，400多个root提权：Linux被AI挖成了筛子，人类逆向几周才看懂一个](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296772&idx=1&sn=4d7742a3836d989be4dc46afb1e971a3&scene=21#wechat_redirect)

[DeepSeek Harness 日活154万，官方开始给插件作者发Token：Agent 生态要靠开发者了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296725&idx=1&sn=de299b4c3e493cf3b625ccfa52a4174d&scene=21#wechat_redirect)

[刚刚，OpenAI 发布 GPT‑6 Cyber，横扫两大开源项目：Firefox 挖出 81 个高危漏洞，Linux 曝光 948 条提权路径](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296711&idx=1&sn=2195931555a49c1e12523e378017e04f&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=96dcd2ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D3)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=487b318b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651296808%26idx%3D3%26sn%3D5ac7045f9ca79c46cdf514a4d3156c4c)
