---
title: "词元星火发布Spark-X2.6-4B编程模型，Anthropic推出Claude Duet主动Agent"
source: "机器之心SOTA模型"
category: "人工智能"
score: 82
published: "2026-10-22T17:53:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503926&idx=1&sn=b2ba8ba2451ff30a6a5e636d3f0680a7"
tags: ["Spark-X2.6-4B", "Claude Duet", "Recursive Flint"]
---

# 词元星火发布Spark-X2.6-4B编程模型，Anthropic推出Claude Duet主动Agent

词元星火开源4B编程推理模型Spark-X2.6-4B，Anthropic推出主动式Agent Claude Duet，另有多款模型开放权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyMzcwMDIyMQ==&mid=2247503926&idx=1&sn=b2ba8ba2451ff30a6a5e636d3f0680a7)

## 内容

原创 每日发现最新 2026-10-22 17:53 中国香港

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c46b1923&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUibyxhuYSuFZ9acxlSRuThoah5r0tLYd9yI2ibsnFDvnbDIHWKMLSXxuzLliblMLPQYavacAn9jgDBdpPL65SBica6YEmwKDbdTn4r4Cm6IWSMw%2F0%3Fwx_fmt%3Djpeg)

编程与推理模型Spark-X2.6-4B，文本推理与编程模型Recursive Flint，主动Agent Claude Duet，端侧语音合成模型Gradium Phonon，机器人控制模型Phoenix-MWA，策略研究评测基准Einsia AI Quant-Arena。

> 10 月 22 日，今天值得关注的项目覆盖编程推理、主动 Agent、端侧语音、机器人控制与量化研究评测：Spark-X2.6 和 Recursive Flint 开放模型权重，Claude Duet 探索持续执行任务的助手，Phonon 将流式语音合成带到离线设备。

**💻 编程与推理**

**★ Spark-X2.6-4B**

用 4B 参数模型处理编程 Agent、长上下文和多语言推理任务，支持三档思考强度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89584f43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFZOIvcJq10IfGShapWErbdsibUYJibM6OXUqIIC5Hz3k4d9qGib6ibVj3QrXXiagsbXtmuVic0WlwcnlHD45p3Lvcb9yrs2iaGxBYwQmc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

10 月 21 日发布的 Spark-X2.6-4B 延续 X2.5 的模型结构，将本次升级重点放在**后训练强化**上。模型面向编程 Agent、长上下文处理和多语言推理，让小参数模型承担更复杂的代码与推理任务。

它提供 **none、low、high 三档思考模式**，可按任务需要选择思考强度。对于同时包含简单响应和复杂推理的应用，这种设置提供了明确的行为调节入口。模型权重采用 Apache 2.0 许可证开放，并支持通过 llama.cpp 量化运行，方便开发者在本地尝试与集成。

**上手门槛**

**自行部署**：🟢 低｜4B 模型｜支持 llama.cpp 量化运行

项目地址：<https://github.com/XHToken/Spark-X2.6>

模型权重：<https://huggingface.co/XHToken/Spark-X2.6-4B>

**★ Recursive Flint**

结合 262K 上下文与稀疏激活，处理文本推理、工具调用及代码修复和测试。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9efdebe2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYAArayow60qviaeRyv21s4EAGsEgicoL2cNfCibv2gF1CLKXUB9M31JD7ibfQdLQBwCxbzzgOSNu9B9K7XH2AG6ewS1xAJhicn0Ffg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Recursive 于 10 月 21 日发布 Flint，面向文本推理、工具调用和编程任务，可用于修复代码问题与测试。模型总参数为 **39.8B，每次约激活 2.5B 参数**，激活量包含输出头；支持 262K 上下文，为处理较长任务材料提供空间。

Flint 权重采用 Apache 2.0 许可证，并提供适用于 NVIDIA 和 Apple Silicon 的量化版本。Ollama 版本的权重体积约为 23GB，但**文件大小不等于运行所需总内存**：本地部署仍要容纳模型及运行开销，使用较长上下文也会增加内存占用，不能仅按激活参数量估算设备需求。

**上手门槛**

**自行部署**：🟡 中｜约 40B 总参数｜提供量化版本｜长上下文增加内存开销

发布介绍：<https://recursive.com/updates/introducing-recursive-flint>

模型权重：<https://huggingface.co/RecursiveSI/flint>

**🤝 主动 Agent**

**★ Claude Duet**

连接应用生成晨报、持续关注事项，并在用户离开后继续执行任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0a7183b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFb3SccnT2RiadIicLT2iaZp2L7gsg4zBySVh0jQmQjsXA4jjF9EYlDnYROyX3AxO0KRC03ItticgfHrJwN02z5E8eibyp0pt8Y7Lkzs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Claude Duet 于 10 月 21 日在美国推出研究预览，围绕 Opus 5.5 构建主动 Agent。它可以连接应用，整理晨报、持续关注用户交代的事项，并在用户离开后继续执行任务，让助手从即时问答延伸到持续跟进工作。

对于发送内容等代表用户采取的动作，Duet 会先请求确认。产品覆盖 iOS、Android 和 claude.ai，但目前**仅向美国 Pro、Max 用户通过候补名单发出邀请**，尚未全面开放。使用量与订阅共享额度，因此研究预览的准入范围和额度安排仍是尝试前需要了解的条件。

