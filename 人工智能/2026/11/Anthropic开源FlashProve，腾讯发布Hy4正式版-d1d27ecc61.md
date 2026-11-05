---
title: "Anthropic开源FlashProve，腾讯发布Hy4正式版"
source: "机器之心SOTA模型"
category: "人工智能"
score: 76
published: "2026-11-05T00:04:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504034&idx=1&sn=cfe5b1e1d2aecd3855d845a51acc3123"
tags: ["FlashProve", "零知识证明", "混元Hy4"]
---

# Anthropic开源FlashProve，腾讯发布Hy4正式版

Anthropic开源用零知识证明核验回答来源的FlashProve；同日腾讯Hy4正式版加入视觉理解与百万上下文。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504034&idx=1&sn=cfe5b1e1d2aecd3855d845a51acc3123)

## 内容

机器之心SOTA 2026-11-05 00:04 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bad97e28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFbOIZbKvuicc4VicPwn78rTK3mpybq5Txj0f04MdrQO37JyntiaLCSzyrSOe5RPngkYiabDBLQNzRuqwRlWA83iaicybS7tNsgA89HXg%2F0%3Fwx_fmt%3Djpeg)

腾讯 Hy4 正式版加入视觉理解，Anthropic 开源推理来源验证工具 FlashProve；另收录 P-H3-Image、nanoMuse、ReSFlow 与 Transformers MIC。

> 11 月 4 日，今天值得关注的项目覆盖推理验证、视觉 Agent、图像生成与模型测试：腾讯 Hy4 正式版加入视觉理解，PrunaAI 开放八步图像生成与编辑模型，Anthropic 则探索用零知识证明核验回答是否来自约定模型。

**🔐 推理来源验证**

**★ FlashProve**

用零知识证明验证回答来自预先承诺的模型，同时保护模型权重。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8d23649&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYOhI5JBVQxmsWAvfjuBW6NGaQGibLriagG4wjEDyK05Nf5Ys4XqBibGuicKjuxrAzJT4SJaCjHd73gAxJSzFWlXfH1v3ZiaoANv62A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Anthropic 于 11 月 2 日发布 FlashProve，探索如何让模型服务提供可核验的推理来源。它利用**零知识证明**，证明一次回答由预先承诺的模型计算得到，而不向验证方泄露模型权重。这为需要核对服务端实际使用哪个模型的场景提供了研究路径。

项目公开了代码、Lean 证明与文档，采用 Apache 2.0 许可证。需要分清验证对象：它**不证明回答内容正确**，也不是推理加速工具。官方将其定位为不持续维护的研究原型，更适合研究者检查证明方法与实现，而非直接作为生产服务部署。

项目地址：<https://github.com/anthropics/FlashProve>

研究介绍：<https://www.anthropic.com/research/provable-inference>

**🤖 视觉与跨端 Agent**

**★ 腾讯 Hy4 正式版**

结合视觉理解、百万级上下文与工具调用，处理包含图像的 Agent 长任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88f81f87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaPeuqbPdsMX2kqQoIsOicdiaiaNj1orZ4C1gaYSAFJAw6icTyBNOpssQB0Mib9l35se41UUrlQ1aws4BGj9fekWkLxjFg3PjIibFB0Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

腾讯于 11 月 4 日发布 Hy4 正式版，首次加入视觉理解，并强化 Agent 长任务能力。模型支持**100 万 token 上下文**，可接收文本与图像并输出文本，让开发者在同一任务中组织文字资料、图片信息和较长的交互过程。

Hy4 支持工具调用与结构化输出，适合需要读取图片、调用外部工具并持续执行的工作流。开发者目前可通过腾讯云提供、在 OpenRouter 上架的 API 按量调用；本文按 API 开放介绍，正式版权重的公开下载状态尚待确认。

**上手门槛**

**开发接入**：🟢 低｜标准 API 调用｜按量收费

API 入口：<https://openrouter.ai/tencent/hy4>

**★ nanoMuse**

连接手机、电脑与浏览器，让个人 Agent 结合记忆执行跨设备操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=39ca5b2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFawWCTbNjMQKb4IJ0PfoUk7cnoGicfZeKmiamF7b0KbBPFx6K9iaTEeINmGjaugibsSb2zKzbXcSse9r88k3lRYUCTZlsnrFicpSoV0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

nanoMuse 由浙江大学 Guangyi Liu、Yong Liu、Jiangning Zhang 开发，结合记忆、屏幕操作与同账号多端使用，让个人 Agent 在手机、电脑和浏览器之间开展任务。项目首发于 9 月 25 日，当前 1.0.9 版本发布于 10 月 29 日。

新版本加入任务 token、费用与时间预算，以及全库记忆检索，帮助用户约束任务消耗并找回已有信息。代码采用 GPL-3.0-or-later 许可，支持自选模型服务和自托管中继。网页入口是**模拟手机演示**；实际跨端使用需下载客户端，不能把演示页视为完整远程手机控制服务。

**上手门槛**

**在线使用**：🟢 低｜普通登录｜体验模拟手机演示

**自行部署**：🟢 较低｜官方 Docker 中继｜可接自选模型服务

在线演示：<https://demo.nanomuse.dev>

客户端下载：<https://nanomuse.cn/dl>

项目地址：<https://github.com/nano-muse/nanoMuse>

更新说明：<https://github.com/nano-muse/nanoMuse/releases/tag/v1.0.9>

**🎨 图像生成与编辑**

**★ P-H3-Image**

