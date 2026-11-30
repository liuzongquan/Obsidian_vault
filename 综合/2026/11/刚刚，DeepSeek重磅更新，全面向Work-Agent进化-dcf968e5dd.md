---
title: "刚刚，DeepSeek重磅更新，全面向Work Agent进化"
source: "PaperAgent"
category: "综合"
score: 76
published: "2026-11-30T11:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514106&idx=2&sn=459f34e35effe9320b80f3947cb8205c"
tags: ["DeepSeek Harness", "Work Agent", "语音识别"]
---

# 刚刚，DeepSeek重磅更新，全面向Work Agent进化

DeepSeek Harness v0.2.3-alpha.3新增云端语音识别、分段朗读、Office预览、IM闭环与MCP管理。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514106&idx=2&sn=459f34e35effe9320b80f3947cb8205c)

## 内容

PaperAgent 2026-11-30 11:23 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7be13103&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD3IkPFKflicgF2ZOhlvC6ia4lCTAOzWbRsTwsrATNj2sp8am685YK64zXC5mkPfulvNmypbykqth3XmZOTn2bzoJsbeZDUsuiaS4%2F0%3Fwx_fmt%3Djpeg)

刚刚，DeepSeek Harness 在 v0.2.3-alpha.3 里放出重磅更新：从一款**编码工具**摇身一变，成为一款**办公工具**!

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7f449e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDib2o2qFj2HqcOFpySHgDFynrD0ov9j72MbgEn69ib9zaIcWjQN8WInfo1aNiaKVXHHtD9mScqLVZq5n59eblhgIGH0iaiaHI3f39w%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

新增：**云端语音识别、分段语音朗读、Office 桌面原生预览、IM 消息闭环、连接器与 MCP 管理**。

连起来看：模型要走进一个有状态、有工具、有人的工作现场。Work Agents 综述把这类系统定义为 **基础模型 + 运行时 harness + 有状态的工作空间**。

