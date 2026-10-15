---
title: "阶跃星辰 Step 5 Preview 权重今日正式开源"
source: "稀土掘金技术社区"
category: "技术工程"
score: 88
published: "2026-10-15T13:36:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NjU3Nzg2Mg==&mid=2247548178&idx=1&sn=428cb9ec743af2b4acd6e40510974f4f"
tags: ["Step 5 Preview", "600B MoE", "权重开源"]
---

# 阶跃星辰 Step 5 Preview 权重今日正式开源

阶跃星辰开放旗舰模型Step 5 Preview权重，600B稀疏MoE、每token激活27B，支持100万token上下文与多模态输入。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NjU3Nzg2Mg==&mid=2247548178&idx=1&sn=428cb9ec743af2b4acd6e40510974f4f)

## 内容

稀土掘金技术社区 2026-10-15 13:36 四川

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af944ac3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FBRUibSegkTcPC6rykDI5hdJpnIGF4fm7NiaKt12FxibVM2j81FAIIsQRLlx5dYptB8Mrq55VqrY2vKrvf9offDZQZLBodgaeibRKpvnjAWVuaSA%2F0%3Fwx_fmt%3Djpeg)

阶跃星辰（StepFun）正式开放其旗舰模型 Step 5 Preview 的模型权重，开发者可本地部署与二次开发。

1、核心参数一览：

· 稀疏 MoE（混合专家），总参数 600B，每 token 激活仅 27B 上下文：支持 100 万 token 超长上下文

· 原生支持文本 + 视觉输入（多模态）

· 92 层 "窄深" 结构 + Sparse GQA

2、开发者需知：

· 权重下载：BF16 / FP8 双版本，Hugging Face、ModelScope 已上线

· API 定价：输入 7 元 / 输出 20 元 / 缓存命中输入 0.7 元 （每百万 token）

· 部署方式：支持 vLLM、SGLang 部署 OpenAI 兼容接口，也可使用 Transformers 离线推理

· 适用场景：AI 编程、长程 Agent 任务、合同 / 金融尽调、Deep Research、多步骤复杂任务执行

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d78313b0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NjU3Nzg2Mg%3D%3D%26mid%3D2247548178%26idx%3D1%26sn%3D428cb9ec743af2b4acd6e40510974f4f)
