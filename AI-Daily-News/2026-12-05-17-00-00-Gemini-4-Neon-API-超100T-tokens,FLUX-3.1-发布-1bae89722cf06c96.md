<!-- SECTION:rss BEGIN -->
### 1️⃣ [持续跟踪] Gemini 4 Neon API 两周处理100万亿 token，Google 推出即时配额升级

Sundar Pichai 披露 Gemini 4 Neon 上线两周后 API 累计 token 突破 100 万亿，Google AI Ultra 付费订阅较 Gemini 4 发布时增长超过一倍。

* **前情提要**：Gemini 4 Neon 此前发布，并在 Artificial Analysis Coding Agent 指数等编码任务评测中位居前列。
* **最新数据**：Neon 在 API 上的累计处理量达到 100 万亿 token，官方称其速度比此前模型快 50%；Antigravity 日活用户增长超过 60%，Gemini 应用使用量处于历史高位。
* **平台配套**：Gemini API 推出配额层级即时升级，并称缓存优化使多数场景缓存命中率提升 10% 以上；官方计划下周为符合条件的客户提供 10 分钟内完成限流提升。
* **行业含义**：模型发布后的竞争点正在扩展到配额响应、缓存效率与高峰扩容；这些指标直接影响 Agent 与高频 API 用户能否持续放量。
🔗 [Sundar Pichai](https://x.com/sundarpichai/status/2129009868380279120) | [配额即时升级](https://x.com/OfficialLoganK/status/2128985771411673205) | [限流提升计划](https://x.com/OfficialLoganK/status/2128986098135392687)

### 2️⃣ Google Antigravity 大版本更新：远程 Agent 支持浏览器、定时任务与 /swarm

Antigravity 发布面向周末的大版本更新，将远程 Agent 的能力推进到接近本地 Agent，并加入多 Agent 并行协作入口 `/swarm`。

* **功能清单**：新增终端、Git 集成、仓库/项目级 setup 脚本、80 多个插件、自带凭证、浏览器使用、自定义 skills 上传、定时自动化与 `/swarm`。
* **并行协作**：`/swarm` 可在共享面板上启动一组并行云 Agent，把编码、测试和验证拆分到隔离 worker；远程 Agent 同时获得浏览器使用和定时操作能力。
* **区域扩展**：Antigravity 现已支持香港和澳门地区使用。
* **行业含义**：Agent IDE 从单会话辅助转向“共享面板 + 并行云 worker + 定时任务”的编排形态；平台需要同时处理权限、环境隔离与任务回收。
🔗 [Antigravity 更新清单](https://x.com/antigravity/status/2129018695574077667) | [/swarm](https://x.com/antigravity/status/2129019022134140932) | [Varun Mohan](https://x.com/_mohansolo/status/2129020812846125450) | [港澳支持](https://x.com/rodydavis/status/2128936957392920959)

### 3️⃣ Black Forest Labs 发布 FLUX 3.1 Image：3 秒生成/编辑，支持 10 张参考图

Black Forest Labs 推出 FLUX 3.1 Image，官方称其为“最快的前沿图像模型”，可在约 3 秒内完成图像生成或编辑。

* **能力定位**：官方称其质量优于 Nano Banana 2.1，重点提升多参考图一致性与像素级精确编辑，并允许授权权重后按数据、IP、产品或视觉风格定制。
* **OpenRouter 接入**：上线 OpenRouter 后支持文生图、编辑与最多 10 张参考图组合，分辨率覆盖 1K 至 4K，可用 `quality` 参数切换快速/质量模式。
* **定价**：1K 图像快速版每张 0.0075 美元、质量版 0.015 美元；OpenRouter 目前提供限时 5 折至 12 月 17 日。
* **行业含义**：图像模型竞争继续压向秒级响应与多参考一致性；生成与编辑合并到同一低延迟模型后，设计、广告与电商素材工作流会优先受影响。
🔗 [BFL 发布](https://x.com/bfl_ai/status/2128552176729694556) | [OpenRouter 上线](https://x.com/OpenRouter/status/2128973830400233791) | [定价](https://x.com/OpenRouter/status/2128973842202959910)

### 4️⃣ 斯坦福开源 Atlantic-CC：17.1 万亿 token，同网页池保留量为 DCLM 的 13.5 倍

斯坦福 NLP 团队开源 Atlantic-CC，一份从 Common Crawl 加工而来的 17.1 万亿 token 预训练语料，核心是用大模型替代廉价启发式规则做网页策展。

* **方法**：GC-LLM 用一份自然语言规范让模型把原始 HTML 整理成训练文本或整页丢弃；同一网页池上，GC-LLM 得到的训练 token 是 DCLM 的 13.5 倍、Nemotron-CC 的 1.3 倍，bits per byte 最多比两个基线低 12.9%。
* **工程化**：团队把教师系统蒸馏成快速级联 GC-Cascade，总参数约 9400 万，与 LLM 过滤器在 94.6% 的去留决策上一致，吞吐量约提升 921 倍。
* **数据规模**：处理 2013 至 2026 年共 249 次抓取，从约 3270 亿 HTML 页面中留下 612 亿篇，去重后剩 99.5 亿篇，最终得到 17.1 万亿 token，完整数据约 23TB。
* **行业含义**：网页数据策展正在从语言识别、重复率等规则过滤，转向可规范化的模型判断；公式、代码块与版式信息在模型策展下更容易被保留。
🔗 [Atlantic-CC](https://atlantic-cc.org) | [Michael Ryan](https://x.com/michaelryan207/status/2128902066462740623) | [技术解读](https://x.com/shao__meng/status/2129004287368065348)

### 5️⃣ 斯坦福提出 TRIP：把强化学习融入预训练，8B 模型数据效率提升至 3 倍

斯坦福 AI Lab 介绍 TRIP，一种将强化学习与预训练结合、让模型在困难 next-token 预测上“推理”的预训练算法。

* **核心结果**：相比调优后的持续预训练，TRIP 在 4B 参数模型上数据效率提升 2.3 倍，在 8B 模型上提升 3 倍。
* **问题背景**：LLM 预训练面临数据墙，团队希望让模型从有限文本中学到更多，而不是只靠扩大 token 规模。
* **方法定位**：TRIP 不是后训练阶段的 RLHF，而是在预训练目标内部引入 RL，让模型对困难 token 预测进行推理与优化。
* **行业含义**：数据受限后，预训练本身开始吸收强化学习与推理机制；下一阶段竞争可能同时看数据质量、训练目标与单位 token 的学习效率。
🔗 [Stanford AI Lab](https://x.com/StanfordAILab/status/2128964493720035650) | [Jack Hsieh](https://x.com/jackellishsieh/status/2128924181932978636)

### 6️⃣ NVIDIA NIM 为 37 个开源模型提供自动调优，输出吞吐最高提升 2 倍

NVIDIA 称 NIM 微服务已为 37 个开源模型提供自动调优、经验证的配置，基准显示同等模型与硬件下输出 token 吞吐最高可达默认引擎设置的 2 倍。

* **调优范围**：配置覆盖模型部署参数与推理引擎设置，目标是在满足延迟指标的同时提升每 GPU 输出吞吐。
* **SGLang 集成**：SGLang 已作为 NVIDIA AI Enterprise 的一部分进入 NIM 认证微服务，提供验证容器、负载调优配置与安全维护；SGLang 负责统一 Radix Cache、Breakable CUDA Graph 与模型支持。
* **第三方测试**：在 Gemma 4 31B NVFP4 的单卡测试中，NIM 通过更合理的默认 KV cache 显存分配，使 8 并发吞吐从 118 tok/s 提升至 154 tok/s，并让 128K token 提示从被拒变为可服务。
* **行业含义**：开源模型企业部署的瓶颈正从“有没有权重”转向“默认推理配置是否足够好”；调优参数与验证容器成为推理平台差异化的一部分。
🔗 [NVIDIA NIM](https://x.com/NVIDIAAI/status/2129009645079695859) | [SGLang 集成](https://x.com/NVIDIAAI/status/2129009648393195797) | [SGLang 官方](https://x.com/sgl_project/status/2121302041675043040)

### 7️⃣ Claude 上线工具搜索：MCP 工具定义 token 可削减 85% 以上

Anthropic 在 Claude 平台推出 tool search tool，开发者可将不常用工具标记为 `defer_loading`，让 Claude 在需要时再检索工具定义。

* **使用方式**：新增 `tool_search_tool_bm25_20251119`（自然语言查询）或正则变体；Claude 初始上下文只加载搜索工具，按名称、描述与参数名检索，API 默认就地展开最多 5 个匹配。
* **成本数据**：官方文档称，典型 5 个 MCP 服务的工具定义会在任何工作开始前消耗约 55k token；工具搜索通常可削减 85% 以上。
* **准确率边界**：工具选择准确率在加载 30 至 50 个工具后开始下降，按需检索同时缓解上下文膨胀与工具选择退化。
* **行业含义**：MCP 工具生态的上下文成本有了按需检索方案；Agent 平台需要在“工具可发现性”和“初始上下文开销”之间做动态权衡。
🔗 [Ado 工具搜索](https://x.com/adocomplete/status/2128985229021065545) | [官方文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)

### 8️⃣ [持续跟踪] 抖音官方 CLI 功能收缩：47 个命令减至 9 个

抖音官方 CLI 在开放后迅速收缩权限，命令数量从 47 个减至 9 个，移除多项面向 Agent 的写入与互动能力。

* **前情提要**：此前抖音开放官方 CLI，支持扫码登录后投稿、设封面、加话题、查询作品与粉丝数、读取和回复评论，并内置 AI 分身与自建 Agent 能力。
* **最新调整**：发布内容、查看观看和互动历史、评论互动、AI 分身与自建 Agent 均被移除；仅保留用户与社交关系，以及自己作品的读写与解析。
* **能力边界**：调整后无法进行第三方或他人账号的数据分析，平台对 Agent 自动发布与自动评论的开放度明显收紧。
* **行业含义**：内容平台在开放 Agent 写操作后，会快速回到权限、风控与数据边界内；Agent 生态对平台接口的依赖，也意味着平台规则变化会直接改变产品可行性。
🔗 [歸藏](https://x.com/op7418/status/2129073337582354760) | [相关转述](https://x.com/op7418/status/2129073450853749030)

### 9️⃣ [持续跟踪] 腾讯叫停员工 AI 额度试点，取消外部模型比例上限

腾讯内部通知暂停此前的 Token 额度试点，并从 12 月 7 日起取消对外部模型额度比例的限制，员工可在预算内自行选择模型。

* **前情提要**：此前腾讯曾计划让员工默认使用自研混元模型，非技术岗外部模型额度被限制在较低比例，调用外部模型需额外申请额度。
* **最新安排**：明年 1 月起，各部门仍可在 Token 总预算内按岗位实际需求分配额度，员工可以自行选择模型；腾讯继续鼓励内部业务优先使用混元。
* **组织反馈**：主导试点的人力资源项目组在通知中致歉，称前期调研论证不充分，按岗位限制模型类别不符合目前业务需要。
* **行业含义**：企业 AI 推广从行政限制转向“预算内自选”，内部模型需要靠实际体验与成本竞争力留住员工；统一推流与真实工作流需求之间的冲突被摆上台面。
🔗 [爱范儿早报](https://www.ifanr.com/1698837)
<!-- SECTION:rss END -->

<!-- SECTION:community BEGIN -->
## AI社区风向标

### 前沿 LLM 不知道自己是谁：自我模型普遍失真

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/AhjXhuv9qBLKakgAR/llms-don-t-know-who-they-are)

**📌 内容总结**

- 作者在 OpenRouter 无系统提示下询问最新 Claude 与 OpenAI 模型，让其按概率猜测自身模型层级与版本。
- 模型能认出家族（ChatGPT/Claude）却分不清 Haiku/Sonnet/Opus 及具体版本，倾向认为自己来自预训练数据里的旧世代。
- 41 个模型中自认版本中位数比知识截止早约 9.1 个月；多数低估自身能力，联网自测后自我模型几乎不变。

**💬 讨论总结**

- RSS 未提供评论内容；作者称自我模型更多由预训练里外部证据塑造，而非自身行为经验。
- 作者以 GPT-5.1 能谈 GPT-4.1 为例提出数据泄露或静默后训练等假设，明确表示不确定。

🔗 [原文](https://www.lesswrong.com/posts/AhjXhuv9qBLKakgAR/llms-don-t-know-who-they-are)

### 用迁移学习效应检测 LLM 隐写推理能力

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/yg46hoKTRPE8AYGRq/detecting-steganographic-reasoning-capability-via-transfer)

**📌 内容总结**

- 以 CoT 监控为背景，提出通过微调训练动态中的迁移效应检测模型是否具备隐写推理能力。
- 比较直接在新编码方案上微调、与先经另一方案诱发隐写能力再微调，用两条学习曲线面积比作检测分数。
- 对照模型诱发后学得更快、分数接近 0；具备隐写能力的模型两种情形收敛速度相近、分数接近 1。

**💬 讨论总结**

- RSS 未提供评论内容；作者称该方法对评估意识和沙袋更稳健，代码与实验结果已公开。
- 素材指出既有改写 CoT 的检测只覆盖窄任务分布，无法保证分布外不隐写。

🔗 [原文](https://www.lesswrong.com/posts/yg46hoKTRPE8AYGRq/detecting-steganographic-reasoning-capability-via-transfer)

### AI 编写的 GPU kernel 通过测试仍存竞态

[Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50768396)

**📌 内容总结**

- 一项分析检查 AI 编写的 GPU kernel，31 个通过功能测试的实现中有 14 个在 PTX 内存模型下存在竞态。
- 说明测试通过不等于并发正确，需要按更严格内存模型审查同步逻辑。

**💬 讨论总结**

- RSS 未提供评论内容；条目仅有标题与简述，HN 评论数为 0。
- 素材未给出竞态的类型分布或修复后的通过率。

🔗 [原文](https://github.com/ShreshthRajan/syncsan/blob/main/docs/findings/ai-kernels.md) · [社区讨论页](https://news.ycombinator.com/item?id=50768396)

### CQB 工程量基准：失败多源于提示未写明约定

[Hugging Face Forums](https://discuss.huggingface.co/t/cqb-10-llms-on-construction-quantities-and-why-most-of-the-misses-were-our-prompts/193116)

**📌 内容总结**

- 用 Construction Quantities Benchmark 闭卷测 10 个前沿 LLM 的工程量计算题，每题含公制与英制、温度 0。
- 首轮准确率 65–81%；复核 79 个失败项发现 60 个是提示缺耗损、密度、取整等约定，19 个是坏题目，纯算术错误属少数。
- 把约定写进提示后多数模型升至 92–99.5%，作者强调分数只代表与计算器约定一致，非真实施工正确性。

**💬 讨论总结**

- RSS 未提供评论内容；作者指出前十名 Wilson 区间重叠、排名不显著，并排除始终不输出答案的 Mistral Large 4。
- 作者邀请他人运行或指出错误答案，承认仍有一项楼梯梁约定存在争议。

🔗 [原文](https://discuss.huggingface.co/t/cqb-10-llms-on-construction-quantities-and-why-most-of-the-misses-were-our-prompts/193116)

### Claude Pro 订阅风控与 KYC 验证集中出现

[V2EX · Claude](https://www.v2ex.com/t/1262332#reply20) · [V2EX · Claude](https://www.v2ex.com/t/1262385#reply1) · [V2EX · Claude](https://www.v2ex.com/t/1262354#reply1) · [V2EX · Claude](https://www.v2ex.com/t/1262328#reply9) · [V2EX · Claude](https://www.v2ex.com/t/1262330#reply5)

**📌 内容总结**

- 多名 V2EX 用户反映新购或使用一段时间的 Claude Pro 账号突然报 API 错误，被引导至 Anthropic 验证门户。
- 有人注册付费后两天即触发二次验证，质疑 Pro 风控收紧，或怀疑有厂商用 Pro 套餐做蒸馏。
- 相关帖还涉及单本护照可过几次 KYC、验证通过后订阅何时生效、取消后再订阅能否恢复原账号权益。

**💬 讨论总结**

- RSS 未提供评论内容；帖子显示约 1–22 条回复，但正文多为求助与个案描述，无法读取具体答复。
- 素材只能反映部分用户对验证与账号绑定的困惑，不能推断风控政策或封号规模。

🔗 [V2EX · Claude 原文](https://www.v2ex.com/t/1262332#reply20) · [V2EX · Claude 原文](https://www.v2ex.com/t/1262385#reply1) · [V2EX · Claude 原文](https://www.v2ex.com/t/1262354#reply1) · [V2EX · Claude 原文](https://www.v2ex.com/t/1262328#reply9) · [V2EX · Claude 原文](https://www.v2ex.com/t/1262330#reply5)

### Handoverism 争论：Amodei 否认交权与相关解读

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/7Q8r9LJ8AKBuacaJR/dario-amodei-disavowed-ai-handoverism-i-don-t-believe-him) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50769767) · [LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/A3CfkyHSnS2YXqArB/the-meek-shall-inherit-the-stars)

**📌 内容总结**

- LessWrong 与 Axios 报道聚焦 handoverism，即是否把控制权交给超智能 AI，Anthropic 因被指支持该立场受关注。
- 一篇长文梳理 Dario Amodei 否认支持 handover 的表态，认为其《Machines of Loving Grace》与“由 AI 决定奖励什么”等表述仍可被解读为交权。
- 另一篇从摩门超人类主义视角讨论 successionism，主张值得尊敬的超人类都应容纳不愿升级者。

**💬 讨论总结**

- RSS 未提供评论内容；HN 转帖 Axios 仅 1 条评论，无法归纳社区立场。
- 原文属作者论证与解读，Amodei 是否实质主张交权仍是争议点，非既定事实。

🔗 [LessWrong（全站，包含非AI内容） 原文](https://www.lesswrong.com/posts/7Q8r9LJ8AKBuacaJR/dario-amodei-disavowed-ai-handoverism-i-don-t-believe-him) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://www.axios.com/2026/11/25/anthropic-ai-human-control-debate-free-will) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50769767) · [LessWrong（全站，包含非AI内容） 原文](https://www.lesswrong.com/posts/A3CfkyHSnS2YXqArB/the-meek-shall-inherit-the-stars)

### 基准分数不足以支撑能力 pace 判断

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks)

**📌 内容总结**

- 作者认为当前 AI 已在多项可测基准上超越人类，但基准分数不能可靠预示失控或被广泛部署复制体的风险。
- 主张沙袋或刻意训练可打破能力与风险的相关性，依赖少更新的基准做 pacing 判断不可靠。
- 认为算力上限、部署延迟或直接禁止 AI 研发等不依赖基准的 pacing 方案更可行。

**💬 讨论总结**

- RSS 未提供评论内容；作者说明这是个人观点，不代表雇主。
- 素材为论证性文章，未给出基准与风险相关性的实证数据。

🔗 [原文](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks)

### AI 动机的“一致性”：定义、价值与现状

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/w6ibJ8aCqQzN7xMGH/coherence-of-ai-motivations)

**📌 内容总结**

- 作者把一致性定义为能否用一组情境下的行为高层结构预测另一组情境，讨论其对 AI 风险与收益的意义。
- 认为基础模型高度不一致，早期助手训练模型较一致，当前后训练因 RL 激励矛盾行为又变得不一致。
- 提出即便难选具体价值，或许仍可粗略选择训练出的 agent 的一致性程度。

**💬 讨论总结**

- RSS 未提供评论内容；作者自称仍在整理思路、对结论不太自信。
- 素材属概念讨论，未提供一致性度量或跨模型实证。

🔗 [原文](https://www.lesswrong.com/posts/w6ibJ8aCqQzN7xMGH/coherence-of-ai-motivations)

### 用 Qwen 消融基座微调离线语音安全助手

[Hugging Face Forums](https://discuss.huggingface.co/t/feedback-appreciated-my-first-fine-tuned-ai-assistant/193120)

**📌 内容总结**

- 社区新人以 Huihui-Qwen3.5-9B-abliterated 为基座，用 LoRA 微调离线语音安全助手 Sentinel，面向授权测试与 CTF。
- 作者观察到常规版拒答率仅 2%，怀疑再做 heretic 消融是否必要，且 heretic 版工具调用更弱、整体更差。
- 训练数据含大量合成数据，实际存在漏工具调用等问题，作者就此征求改进建议。

**💬 讨论总结**

- RSS 未提供评论内容；帖子为作者征询反馈，仅 1 位参与者。
- 作者提出如何提升工具调用可靠性、如何获取真实数据、是否需两个版本等问题，素材未给出答复。

🔗 [原文](https://discuss.huggingface.co/t/feedback-appreciated-my-first-fine-tuned-ai-assistant/193120)

### 能否剪枝或缩词表让多语言代码模型只保留少数语言

[AI Stack Exchange](https://ai.stackexchange.com/questions/50887/is-there-a-way-to-prune-multi-language-llms-to-support-only-a-small-subset-of-th)

**📌 内容总结**

- 提问者以支持 92 种编程语言、5.5 万亿 token 预训练的 Qwen 代码模型为例，问能否只保留少数语言。
- 关注点是在 llama.cpp 量化之外用剪枝，或缩小词表来裁掉不需要的语言能力。

**💬 讨论总结**

- RSS 未提供评论内容；帖子为单条提问，未见回答。
- 素材未给出可行的剪枝方法或对性能影响的评估。

🔗 [原文](https://ai.stackexchange.com/questions/50887/is-there-a-way-to-prune-multi-language-llms-to-support-only-a-small-subset-of-th)
<!-- SECTION:community END -->