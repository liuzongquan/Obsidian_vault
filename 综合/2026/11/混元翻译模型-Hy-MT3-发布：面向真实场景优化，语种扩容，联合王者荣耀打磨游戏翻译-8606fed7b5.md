---
title: "混元翻译模型 Hy MT3 发布：面向真实场景优化，语种扩容，联合王者荣耀打磨游戏翻译"
source: "腾讯混元"
category: "综合"
score: 86
published: "2026-11-24T16:44:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499070&idx=1&sn=7788bc7d2ecb56b16dbb4711a1cfda45"
tags: ["Hy MT3", "102语种", "30B-A3B开源"]
---

# 混元翻译模型 Hy MT3 发布：面向真实场景优化，语种扩容，联合王者荣耀打磨游戏翻译

腾讯混元发布并开源第三代翻译模型Hy MT3，支持语种从38扩至102种，真实场景误译降43%、漏译增译降74%，含1.8B/7B/30B-A3B三档。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwODU2OTQyNQ==&mid=2247499070&idx=1&sn=7788bc7d2ecb56b16dbb4711a1cfda45)

## 内容

腾讯混元 2026-11-24 16:44 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f535d0a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F7avdgR0YVzK6AQo7tBIgXvJQBkbfxKd37lA7Qgiacr5r9gNYsaCvpgHPcGiamu5XbrpzMFE7cfQXn4lVrkqFTCVtlHKaeThBCaufrEUS0rCns%2F0%3Fwx_fmt%3Djpeg)

开源

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab618814&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzIBojAlZcAibSJFfzj0UNCMKcqpshgBtFvPoR4aOCiaonmBAPzuEFaULcbQ3iaJj1WHGoQ6q08H0C0eo2nE2lBNfCrbeB3X9LF2zI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

今天，我们发布并开源第三代翻译模型 Hy MT3。相比前代模型Hy MT2，翻译结果更准确、更完整、更遵循用户指令：在真实场景数据上，误译样本比例降低 43%，漏译 / 增译比例降低 74%，指令遵循类错误降低 40%；同时支持语种从 38 种扩充到 102 种。

Hy MT3 包含 1.8B、7B 和 30B-A3B（MoE）三个尺寸，广泛适用于端侧例如 PC、手机、智能设备等各类场景。目前 Hy MT3 模型已在腾讯 Hy 翻译 APP 和小程序上线，开源模型支持自行下载部署。

**翻译质量全面提升，四类关键错误显著下降**

根据 Hy MT2 开源后使用者的反馈优化模型效果，在真实场景数据上，Hy MT3 相比 Hy MT2 在误译、漏译 / 增译、指令遵循、术语四类错误上均显著下降。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=248d4431&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzIOKgMA5Dsf3tjNzOevs0XOChwWbtlX6PxicUtDYha2XdDc3FKAJRd3vlIEydSjq7qSDXqHAdfUfYrbZdpOLejVSgYPD0LYQt6E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图注：Hy MT3-30B-A3B 相比 Hy MT2-30B-A3B，在误译、漏译/增译、指令遵循、术语四类错误上的样本占比均有明显下降。

在指令遵循能力上，Hy MT3 能更准确地遵循用户的翻译要求，包括只输出译文、保留原文格式与换行、保留专有名词与 HTML 标签等。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28df9e55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzLWLmOf5VhqrHIRcr9m3PVbRuT9Qaa4GmRHOffuYwJj5NXUzXBzC1z3F6ib8OiadeeG7wdhAIjNQTZJho8ibicLzM2ktQHakwNIfF4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图注：Hy MT3 在口语化表达、学术引用、正式书面语、选择题、含 HTML 标签文本等指令遵循场景下的译文对比示例。

**仅激活 3B 参数，快思考模式综合效果领先**

效果方面，Hy MT3 紧跟前沿超大尺寸模型。横向测评数据显示，在所有快思考模式的模型中，Hy MT3-30B-A3B 取得最佳综合效果，超过 Qwen3.8-Max、Kimi-K3.1-Pro、DeepSeek-V4.1-Flash 等旗舰模型，接近 GPT-6.1-Sol、Gemini-4-Argon 等同期最强的闭源思考模型，并超过了推理计算量是自身 30 倍以上的模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b41ceb3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzJl4MQziaz7ia9dcIAWuRKxPzoSP3Lg8cK8c8XjpxkfaG9xUWXEzc10qzml87FkzS2w1nic4Z5rJSkTw0JynCCibvC1bubk3KniaP8I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图注：FLORES-200 & WMT26 & Mandrarin <=> Minority 为覆盖 102 个语种的通用翻译测试集，WildMTBench-202611 为工业界最新真实场景测试集，IFMTBench 为翻译指令遵循测试集；纵坐标为 TransRubric 自动评估得分，越高越好。Hy MT3-30B-A3B 在通用翻译、真实场景翻译、指令遵循等能力上均超过所有模型在快思考模式下的水平，接近 GPT-6.1-Sol 等同期最强闭源思考模型。