![从对话、原子动作、多步骤、工作流，一路扩展到整个工作空间](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6994c44&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAJHmZT2icW63HSAkd0UiaOtNice5Fv162VzdiaUByC0t2ClrV2pDLJ0gPawAynw66ZUrm8h7VUPricYiaGjoyCDIhbvicNRiaLSj1JfJk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

从对话、原子动作、多步骤、工作流，一路扩展到整个工作空间

## 先让它听得见，也说不累

语音这组常被当成两个小功能，其实两者共用 Provider 注册表和 Host 凭据，构成一条双向链路。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71003e2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwD8sJssEOia7HW6XjoWzk2h1dk8icGW9X2TSzkIcuLWU403z656lakpJp8nic0vkqVm18ibHMxXjZH4Dz4SoXBSDajyUE5IQ5P1d3A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**上行是云端识别**：speechController.transcribe() 交给 ctx.speechToText.resolve()，再以 POST /v1/tools/asr 调用云端。有个很硬的设计，**识别失败绝不回退到其他 Provider**，宁可报错也不让结果来源变得含混。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=64b6e7db&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAumfTicayD3dmQ5MQ8kvlRLYvmZCuHqNiauhYN9CuZcuzia2AIUqbAANiaRWB0ojgcibClVYSWg2C3qaKPOUwfsd1lB2ia0DoPvL3P0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**下行是分段朗读**：Host 把文本切成 ReadingSegment 并控制句末收段，浏览器按低水位逐段请求 TTS，始终拿不到完整文本，**停止朗读即停止计费**。

![感知、规划、执行、验证在闭环里协同，而不是一条直线](https://wechat2rss.bestblogs.dev/img-proxy/?k=004a9d58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDJ15CcV0xcr7YJDod55mkKSbGNRUGHdBOPxy3ibwxEDW4tjiah700DJ9eop7bFh5NXRKvOKgicH1t9iaqejVTOlNTUOJBcWSyngwc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

感知、规划、执行、验证在闭环里协同，而不是一条直线

把这种来回反馈称为能力闭环：**验证不在结尾，而在每一步之间**。识别失败就地暴露、朗读失败可从失败段续播，正是闭环在语音上的形态。

## 文档不用先变成 PDF，才能被看见

多数实现走转换路线：Office 转 PDF，再交给页面渲染。这次 DeepSeek 换了路子。

![三层预览架构，原生帧转发为主，PDF 与表格视图只作回退](https://wechat2rss.bestblogs.dev/img-proxy/?k=0341b8d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAccWogQ6UORxthECBd8iaFocOEiaOibm1d76L2rgviar19hNCurQovgLSrOicNXOxusUOxDZTz1lORlq1yvOicxhfQOR76O7rDTl690%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

三层预览架构，原生帧转发为主，PDF 与表格视图只作回退

officeKit.openDocument() 在 Host 侧打开 LibreOffice Kit 直接渲染，帧经 frameForwarding.channel() 的共享纹理通道进入桌面端 video 轨道。**帧不落盘、不进模型上下文**，只有原生通道失败时才回退 PDF.js 或表格视图。

![模型与 harness 构成智能体本身，其余四者定义它负责的工作](https://wechat2rss.bestblogs.dev/img-proxy/?k=356f91e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDAKz0MHVtFmYM5CaFPRIhpNUXGibViba4mqotEbLx39KAPiaW5ibB95nYVXicdgWic6694kWOks8hObGQAcu4IsicH7iaZqgthNuH7wicE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

模型与 harness 构成智能体本身，其余四者定义它负责的工作

系统视图就很清楚：**新增的不是模型能力，而是工作空间的入口**。文档从外部文件变成了可操作的对象。

## 消息进来，先落库再回执

IM 这组解决的是另一件事：**让会话跨消息活下去**。

入站走 satori/receive，先写入 im\_messages 再 ACK，消息不会因处理中断而丢失。随后 im/message 事件瀑布式展开：session-commands 优先处理斜杠命令，路由插件按需接管，最后由 defaultDispatch 交给共享会话。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7bf8e5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAUpq8cXKtqOjriaFDfxN9lgF1MvagODESeZmWxxxPMJcgSib0SuQVekPO1rYLACPSQyMYCcDnMf5PxCYOEPLhHv6MvC4UMvzkOQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

出站默认不自动发言，agent 显式调用 im\_send 或 im\_reply 才产生消息，并以 operationId 做幂等回执。四个独立持久化域各管各的，互不串味。

![论文 Table 1，工作持久性与开放性如何抬高五项能力的要求](https://wechat2rss.bestblogs.dev/img-proxy/?k=acb54e11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAKZQrTzquyA0craBYuCHa8Q2ASiaHt7jiaqbfvQoTSOiarjCHHyHibDxvyIxcCquAIaS5ST8aBgAev8rsShChfBVqnvkBrThYicIvc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

论文 Table 1，工作持久性与开放性如何抬高五项能力的要求

论文用工作持久性解释这类设计：**交付那一刻不等于责任结束**，状态必须跨越阶段继续存在。先落库、可恢复、能接力，就是把持久性做成了工程约束。

## 连接器其实是一行行可 patch 的配置

连接器标签看起来是个设置页，关键却在它没有自己的存储。

自定义 MCP 服务器被写成 profile 组合中的一行 dsh-mcp-manager/server 配置，经 configEditor 与 pluginManager 写入，凭据只留在凭据服务里，配置中仅保存 ${credential:...} 引用。运行时由 ctx.mcpManager 为每台服务器挂载 dsh-mcp-client。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2f3bcb5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCgzR5vTVjE3gLXFicIl98ZIYuxjJlicusGrhhrUicJYia8SwmmnVhZLXQ5sehUeXD1mp11ibVy1iarric0Jl5YxLnaO3BNwXlibjM95iak%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

好处是细粒度：**每台服务器可单独增删启停，补丁启动失败还能回滚**。harness 变成可编辑、可回滚的工程对象，而不是编译死的运行时。

![模型、harness 与联合更新共同构成优化目标](https://wechat2rss.bestblogs.dev/img-proxy/?k=35207aa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCEeQ7N0TqPlrOTvkmIXCYupkiasYQJ4ulPnS2SroGjDYf2YKNk5QVDk3lEmourSb8icEtc7nNCq5N8Elcav6ChRLjBgjru7fsCE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

模型、harness 与联合更新共同构成优化目标

**优化不能只盯模型权重**，接口、工作流、记忆和技能同样要被当作一等公民来迭代。

## 最后

![执行循环交付工作，改进循环提升能力](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb3344f4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBnrdb5B1qVmgzEf8yssQMYtZNuuibhDfkibzfZtgLLx2Uj3GTEfN8smEA2YFL8SzSyO1MkjMefXdBnV0RLf4JyG6k4Mf3yWID8o%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

执行循环交付工作，改进循环提升能力

Work Agent 的进化，不是模型变得更大，而是**责任边界被清楚画出来，并被可靠执行**。

```
Work Agents: Systems, Capabilities, and Optimization_. arXiv:2610.35845v1, 2026.  
https://github.com/deepseek-ai/deepseek-harness/releases
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9576ff25&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514106%26idx%3D2%26sn%3D459f34e35effe9320b80f3947cb8205c)
