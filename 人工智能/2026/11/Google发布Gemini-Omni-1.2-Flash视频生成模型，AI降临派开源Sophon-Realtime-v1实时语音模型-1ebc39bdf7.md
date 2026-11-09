---
title: "Google发布Gemini Omni 1.2 Flash视频生成模型，AI降临派开源Sophon-Realtime v1实时语音模型"
source: "机器之心SOTA模型"
category: "人工智能"
score: 78
published: "2026-11-09T18:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504064&idx=1&sn=e45c7ff61ee4f648da492b509637b107"
tags: ["Gemini Omni 1.2", "Sophon-Realtime", "实时语音"]
---

# Google发布Gemini Omni 1.2 Flash视频生成模型，AI降临派开源Sophon-Realtime v1实时语音模型

汇总新模型：Google Gemini Omni 1.2 Flash支持多轮视频编辑，Sophon-Realtime v1开源实时语音模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247504064&idx=1&sn=e45c7ff61ee4f648da492b509637b107)

## 内容

原创 每日发现最新 2026-11-09 18:23 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dcc16b80&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFau4MIhJibhicW4LlLLiaKHoia07VLclsRs44yGmFYUCPibQVptpStbxHFkbmEibQW9vbpW6Y8cd1H7IvxXCP3VFlv2SQEBibcXicnGm3g%2F0%3Fwx_fmt%3Djpeg)

视频生成模型Google Gemini Omni 1.2 Flash，实时语音模型Sophon-Realtime v1，轻量决策模型HAL-X THX-02，价值观对齐模型Nous Research Arete-27B，机器人训练环境Ai2 ToyBlocks，多语言翻译模型PLaMo 3 Translate，3D生成评测基准Einsia Frontier3DBench。

> 11 月 9 日，今天值得关注的项目覆盖视频生成、实时语音、轻量决策、价值观对齐、机器人训练、多语言翻译与 3D 评测：Gemini Omni 1.2 Flash 支持多轮视频编辑，Sophon-Realtime v1 开放实时语音模型，ToyBlocks 串起机器人演示生成与闭环评测。

**🎬 视频生成**

**★ Google Gemini Omni 1.2 Flash**

通过多轮对话生成和编辑原生 15 秒视频，并支持参考内容跟随。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0ee455e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZ3nKtv6GJY9via9fXaL3jdGqqia8bibib7980HdfAPKuHJ26NorfhWTwP3sSwkYlcAtIlyPGOLujQjxgKpLQpJJxibGTzC2gIE7m7o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Google 在 11 月 5 日公布 Gemini Omni 1.2 Flash，将原生 15 秒视频生成、多轮对话编辑和参考跟随整合到同一流程。用户可以围绕已有结果继续提出修改要求，让视频创作从单次生成延伸到连续调整。

模型已通过 API 和 Gemini for business 正式提供，720p 视频价格为每秒 0.07 美元。流程支持先生成 360p 或 720p 草稿，再放大到 1080p 或 4K；**4K 属于后续放大结果**，不应理解为原生输出。模型权重未开放。

**上手门槛**

**开发接入**：🟢 低｜通过 Gemini API 调用｜720p 每秒 0.07 美元

API 文档：<https://aistudio.google.com/docs/omni>

官方介绍：<https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/>

**🎙️ 实时语音**

**★ Sophon-Realtime v1**

持续聆听、理解语气并处理打断，让语音交互包含轮次判断与表达控制。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=02285738&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFY79fBdnDg8o7a4t3bbv9zopT8DF9PzXB6mtFRG34kNVpwZvyQaGZvg5jl5cnkLTiaicWTaVyR64L2IUqX9icXulEHaTia8rWgaZ6A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AI 降临派开放了 Sophon-Realtime v1 的代码与权重，采用 Apache 2.0 许可。系统以 32B 模型作为共享的理解与轮次决策核心，处理持续聆听、用户打断和语气理解，使回应时机成为语音交互的一部分。

项目提供侧重表达控制的 Tag、侧重低延迟的 Flash，以及 E2E 研究预览。项目方报告 Flash 首音延迟为 **0.31 秒**，这一结果不代表所有场景的通用延迟。Tag 和 Flash 需要单张 80GB GPU，E2E 需要两张 80GB GPU。

**上手门槛**

**自行部署**：🔴 高｜Tag、Flash 需单张 80GB GPU｜E2E 研究预览需两张 80GB GPU

模型权重：<https://huggingface.co/adventists-ai/Sophon-Realtime-32B-Tag>

项目地址：<https://github.com/adventists-ai/sophon-realtime>

**🧠 轻量决策**

**★ HAL-X THX-02**

结合选项概率与按需短思考，处理文本、JSON 和最多四张图片的决策输入。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7db6bd18&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFbIr618O4w3Lic6oULJQo0OVZQ0zKGVj86GUud5dJibQ1p8uCaqq6atFPHIo0iaNvr1X0M9kQKOsR5Qr87pyfO9Xibj84TIUBS6aK4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

HAL-X 开源的 THX-02 由 4.5B 决策模型与 60M 思考适配器组成，支持文本、JSON 和最多四张图片输入。它先直接计算候选选项的概率，仅在不确定且需要多步推理时加入短思考，可用于工单分流、内容筛选和 Agent 下一步动作选择。

项目方在 Decision Index 0.3 的 6018 条样本上报告 65.06 分，直接回答为 63.83 分；这是**抽样自测结果**，并非完整或独立榜单。模型采用 Apache 2.0 许可，提供限流免费 API；本地 GPU 部署需单张 24GB 显卡，CPU 仅支持直接回答。