发布介绍：<https://claude.com/resources/articles/claude-duet>

官方网站：<https://claude.com/product/claude-duet>

**🔊 端侧语音合成**

**★ Gradium Phonon**

在手机、浏览器和笔记本上用 CPU 离线流式合成语音，英语模型仅 31M 参数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f705d10e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFbPH6OP6nZGNS8hGQoBasb3mE6IQqjgU5ibial7Qqau6XqrO2NKhnDTCQFRtd5AIE2W7bcL7qXBCwFv5JcN2wubMrhvazAWRYq6g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Gradium 于 10 月 21 日发布 Phonon，将流式文本转语音带到端侧设备。英语模型为 **31M 参数**，不含音频 tokenizer，输出 24kHz 音频；支持在手机、浏览器和笔记本上使用 CPU 离线运行。项目提供 Python、JavaScript 等接口，可供开发者接入本地语音合成应用。

各版本的许可证并不相同：31M 英语模型权重采用 **Apache 2.0**；40M 系列的英语、法语、德语、西班牙语、葡萄牙语单语言模型及五语言模型均采用 **CC BY-NC 4.0 非商业许可证**。当前公开系列不包含中文，开发者选择商用版本时需区分具体型号。

**上手门槛**

**开发接入**：🟢 较低｜提供 Python 和 JS 等接口｜可离线合成

**自行部署**：🟢 低｜支持 CPU 运行｜31M 英语模型开放权重

发布介绍：<https://gradium.ai/blog/gradium-releases-phonon>

英语模型权重：<https://huggingface.co/gradium/phonon-31m-en>

**🤖 机器人控制**

**★ Phoenix-MWA（无界动力 MWA™-Phoenix）**

联合预测未来视觉状态与动作，用语言和观测驱动机器人操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6148ce93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFZcpzibQ2AmmeJ3dbhS6CcsaFNFXEN33zU0wQLK2WslqsZy4Qs0zhtGh0q3dDII9P0qgUPQ0PcpibOVmKBzEoIc17MrLERx9KuGk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Phoenix-MWA 是机器人世界—动作模型，通过**几何与时间双教师蒸馏**及紧凑潜空间，联合预测未来视觉状态和动作。Phoenix-ILA 结合位置、力与触觉处理精细接触，PhysCanvas 则预测视觉、触觉信息，为策略强化学习提供支持。

代码主分支已提供预训练部分，官方模型集合也已上传编码器及 LIBERO、RoboCasa、RoboTwin 评测权重，为查看模型结构和评测方案提供了入口。

开放范围仍在推进：**完整数据处理、编码器训练和 RTC 实机部署尚在分批开放**。现有代码与评测权重可用于了解模型，但还不能视为完整实机训练、部署链路均已开放。

项目地址：<https://github.com/Anyverse-Dynamics/Phoenix-MWA>

项目介绍：<https://openphoenix-team.github.io/Phoenix-pages/>

模型权重集合：<https://huggingface.co/collections/OpenPhoenix/phoenix-mwa>

**🧪 策略研究评测**

**★ Einsia AI Quant-Arena**

让模型在有限反馈下研究交易策略，再通过封存数据检验样本外表现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2bdf86c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFaGBaBIDXHDic8xCnlEzOIiaYkZiaSCu9cAlZObI9Cfj4S0JKNCC9DzjeOibgIlNm4x0CFaL5jExPFARWTlpku5R54k1qgIknoDdQk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Einsia AI 于 10 月 21 日发布 Quant-Arena，评估大模型从研究到提交交易策略的完整流程。模型利用 2022—2023 年数据和有限反馈开展研究，随后**提交一个固定策略**，在封存的 2024 年窗口中接受一次现金账户评估，用于比较迭代研究与单次策略生成。

官方结果显示，在封存的 2024 年测试中，9 个参测通用模型各自的最佳策略均未跑赢等权市场基准：基准收益为 17.1%，模型最高收益为 10.7%，其中 5 个模型亏损。评测还比较迭代研究与单次生成，帮助分析反馈是否改善策略，以及研究窗口内的表现能否延续到样本外。

评测介绍：<https://lab.einsia.ai/quant-arena/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c028879&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FUibyxhuYSuFYt0TTs9JRT4IWxcupdR1KlLayfiaslScrBpLvsGWn6aAH1alrFUCWE8R2LVqniaOIh5gXWOSB9Yicd0s0OXvDeDnyBy6FJRe25us%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9071695b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUibyxhuYSuFYfhjUBbfs46mZKqV37hXvGOIKVcFgf629xEK2Ym5XohMdG2SNLO0LwTmQjzK1QGOTu6xNicY9Aia7HQLEqyAjnUjU1PFXwW4ufo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73250edd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FGU2ibjU7TDky46ibiaDkwPpOl085OGW8JMM572LKqicN8ordMGb1lKKwclv8NbFEOlFRqAojINufXDNiaERbIkUv8EQ%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=598701b5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyMzcwMDIyMQ%3D%3D%26mid%3D2247503926%26idx%3D1%26sn%3Db2ba8ba2451ff30a6a5e636d3f0680a7)