基于 MiniMax H3，以八步生成或编辑图像，支持最高 8MP 与八张参考图。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=caf70378&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZt90VW9ia9h4Wlb7l6zpUf6rMXr4l2rdC7Sia0ekjfYo15u1EXfRYbnuwn8JxYPQFODoWtWB3uCNsYAsOIvolrag9JJ499oHnpg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PrunaAI 于 11 月 3 日公布 P-H3-Image，基于 MiniMax H3 提供图像生成与编辑能力。项目方公布的能力包括八步生成、最高 8MP 图像和最多八张参考图，既可从文字生成画面，也可在参考图约束下进行编辑。权重和 ComfyUI 量化版本均有公开入口。

部署资源须按版本区分：ComfyUI 量化路径约需**21GB 显存**，并需要组合相关组件；默认 BF16 配置加上提示扩写约需 101GB 显存，不能把前者作为完整版配置。模型采用自定义 MiniMax H3 社区许可，包含地区限制，公开权重不等于无条件商用。

**上手门槛**

**自行部署**：🟡 中｜ComfyUI 量化版本约需 21GB 显存｜需组合相关组件

模型权重：<https://huggingface.co/PrunaAI/P-H3-Image>

量化模型：<https://huggingface.co/PrunaAI/P-H3-Image-Comfy>

发布说明：<https://www.pruna.ai/blog/oss-p-h3-image-launch>

**🧪 离散生成研究**

**★ ReSFlow**

将类别概率映射到球面，通过流学习与路径校直研究一步离散状态生成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88beae67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZJj7GNclYQyn4ZjsEPcgj1icfqbU8khLBDlVIgqdpC4zy7oNAcibPPYHa7mMwTccLBWlQxddTZZiaoNsPnWURbaib0OcIZjDZ7wh8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

ReSFlow 研究如何用连续的球面流处理离散数据：先把类别概率映射到球面，再学习流，并通过 reflow 校直生成路径。其一步生成包含一次向量场评估和一次球面更新，最终得到离散状态；这里的一步描述的是该研究方法的生成过程。

仓库包含二值 MNIST、字符级 Text8 和启动子设计相关代码，可用于查看不同离散对象上的实验实现。它**不是通用语言模型的一步推理产品**，目前也没有已确认的预训练权重入口。仓库采用 MIT 许可，但涉及的第三方 Sei 另有学术研究限制，复用相关实验时需要分别检查授权范围。

**上手门槛**

项目地址：<https://github.com/xiaohuanjia/ReSFlow>

**📱 手机端模型推理**

**★ LuxiInfer**

在兼容的安卓手机上离线运行 35B MoE 与 2B Dense 模型，支持文本对话和图文理解。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca7ca29f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZva8DZUnvicOnE9k6PXVYQIL8R6kqVUYTeoyiaEFOLSaFNm4IvdjsSWfrkqo2LfS9c7FXYibPXo2NWjb8xG0icL6uZu8VkNUhx2zo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

陆兮科技发布 LuxiInfer Android v1.0.0，用户可在应用内下载配套模型并在手机本地运行。目前支持 LuxiLLM-1.7B、Qwen3.5-0.8B、Qwen3.5-2B 和 Qwen3.6-35B-A3B，当前应用适配范围为搭载 Snapdragon 8 Elite Gen 5 的安卓设备。

项目通过低比特量化、专家按需加载和动态缓存降低资源占用。官方报告，35B MoE 在 16GiB 内存手机上运行时峰值内存约 **5GiB**，配套模型包约占 10.9GB 存储；在输入、输出各 1024 token 的纯文本测试中，生成速度为 14.179 token/s。2B Dense 在该芯片的 4K 上下文测试中生成速度为 50.95 token/s。以上均为项目方测试结果。

模型下载后可离线使用。当前官方仓库提供应用下载与技术说明，**尚未公开推理引擎源码及其开源许可证**，因此应区分可下载体验与源码开源。

**上手门槛**

**自行部署**：🔴 高｜需 Snapdragon 8 Elite Gen 5 安卓设备｜应用内下载配套模型后离线运行｜35B 模型包约占 10.9GB 存储

安卓下载：<https://github.com/LuxiTech/LuxiInfer/releases/download/v1.0.0/LuxiInfer-20261102-v1.0.0.apk>

使用说明：<https://github.com/LuxiTech/LuxiInfer>

**🛠️ 模型集成测试**

**★ Transformers MIC**

以缩小模型、可执行用例和人工审核基线，在 CPU 上检测模型集成回归。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e6d261a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFY5cHfxvv5OiaXUW0YqxyTBd0GGsZDuCy2JlW116iciaQLJm27mZtUDMHJgT9EhQaHB8NbojOgQfAMicsYon0atFbegTvqwGfO2qlk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Hugging Face 于 11 月 3 日介绍 Transformers MIC，为模型集成提供更轻量的回归测试方案。它缩小模型规模，同时保留关键层，再配合可执行测试用例与经过人工审核的基线，在 CPU 上检查代码修改是否改变预期行为，让日常集成验证更容易运行。

代码采用 Apache 2.0 许可，提供 tmic 命令行工具，生成测试草稿时需要调用模型，并产生相应费用；草稿仍需人工审核，不能直接当作可靠基线。MIC 更适合作为开发过程中的回归检查环节，**不能替代完整模型测试**。涉及完整规模模型的行为与效果，仍需另行验证。

**上手门槛**

**开发接入**：🟡 中｜需为模型建立测试用例并人工审核基线｜生成草稿涉及模型调用费用

项目地址：<https://github.com/huggingface/transformers-mic>

方案介绍：<https://huggingface.co/blog/transformers-mic>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=893e01e2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504034%26idx%3D1%26sn%3Dcfe5b1e1d2aecd3855d845a51acc3123)