**上手门槛**

**开发接入**：🟢 低｜REST API 限流免费

**自行部署**：🟢 较低｜单张 24GB GPU｜CPU 仅支持直接回答路径

API 文档：<https://api.hal-x.ai/docs/thx-02>

模型权重：<https://huggingface.co/HAL-X-AI/THX-02>

**🧭 价值观对齐**

**★ Nous Research Arete-27B**

公开模型与训练数据，用于研究特定政治敏感话题的回答倾向如何随对齐训练变化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=500835b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYR0mY7lFqr5unfRHcsZVsjChTU6XvIsKFrON2j6DObpsMFiboEiaJkdhmiaJJTvHnYTWQkWEzzjCvtJWibdodg01HMefqIdNcdcKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Nous Research 的 Arete-27B 基于 Qwen3.8-27B 进行监督微调，将特定政治敏感话题上的回答倾向作为价值观对齐研究对象。它的意义在于提供可检查的模型与训练材料，帮助研究者分析训练选择如何影响回答。

模型权重采用 Apache 2.0 许可，团队也公开了训练数据。项目方在自设评测中观察到目标回答倾向发生变化，所测通用能力没有显著退化；这些结果仍需在其他任务和评测协议下验证。它更适合作为研究模型价值观对齐的材料，而不是通用能力升级版本。

**上手门槛**

**自行部署**：🔴 高｜原始 BF16 权重规模为 27B｜需高显存设备或选择兼容量化版本

模型地址：<https://huggingface.co/NousResearch/Arete-27B>

**🤖 机器人训练**

**★ Ai2 ToyBlocks**

在机械臂积木环境中生成演示数据、训练策略，并通过闭环评测定位任务失败环节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=edd1c7bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZYjxBegM6KHyCTFkwzevMpTN23bEYbfQjXDvIbcLVcg6HRcxSB6iceYicibicFLmkh3sahAogKIYnr4ZE2A4VNLnCKIT5TK45pTmo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Ai2 的 ToyBlocks 基于 Isaac Sim 与 Isaac Lab 构建受控的机械臂积木环境，可自动生成 LeRobot 格式演示数据，用于训练 VLA 与 ManiFlow 策略。项目同时提供数据和模型，串起从示范生成到策略测试的流程。

闭环评测允许替换**高层规划或低层动作组件**，便于分辨失败来自任务分解还是动作执行。官方提供单 GPU 生成小规模数据的方式，但未给出统一最低显存。主体代码采用 Apache 2.0 许可，附属子模块和资源仍需分别查看许可。

**上手门槛**

**自行部署**：🔴 高｜需要 GPU 仿真环境及策略组件｜官方提供单 GPU 生成小规模数据的方式

使用文档：<https://allenai.github.io/ToyBlocks/docs/user_guide/index.html>

项目地址：<https://github.com/allenai/ToyBlocks>

**🌐 多语言翻译**

**★ PLaMo 3 Translate**

支持 53 种语言翻译，并结合上下文、术语表和日语语体控制调整译文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea690574&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFY8UHmoypfJ7NPKaLswSPIZjKf2ufuU2hX2QCq0a9n2EeXvicXGM0iaPicjZEn40oZjaZrEvXYb6414fyRfVHVBBvQWUmyemnppdc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Preferred Networks 在 11 月 5 日介绍 PLaMo 3 Translate 权重开放，提供 0.8B、2B、8B 和 31B 四种规模，覆盖 53 种语言。模型支持上下文、术语表和日语语体控制，便于在翻译过程中维持术语和表达风格的一致性。

已提供 BF16、GGUF 和 MLX 等版本。系列采用自定义社区许可：非商业使用无需登记；商业使用时，使用者或关联企业上一财年收入或营收不超过 10 亿日元，可登记后免费使用，超过则需另签许可协议。

**上手门槛**

**自行部署**：🟢 较低｜选择 0.8B 或 2B 量化版本｜商业使用需按社区许可办理登记或授权

模型权重：<https://huggingface.co/pfnet/plamo-3-translate-0.8b>

官方介绍：<https://www.preferred.jp/en/blog/tech/plamo-3-translate-weight-release>

**🧊 3D 生成评测**

**★ Einsia Frontier3DBench**

通过 145 项任务评估可编辑、可执行的 3D 产物，覆盖外观、结构与行为。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=256d3fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaOibe9Jjg2RsUNSVBYqtCDMqC4zscgVgZMNWCdqSB4wG0PIzueQc3RicCMYZwZ5v9ZEKmQQeWbNRsQTdD2XoH6wKYNlibcfgJP3o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Frontier3DBench 包含九类共 145 项任务：65 项对象和 65 项场景使用 Blender，另有 15 项交互开放世界任务使用 Unreal Engine。它检查生成产物的外观、结构和行为，关注 3D 内容能否继续编辑与实际运行。

项目方比较了 11 组模型与 Agent 执行框架配置：GPT-6.1 Sol 总分为 66.02，GPT-6 Astra 在交互世界部分得分最高。结果显示，生成看似合理的内容比准确还原参考更容易，局部交互也比协调完整活动更成熟。评测软件采用 Apache 2.0，任务素材保留各自许可。

评测仓库：<https://github.com/Einsia/Frontier3D>

评测主页：<https://lab.einsia.ai/frontier3dbench/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f2382c75&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247504064%26idx%3D1%26sn%3De45c7ff61ee4f648da492b509637b107)
