---
title: "阶跃 Step 5 Preview 权重开放，技术博客同步上线"
source: "阶跃星辰"
category: "技术工程"
score: 88
published: "2026-10-15T11:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247488160&idx=1&sn=427a3dc2e5b84b0977e1e5ea075cfbd7"
tags: ["Step 5", "600B MoE", "1M上下文"]
---

# 阶跃 Step 5 Preview 权重开放，技术博客同步上线

阶跃星辰正式开放Step 5 Preview权重，600B总参、27B激活，支持100万token上下文与长程工具调用。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNTYxNzg5Mg==&mid=2247488160&idx=1&sn=427a3dc2e5b84b0977e1e5ea075cfbd7)

## 内容

原创 阶跃StepFun 2026-10-15 11:02 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94dbc16b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fb0DPsa8PwiaeJJAfWMrp3icbBsYUGIR2lkhPsDUS3XMstxvwOiaJc9QjTUxyj9ndGUiauP7FwxJG8PfvnBBmSTBjI4lNu4icN2rc8xiaJt9NKtib4I%2F0%3Fwx_fmt%3Djpeg)

面向长程 Agent 的架构与训练

今天，我们正式释放**Step 5 Preview 权重！**

本次开放：

* BF16 与 FP8 模型权重
* 技术博客
* 配套开源开发工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a24b305&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fb0DPsa8PwiadYqJNoZuNCCW7y0fFjx7icgYXG9UNaCwAK0DjHtrA8dPkXhRs6ODB2olLcobrJzuzMzAHWicNZ3qA7x9bBsgHzWy2lo7DqyWhSg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Step 5 Preview 面向长程 Agent 任务而设计，采用稀疏 MoE 架构，总参数量**600B**、每 token 激活参数仅 **27B**，支持 **100 万 token****上下文窗口**，原生支持文本与视觉输入，在 AI 编程、软件工程、专业知识工作和金融等场景表现突出。近期，Step 5 Preview 在 OpenRouter 周调用量、日调用量榜单中均位居全球第二。

目前，模型权重已上线 **Hugging Face** 和**ModelScope**，并提供面向多种芯片平台和推理框架的适配支持。开发者可以通过 **vLLM 或 SGLang** 部署兼容 OpenAI 接口的 API 服务，也可以使用 **Transformers** 进行离线推理，将模型接入自己的数据、工具和系统，构建智能体、应用、工作流与服务。

同步公开的技术博客，介绍了 Step 5 Preview 如何通过架构与训练的协同优化，支持更长、更复杂的 Agent 任务。关键设计包括：

* **92 层窄深架构：** 为隐式多跳推理提供更深的计算路径，同时控制参数规模与计算成本。
* **Sparse GQA：** 通过块级索引与稀疏计算合并，降低百万 token 上下文的计算开销。其中，8 token 块级索引可将索引与 top-k 选择开销降至原来的**1/8**。
* **更稳定的训练：**在关键状态与参数上保留 FP32 精度，结合细粒度梯度裁剪，缓解深层网络中的激活异常增长与梯度尖峰。
* **百万级可验证环境：** 覆盖软件工程、科学推理、机器学习研发和专业知识工作，并持续校准任务难度、多样性与评估可靠性。
* **面向长程任务的强化学习：**将上下文压缩纳入端到端策略训练，让 Agent 学习整理任务状态、继续执行；结合更精细的奖励归因，提升长轨迹的学习效果。

欢迎开发者与研究者下载、部署，分享实践经验与反馈。我们期待与社区一起，让 Step 5 Preview 在更多真实任务中得到检验与拓展。

---

立即体验

Hugging Face：

<https://huggingface.co/stepfun-ai/Step-5-Preview>

ModelScope：

<https://modelscope.cn/models/stepfun-ai/Step-5-Preview>

技术博客：

<https://platform.stepfun.ai/blog/inside-step-5-preview>

官方文档：

https://platform.stepfun.ai/docs/en/guides/models/step-5-preview

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d50326f3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNTYxNzg5Mg%3D%3D%26mid%3D2247488160%26idx%3D1%26sn%3D427a3dc2e5b84b0977e1e5ea075cfbd7)