在效率上，Hy MT3 系列以极高的效率达到领先效果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0865631f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzJzjksn6Lh4Aq4bMI2liclrDDZ8HvrTYB51otqH0QMiavwuwekg6CRxn7JXfTMIOCoS1ZIoFSJZpWpEfPNIibibLbem63JficvULf1A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图注：横坐标为平均每个测试样本的预估计算量，约等于 2×激活参数量×token 数（含思考），越低效率越高；纵坐标为 TransRubric 翻译质量评分，越高越好。Hy MT3-30B-A3B 的效果超过了计算量是自身 30 倍以上的模型。

**深耕两大场景：游戏本地化与图片翻译**

在通用翻译之外，Hy MT3 针对两个场景做了重点优化。

游戏本地化对输出格式和术语有严格要求，例如占位符和富文本标签必须原样保留，游戏术语必须翻译一致，任何脱靶输出都可能直接导致游戏客户端出错。腾讯混元携手王者荣耀团队，以优质的游戏垂类数据与专业评测体系，按文本长度、富文本、占位符等本地化特征分层采样，并纳入游戏中术语密度高的长文本，全面检验模型对游戏语境、专业术语和复杂文本结构的处理能力，全面提升游戏翻译质量。

测评结果显示，Hy MT3-30B-A3B 的核心指标全面优于 Gemini 3.1 Pro 等强闭源模型；配合开源工具链，可无缝接入游戏研发流程，实现高质量、低成本的游戏本地化。

王者荣耀团队还开源了一套游戏翻译工具链（<https://github.com/Tencent/TiMiHOKGameTranslator）>，适配多翻译平台、多文件格式、可插拔流程及多种代码管理方式，可将 Hy MT3-30B-A3B 无缝嵌入游戏研发链路，打通从翻译到工程落地的上下游环节。接入后无需额外人工投入，为游戏行业本地化提供了可复用的标杆方案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d101548&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F7avdgR0YVzLltudewQ67yiarXIWJ2JNtWJicdxMicony3KkiaI3m6F1KHl2rZbRAkPdibdGSNxFSvEuumSia1v6iaKsxG5SvYtn9DIa4H2VHia3geJg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图片翻译方面，Hy MT3 提升了上下文理解与纠错能力，更好地适应 OCR 识别错误，效果达到同尺寸模型最强。

**开源 TransRubric 评估方案**

随着本次模型发布，混元翻译团队也开源了基于评分细则（rubric）的翻译自动评估方案 TransRubric。它在 WMT26 翻译评估赛道测试集上的效果超过其他评估方案，相对人工评估的稳定性也更高。

**上线与开源渠道**

Hy MT3 已在混元官网、腾讯Hy翻译小程序和 APP 上线，海外用户同样可用。

腾讯Hy翻译浏览器插件已上线 Chrome 与 Edge，侧边栏一键直达网页、文档、图片翻译，支持智能划词与 AI 答疑；也是目前唯一支持一键安装本地模型的插件，自动适配 NPU/GPU/CPU，数据不出设备、离线可用，并联合 AMD 基于 FastFlowLM 在 XDNA2 NPU 上实现本地翻译加速，AMD Ryzen AI 300/400/Max 系列 AI PC 用户可以直接使用。

Hy MT 自发布以来，已接入哔哩哔哩直播弹幕翻译和沉浸式翻译等头部产品，并上线 OpenRouter、硅基流动等 API 平台。此外，微软 ONNX Runtime、NVIDIA NeMo、阿里 MNN、LLaMA-Factory 等主流框架已将 Hy MT 合并了官方支持代码。

在开发者社区，Hy MT 也受到认可：GitHub 上有 100 多个个人仓库接入 Hy MT，覆盖实时同传、端侧离线翻译、视频字幕、游戏小说翻译等场景，代表项目有 pyVideoTrans、AiNiee、PlayTranslate 等。

不久前在深圳举办的亚太经合组织第三十三次领导人非正式会议（APEC ）期间，腾讯 Hy 翻译累计服务近 10 万人，累计翻译次数超过 350 万次。

现在，Hy MT3 模型权重与代码同步开源，欢迎开发者与研究者获取体验：

* Hugging Face：<https://huggingface.co/collections/tencent/hy-mt3>
* ModelScope：<https://www.modelscope.cn/collections/Tencent-Hunyuan/Hy-MT3>
* GitHub：<https://github.com/Tencent-Hunyuan/Hy-MT3>
* AngelSlim：<https://github.com/tencent/AngelSlim>

## 附：Hy MT3 支持的语种（共 102 种）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8897f0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F7avdgR0YVzLtVYmoSouhVjBJ9ftvLtdica7PrpvHKIM4e33vFgEI14OIZ0TQ7cEhyEuic8AbCElibpgQ46AJqhIZ9vSpFe1fZWeUXibLiaD5tZp8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c3de85c6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwODU2OTQyNQ%3D%3D%26mid%3D2247499070%26idx%3D1%26sn%3D7788bc7d2ecb56b16dbb4711a1cfda45)
