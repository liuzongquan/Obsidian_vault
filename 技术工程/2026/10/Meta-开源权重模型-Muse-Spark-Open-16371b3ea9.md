---
title: "Meta 开源权重模型 Muse Spark Open"
source: "稀土掘金技术社区"
category: "技术工程"
score: 84
published: "2026-10-16T14:39:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NjU3Nzg2Mg==&mid=2247548196&idx=1&sn=74d78e93e755bfd3da8e07ea837bbb65"
tags: ["Muse Spark", "816B参数", "MoE架构"]
---

# Meta 开源权重模型 Muse Spark Open

Meta开源Muse Spark Open，816B参数MoE模型，1M上下文，原生支持文本图像视频音频输入。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NjU3Nzg2Mg==&mid=2247548196&idx=1&sn=74d78e93e755bfd3da8e07ea837bbb65)

## 内容

稀土掘金技术社区 2026-10-16 14:39 四川

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=87c7fb67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FBRUibSegkTcMgynnmVoWYpZhKCN9mpgBKr67YCUndlrFQIjibyicxf57fZQViby4MUKVwPpIPA9jhciagd5PETXRibnY7axGpRZa2bMn5DMqs1Pibg%2F0%3Fwx_fmt%3Djpeg)

10月15日，Meta开源最新权重模型-Muse Spark Open，官方将其定位为“目前美国最强的开源权重模型”，专为编码（coding）和代理式（agentic）任务设计

核心要点

· 参数规模：总计816B参数（Mixture-of-Experts架构），推理时激活约42B参数（通常为256个专家中激活8个）。效率较高，适合长上下文场景

· 上下文窗口：高达1M tokens（1,048,576），可处理整个大型代码仓库、复杂依赖、多文件重构和长时程任务，无需频繁切分

· 多模态：原生支持文本 + 图像 + 视频 + 音频输入，文本输出

· 量化与格式：提供BF16和NVFP4版本（部分平台有其他量化），便于高效部署

· 可本地运行：首次在其规模级别支持桌面部署——两台Apple M5 Ultra Mac Studio（借助最新MLX框架 + 统一内存）即可运行，实现“桌面超级计算机”；也可在NVIDIA/AMD/Intel硬件上高效推理

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=71601ea5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NjU3Nzg2Mg%3D%3D%26mid%3D2247548196%26idx%3D1%26sn%3D74d78e93e755bfd3da8e07ea837bbb65)
