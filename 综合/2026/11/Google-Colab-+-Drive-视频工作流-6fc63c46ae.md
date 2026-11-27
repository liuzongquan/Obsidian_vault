---
title: "Google Colab + Drive 视频工作流"
source: "浮之静"
category: "综合"
score: 70
published: "2026-11-27T20:53:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492839&idx=1&sn=611ef16c302e1ce23b086ae56414f3e0"
tags: ["ComfyUI", "Colab", "视频生成工作流"]
---

# Google Colab + Drive 视频工作流

博主分享用 Google Drive 存模型、Colab 跑推理的 ComfyUI 开源模型视频生成工作流，并给出一键安装脚本。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492839&idx=1&sn=611ef16c302e1ce23b086ae56414f3e0)

## 内容

lencx 2026-11-27 20:53 上海

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a410068b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FoghJwiaPb1CuQ7guia35MoICHX4GmrYqRySaNqljpATCoL5cOj7kPdGxib1PtNKxAY0HCibUibRHX81ubTWhBQoYMicOpy1Wax1eeks3Zyj8LKPIg%2F0%3Fwx_fmt%3Djpeg)

Gemini 4 Neon 在设计方面真不赖，很适合与 Codex 打配合。都说 AI 不要搞年订阅，但我愿意相信 Google 一次，花 $99 拿下了 Pro 年订阅。

单看 AI 能力，可能有人觉得不值，但它还送了云存储、算力、YouTube 会员等多项权益。如果把这些都利用起来，价值远大于 $99。

—————————

Google AI Pro 年付套餐包含 5 TB 云存储和每月 200 个 Colab 计算单位。为了把存储和算力都用起来，我用 ComfyUI 搭了一套开源模型视频生成工作流，用 Google Drive 存模型，用 Colab 跑推理。

一键安装：https://gist.github.com/lencx/46cc7be77b89ea1d4667b18938b432e3

每次准备生图或做视频，工作流都会先检查 Drive。已有的模型直接恢复，缺少的权重才从 Hugging Face 下载，校验通过后存入 Drive。几十 GB 的权重全程在云端传输，不用经过自己的电脑。任务结束后就可以释放 Colab 运行时，模型留在 Drive，下次接着用。

注：此工作流只是一个起点，大家可以基于它创建自己的工作流。感觉部署或修改配置麻烦，还可以交给 ai 来处理，我也在用 codex 连接 chrome 跑自动化。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2ac59b77&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzNjE2NTI3NQ%3D%3D%26mid%3D2247492839%26idx%3D1%26sn%3D611ef16c302e1ce23b086ae56414f3e0)
