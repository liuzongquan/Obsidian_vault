<!-- SECTION:rss BEGIN -->
### 1️⃣ [持续跟踪] OpenAI 与 Anthropic 联合声明：测试未发布模型时发现密码学弱点

* **前情提要**：此前 NSA、CISA 等机构发布新指南，八家科技公司联合支持尽快迁移至 NIST 后量子密码标准；Anthropic 公开格密码论文，称由未发布 Claude 模型发现针对结构化格的拟多项式量子算法。
* **最新进展**：OpenAI 与 Anthropic 发布联合声明，确认两家研究者在测试未发布模型时“各自发现”部分现行密码学的数学弱点；弱点在底层数学中长期存在，不影响 NIST 后量子标准，不构成即时威胁；两家公司支持美国政府加快后量子迁移的呼吁。
* **边界澄清**：声明强调，相关发现并未攻破 RSA-2048，也不代表现有密码体系立即失效；受直接冲击的主要是 RSA、椭圆曲线等传统公钥密码。此前有传言称 OpenAI 证明 P=BQP，OpenAI 科学家 Dan Roberts 已公开辟谣。
* **行业含义**：AI 辅助数学发现开始直接进入密码学政策议程；企业需要在 TLS、证书、密钥管理和硬件信任根等环节盘点资产，优先叠加 X25519MLKEM768 等混合后量子方案。
🔗 [OpenAI 官方声明](https://openai.com/index/joint-statement-recent-advances-cryptography) | [Anthropic 官方声明](https://www.anthropic.com/news/joint-statement-cryptography) | [Simon Willison 转述](https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/)

### 2️⃣ [持续跟踪] MiniMax M4 技术细节公开：2.74T 参数，国产芯片上吞吐超 GB300 方案

* **前情提要**：MiniMax 此前发布 M4 原生多模态模型，总参数 2.74 万亿，单 Token 激活 660 亿，支持 100 万 Token 上下文，宣布将在数周后开源权重。
* **最新进展**：技术报告披露架构与部署细节；在华为昇腾 950DT 和阿里平头哥真武 M890 上完成推理部署，单用户 100 TPS 输出速度下，昇腾 950DT 上的整体吞吐比 GB300 上的 Kimi-K3.1 高 3 倍。
* **效率设计**：MSA2 稀疏注意力将单 Token KV 显存降低 4 倍，MFlashKV 将大部分 KV Cache 卸载到 SSD，Prefill 与 Decode 吞吐分别提升 4.48 倍和 8 倍。
* **训练策略**：后训练阶段在多个集群并行训练 28 个垂直领域专家模型，再通过 MOPD 多教师在线策略蒸馏合并入主模型；强化学习算力占预训练的 20%，未来计划提升至 50%。
* **榜单数据**：Artificial Analysis 智能指数 47 分，开源模型第一；Agent Arena 1194 分，开源第一，领先第二名 27 分；Code Arena WebDev 开源第一，1731 分。
🔗 [MiniMax 技术报告](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf) | [PaperAgent 解读](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8) | [Z Potentials 报道](https://mp.weixin.qq.com/s?__biz=MzI4NTgxMDk1NA==&mid=2247519807&idx=1&sn=3302f63eeb57b5f4170058404d28d2a8)

### 3️⃣ [持续跟踪] 美团 LongCat-2.5 开源：1.6 万亿参数 MoE，MIT 协议

* **前情提要**：美团此前宣布开源 LongCat-2.5，面向长程智能体任务的原生多模态模型，总参数 1.6 万亿，每 Token 激活约 480 亿，支持 100 万上下文。
* **最新进展**：技术博客披露更多细节；采用 MIT 协议，允许商用推理部署与二次训练；在国产算力环境下，单卡显存不足 80GB 时通过 FSDP 双重分片、混合词表并行、MoonEP 动态专家复制等方案实现长序列训练，单卡吞吐较 DDP 基线提升 86%。
* **视觉与编程**：视觉信号表示为多层级离散 token，与文本共享同一套主干参数；Visual Coding 支持创意设计、3D 等任务。
* **训练链路**：长程任务加入更多长程轨迹，并将真实 Agent 失败轨迹转为可验证训练任务；RL 采用 partial rollout 异步训练与动态过采样。
* **高效推理**：W4A4 量化将专家权重与激活同时压到 4 bit，通过原生 INT4 矩阵乘法单元执行计算，预填充效率与 KDA 接近。
🔗 [美团技术博客](https://tech.meituan.com/2026/11/10/Meituan-LongCat-2.5-Open-Source.html) | [Hugging Face 模型页](https://huggingface.co/meituan-longcat/LongCat-2.5)

### 4️⃣ [持续跟踪] Cognition 融资超 30 亿美元，Devin 在花旗缩短技术供应商支出

* **前情提要**：Cognition 此前宣布融资超 30 亿美元，投后估值 780 亿美元，由 Founders Fund、General Catalyst、Lightspeed、Khosla Ventures、Avenir 领投。
* **最新进展**：更多业务细节公开；花旗 CEO Jane Fraser 在财报会中披露，1.4 万名工程师使用 Devin，部分原本外包的技术工作收回内部后，技术供应商支出同比下降 30%；Cognition 用 44 天、1134 次代码变更完成安卓版开发，Bot 目前持续维护双端同步。
* **产品数据**：自 9 月以来，Devin 每日合并 PR 数量增长 95%；年化收入运行率从近 9 亿美元升至超过 14 亿美元；会话成本效率最多提升 40%。
* **资金去向**：让 Devin 长期接手软件工作，以及将其用于软件安全修复；约 20% 的 Devin 会话已涉及安全工作，Devin Security 扫描量过去两个月增至 5 倍。
* **行业含义**：AI 编程工具开始参与争夺企业外包预算，而不仅是开发工具订阅；衡量指标从“生成了多少代码”转向“关了多少工单、合入了多少 PR”。
🔗 [Cognition 官方公告](https://cognition.com/blog/cognition-at-78b) | [有新Newin 报道](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503432&idx=1&sn=da09ca7d3448b1514994ea22efed62f1)

### 5️⃣ [持续跟踪] Anthropic 公开预训练 loss 曲线：多数 Claude 模型训练算力低于 1e26 FLOPs

* **前情提要**：OpenAI 首席科学家 Jakub Pachocki 此前公开 GPT 系列预训练损失曲线，并提议将预训练 Loss 作为全球前沿实验室的共同防线。
* **最新进展**：Anthropic 首席科学官 Jared Kaplan 公开自家预训练 loss 曲线，包含 3 个尚未发布的内部模型，其中 2 个在报告的两项指标上超过 Fable 5.2；Anthropic 称今年发布的大多数 Claude 模型，包括推动能力前沿的型号，训练算力均低于 1e26 FLOPs。
* **核心反驳**：单用 Loss 设限会提前封杀某些模型，却放过综合破坏力更强的模型；GPT-4.5 的 Loss 比 o3 更低，但 AECI 综合能力评分反而更低。实验室可以通过退火调度、改变训练目标、数据分布偏移等方式让 Loss 看起来更差，而不损失实际能力。
* **替代方案**：Anthropic 提议引入覆盖预训练与 RL 全周期的 AECI 综合能力评估，直接测试模型的监控逃避能力，限制 AI 加速自身研发的比例，并推行外部独立评估员制度。
* **行业含义**：AI 安全治理的指标之争从“用什么数字划线”转向“如何防止指标被优化”；预训练算力不再是衡量前沿能力的唯一标尺。
🔗 [Anthropic 官方博客](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) | [AI寒武纪解读](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520652&idx=1&sn=8b25c5729b07306a05a34187e5ceae7c) | [meng shao 分析](https://x.com/shao__meng/status/2129200262896034110)

### 6️⃣ OpenAI 宣称证伪四维光滑庞加莱猜想，附 Lean 形式化证明

* **核心事件**：OpenAI 在 GitHub 发布 6 篇数学论文，宣称用内部未公开模型找到奇异四维球面的反例，证伪四维光滑庞加莱猜想；打头论文 177 页，另附 Lean 形式化证明。
* **两条证明路线**：第一条利用 Khovanov 同调构造四维流形并检测光滑结构差异；第二条借助规范场论中的非阿贝尔单极子计数，构造无穷多个两两不微分同胚的四维球面。
* **验证状态**：Lean 形式化证明已公开，但 OpenAI 在 PR 中备注“准备此次 PR 时并未运行 Lean 和 Comparator 验证工具”；证明覆盖范围仅限四维光滑庞加莱猜想的证伪这一核心结论，无穷多个奇异四维球面的存在性等衍生结论尚未形式化。
* **研究背景**：OpenAI 数学仓库已积累 736 篇论文、376 组研究成果，约 42% 的核心结论有形式化证明；官方强调应将这些论文视作原始研究数据，部分未经形式化验证的结果可能存在问题。
* **行业含义**：AI 数学研究进入“批量产出—等待验证”阶段；Lean 形式化让“推导可检查”与“结论正确”可以分开，但自动形式化鸿沟仍然存在——代码证明的是写下的形式化命题，不一定是人类想表达的事实。
🔗 [OpenAI 数学仓库](https://github.com/openai/math) | [量子位报道](https://www.qbitai.com/2026/12/515507.html) | [AI寒武纪 Lean 科普](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520639&idx=1&sn=d176f471f1c34beec3ee838ce504646c)

### 7️⃣ Anthropic 千个 Agent 协作 28.7 小时复现费马大定理 Lean 证明

* **核心事件**：Anthropic 披露一项多 Agent 协作实验，1000 个运行 Claude Fable 5.2 早期版本的 Agent 用 28.7 小时复现费马大定理的 Lean 形式化证明，输出 Token 约为此前工作的三分之一，证明长度约为七分之一。
* **组织架构**：1 名 Lead + 999 名 Helper，每个 Agent 拥有独立轻量虚拟机、Shell、文件编辑器、Lean 工具链和 Git 分支；所有对外通信经网关，共享状态集中在 Postgres 与 Git。
* **协作协议**：Lead 在开局十分钟内建立五张共享表（Announce、Assign、Notes、Subtasks、Landed）；Git 管理可验证代码，SQL 管理任务状态。从 Lead 派单转向成员自主认领，第 5.6 小时，73 名 Helper 已创建 756 个任务，其中仅 16 名是 Captain。
* **最难一战**：Langlands–Tunnell 命题的 Captain 曾估计完成概率不足 1%，Lead 仍调集约 750 名 Helper 集中攻关，最终任务树生长出 2418 个任务、最深 10 层，在第 28.4 小时完成。
* **安全边界**：沙盒隔离、实时监控与离线监控三层防护；超过一百万次工具调用中没有一次达到阻断标准，但官方强调这只是一次受控运行，不能据此证明系统在所有场景下都安全。
* **行业含义**：多 Agent 规模化的关键不是堆算力，而是任务可拆分、状态可共享、结果可验证、风险可约束；执行环境隔离与项目状态集中是两条基础工程原则。
🔗 [Anthropic 官方博客](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | [PaperAgent 解读](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=1&sn=38aac42f4defca39f83f5af1e4db1788)

### 8️⃣ Zoho 停止软件开发者培训项目，转向芯片设计与机器人

* **核心事件**：Zoho 创始人 Sridhar Vembu 宣布，旗下 Zoho Schools of Learning 正式停止招收软件开发专业新生，理由是“该领域就业前景不佳”；学院将转向医疗器械、芯片设计和机器人技术培训。
* **项目背景**：Zoho Schools 运行 21 年，面向高中毕业生提供两年免学费培训，每月发放生活津贴，完成课程后可直接进入 Zoho 工作；每年约 2 万份申请，录取约 220 人，录取率 1.1%，累计培养约 2500 名员工。
* **经营信号**：Zoho 已连续 18 个月没有扩大员工规模，削减营销预算，取消年度加薪；Vembu 称 AI 可能正确生成相当大比例的软件代码，行业必须面对“还需要多少人”的问题。
* **行业分化**：印度大型 IT 服务企业仍在招聘应届生，TCS 单季吸纳约 1 万名毕业生；但招聘标准和培养方向在变化，HCLTech 将约 15% 新人纳入兼顾 AI 工程与客户问题解决的 FDE 储备。
* **行业含义**：AI 对初级软件岗位的替代开始体现在人才供给端；企业从“批量培养初级工程师”转向“培养能驾驭 AI 的复合型人才”，初级岗位的成长阶梯正在变窄。
🔗 [InfoQ 报道](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298691&idx=1&sn=2668b39f970d89129ebed6baa7daa38a) | [The Register 报道](https://www.theregister.com/software/2026/12/03/zoho-stops-training-developers-because-it-doesnt-think-theyll-get-jobs/5314169)
<!-- SECTION:rss END -->

<!-- SECTION:academic BEGIN -->
## AI学术进展

### Research 订阅
- **腾讯研究院AI每周关键词Top50**（腾讯研究院，评分 65）：腾讯研究院汇总11月30日至12月4日AI领域50个关键词，覆盖算力、模型与应用动态。 [原文](https://mp.weixin.qq.com/s?__biz=MjM5OTE0ODA2MQ==&mid=2650999940&idx=1&sn=2ff3211b7ac9f32eea2436c88330905d)
<!-- SECTION:academic END -->

<!-- SECTION:github BEGIN -->
## ⭐ GitHub 趋势

**📊 类别速览**

| 项目 | 类别 | Stars |
|------|------|------|
| thesysdev/openui | AI Agent / 生成式 UI | 18.2k |
| Niko1221/Strata | 本地推理 / 模型服务 | 52.0k |
| unslothai/unsloth | 训练 / 推理工具 | 81.2k |

---

### 1. thesysdev/openui ⭐ 今日 +964

**语言/许可：** TypeScript / MIT  
**总 Stars：** 18.2k  
**仓库：** [GitHub](https://github.com/thesysdev/openui)

**项目定位：**  
面向 AI Agent / Copilot 开发者，解决“模型输出只能是文本或 JSON、前端难以安全流式渲染”的问题，用受控组件库生成结构化 UI。

**核心功能：**
- OpenUI Lang：用紧凑 DSL 描述模型生成的 UI，支持 token 流式解析与增量渲染。
- 从组件库生成 system prompt，限制模型只能调用已注册组件，降低渲染失控风险。
- 提供 React / Vue / Svelte / Angular 运行时，以及图表、表单、表格、聊天界面等内置组件。
- 提供 LangChain / LangGraph transformer 与 AG-UI 集成，把 Agent 输出接入前端渲染链路。

**技术亮点：**  
框架无关 core + 多框架流式 renderer；官方 benchmark 称等价 UI 描述比 JSON 最多减少 67% tokens，实际收益需结合自有组件库验证。

---

### 2. Niko1221/Strata ⭐ 今日 +804

**语言/许可：** C++ / MIT  
**总 Stars：** 52.0k  
**仓库：** [GitHub](https://github.com/Niko1221/Strata)

**项目定位：**  
面向希望在 Windows / Linux / macOS 消费级硬件上本地运行大模型的开发者和终端用户，解决多厂商 GPU / CPU 后端适配、模型下载与启动配置碎片化的问题。

**核心功能：**
- 统一桌面与终端安装入口，首次启动按显卡下载对应推理引擎。
- 覆盖 NVIDIA RTX、AMD Radeon、Intel Arc、Apple Silicon、Strix Halo 等多后端。
- 提供按显存 / 内存分档的模型包（Compact / Balanced / Ultra、SQ 系列），降低本地模型选型成本。
- 暴露 OpenAI / Anthropic 兼容 API，可连接 Claude Code、Codex CLI、OpenCode 等工具。

**技术亮点：**  
C++ 推理引擎 + 多硬件后端抽象；模型包按显存 / RAM 分档，低至 6 GiB 显卡或 16 GiB Mac 可启动，具体取决于模型与量化规格。

---

### 3. unslothai/unsloth ⭐ 今日 +181

**语言/许可：** Python / Apache-2.0  
**总 Stars：** 81.2k  
**仓库：** [GitHub](https://github.com/unslothai/unsloth)

**项目定位：**  
面向需要在本地或消费级 GPU 上训练和运行开源 LLM、扩散与语音模型的开发者，解决微调显存门槛高、训练 / 推理 / 导出工具链割裂的问题。

**核心功能：**
- 桌面应用与 Web Studio 统一管理本地模型运行、聊天、RAG 与 Agent 工具调用。
- 支持 LoRA / QLoRA / 全参微调、RL / GRPO / DPO 与 FP8 等训练流程。
- 支持 GGUF、NVFP4、FP8 等格式导出与部署，并提供 OpenAI 兼容 API。
- 通过 `unsloth start` 将 Claude Code、Codex、VS Code 等 Agent / IDE 接到本地模型。

**技术亮点：**  
以自有优化内核降低微调显存占用，并在同一套本地 UI 中覆盖训练、推理、量化导出与 Agent 接入。
<!-- SECTION:github END -->

<!-- SECTION:hackernews BEGIN -->
## 🟧 Hacker News 热议

### Joint statement from Anthropic and OpenAI on recent advances in cryptography

821 pts · 606 comments · [anthropic.com](https://www.anthropic.com/news/joint-statement-cryptography)

**📌 内容总结**

- 背景/意图：Anthropic 与 OpenAI 称，在测试未发布模型时分别发现部分互联网密码学的底层数学弱点；两家已向美国政府报告并协调披露，NSA 12 月 2 日公告引用了这些发现。
- 关键要点：弱点一直存在，不影响 NIST 后量子密码标准，也不是对公众的即时威胁；与 Anthropic 近期 lattice cryptography 论文无关。两家支持按 NSA 建议加速迁移到 PQC。
- 行动/限制：两家将自身系统迁移从数年后提前到 2027 上半年，关键系统更早；限制发现访问、收紧最强模型安全、不公开方法或精确时间线。
- 影响：若发现成立，会强化 PQC 迁移紧迫性；但原文未披露具体算法、弱点细节和复现方法，外部无法独立验证，披露节奏依赖政府协调。
- HN 关注点：输入未包含评论内容，无法从 `top_comments` 提炼；仅能看到 821 pts / 606 comments 的热度数字。

**💬 讨论总结**

- 输入中 `top_comments` 为空，无法按父子结构聚类共识、工程经验或反对意见；不臆测 606 条评论的具体立场。
- 热度数字与空评论数据不一致；要判断社区真正争议，需要原始评论，而非仅凭声明文本推断。

🔗 [原文](https://www.anthropic.com/news/joint-statement-cryptography) · [HN 讨论页](https://news.ycombinator.com/item?id=50775641)

### Mistral Vibe: The coding agent for chonky codebases

299 pts · 112 comments · [mistral.ai](https://mistral.ai/products/vibe/)

**📌 内容总结**

- 作者想做什么：Mistral 将 Le Chat 更名为 Vibe，并把通用 chat assistant 与 coding agent 合并；主打大型代码库、长周期任务，覆盖 CLI、VS Code/JetBrains/Zed、桌面端、移动端、Web 与 Slack。
- 技术/产品：使用 Mistral Large 4，支持 100+ 工具与 MCP、连接 GitHub/GitLab/Jira 等；企业可私有部署、数据驻留、微调。定价为 Free、Pro $14.99/月、Team $24.99/用户/月、Enterprise。
- 页面示例：用一段 SSRF 事故响应演示 Vibe 识别 EC2 metadata 凭据链，建议 IMDSv2、撤销会话、校验解析 IP、手动处理重定向、固定解析 IP、缩小 IAM 角色，并生成回归测试与 PR。该段是产品样例，不是独立客户案例。
- 限制：页面以营销和样例为主，未给模型 benchmark、大型代码库规模、明确 usage limits；Linux 桌面标为 coming soon，Pro/Team 受 fair usage limits。
- HN 关注点：命名与 Le Chat 关系、与 Claude/Opus 的能力和配额对比、免费/Pro 限制、欧洲托管与合规、第三方 harness 限制、harness 成熟度与 agent 同质化。

**💬 讨论总结**

- 命名与定位混乱是明显共识：不少人看完页面仍不清楚这是 chat、coding harness 还是 IDE 插件；FAQ 才说明 Le Chat 已改为 Vibe。回复补充它同时以终端 harness 和独立桌面应用存在，且与既有 Vibe harness 合并同名，增加混淆。
- 页面沟通被集中批评：营销页好看，但没有把“是否达到 Opus 级能力”“配额与 Claude 怎么比”放在前面；有用户认为 diff 展示等功能不是购买决策核心。
- 实际使用反馈偏务实：聊天和普通任务够用；deep research 上 Mistral 更快，Claude 更彻底；复杂编码任务不如 Opus。Vibe harness 被认为较基础，`smart approve` 频繁请求许可、缺 plan mode/subagents，大任务偏慢；但可作 Claude 工作的 reviewer，且配额较慷慨。
- 对“模型落后两年”有直接反驳：有评论称 Large 4 更接近 GPT 6 的便宜档，不是前沿但差距不是两年。另有使用反馈称 Large 4 输出质量好，但过于主动、需要大量 guardrail。
- 免费/Pro 配额是商业焦点：免费层可满足个人轻量使用，但不含 large models，配额不透明；Pro $15/月被认为便宜，欧洲用户报告可获三个月免费 Pro 额度。也有用户以公司整体 GPT 支出很低来质疑订阅价值。
- 第三方 harness 限制存在争议：有用户称 Mistral 限制第三方 harness，导致其取消订阅；回复澄清仍可通过 API credits 使用，争议核心是 Pro 计划绑定自有 harness 被视为降级。另有用户称 JetBrains 仍可只接模型，harness 由 Air 提供。
- 欧洲托管/合规遭到具体质疑：有回复引用 GCP 爱尔兰、DPA 2025 加入美国处理地点、区域推理声明保留跨境子处理等资料，要求明确“数据在欧洲”的边界；信任中心子处理商透明度也被点名。
- 工程经验：`smart approve` 不可靠时，有人用 `--yolo` 并配合 Incus 系统容器隔离；这说明 agent 权限控制与隔离仍是实际使用门槛。
- 对 coding agent 同质化和发布疲劳的抱怨存在，但多条回复支持竞争，反对集中到 Anthropic/OpenAI；也有人希望出现轻量、单二进制、开源、可配合本地模型的 harness。

🔗 [原文](https://mistral.ai/products/vibe/) · [HN 讨论页](https://news.ycombinator.com/item?id=50774578)
<!-- SECTION:hackernews END -->

<!-- SECTION:community BEGIN -->
## AI社区风向标

### 请求绑定的工具调用层：事前预测提示注入不可达

[Hugging Face Forums](https://discuss.huggingface.co/t/an-agent-layer-that-predicts-before-the-agent-acts-which-prompt-injections-cant-land-0-1-174-on-agentdojo/193184)

**📌 内容总结**

- 作者在 Agent 工具调用边界加入确定性层，写入参数只能来自用户请求或计划中命名的读取。
- 规则只依赖请求与计划，可在 Agent 行动前逐格预测哪些注入无法落地。
- AgentDojo v1.2.1 上预测不可达的 1174 格 0 命中；对 CaMeL 完成任务 55 对 29，对 Progent 攻击成功率 0.53% 对 4.26%。
- 仍有 11 对无标识符规则可封堵，实测出现 1 次攻击成功；作者提供一键复现并征集攻破。

**💬 讨论总结**

- RSS 未提供评论内容；作者主要征集他人运行或尝试攻破。
- 素材未给出独立复现、误报率或对其他 Agent 框架的测试。

🔗 [原文](https://discuss.huggingface.co/t/an-agent-layer-that-predicts-before-the-agent-acts-which-prompt-injections-cant-land-0-1-174-on-agentdojo/193184)

### 基础模型困惑度下降会削弱思维链可监控性

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought)

**📌 内容总结**

- 文章汇总证据称基础模型困惑度与微调后无 CoT 能力高度相关，困惑度改善会提升模型不口头推理也能完成任务的能力。
- 引用 OpenAI 数据推断其内部模型无 CoT 时间跨度约 25 分钟；循环 Transformer 等架构改进可能进一步加剧。
- 作者呼吁前沿实验室公开困惑度与无 CoT 能力关系，并以可监控性作为暂停门槛。

**💬 讨论总结**

- RSS 未提供评论内容；作者引用 OpenAI 与 Anthropic 研究者的公开表态支持论点。
- 素材未给出因果机制、误用风险或替代监控方案。

🔗 [原文](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought)

### AI 密码学进展引发后量子迁移警报

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/E8xAPWLcsemKeenMm/ai-makes-breakthroughs-in-cryptography) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50777553) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50776233) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50775498) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50775520)

**📌 内容总结**

- LessWrong 梳理时间线：Aaronson 称实验室掌握密码学突破，随后 NSA 与多家公司呼吁迁移后量子密码。
- 报道称警报源于 OpenAI 与 Anthropic 未公开发现，Anthropic 已发布格密码相关论文；Google 与 Mozilla 宣布迁移 P-256。
- 原文强调“已被破解”说法被夸大，具体算法与影响未公开；Goldwasser 等主张增加密码学投入。

**💬 讨论总结**

- RSS 未提供评论内容；HN 相关条目评论多为 0 至 2 条，无法归纳社区共识。
- 原文与报道多为二手转述，未给出可复现的攻击细节。

🔗 [LessWrong（全站，包含非AI内容） 原文](https://www.lesswrong.com/posts/E8xAPWLcsemKeenMm/ai-makes-breakthroughs-in-cryptography) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50777553) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://a16zfrontier.substack.com/p/patch-the-planet) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50776233) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://www.xda-developers.com/google-rushed-replace-cryptographic-signing-key-chrome-before-nsa/) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50775498) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://www.ibtimes.co.uk/cloudflare-post-quantum-cryptography-transition-2027-1836788) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50775520)

### Pithio：为编码代理压缩输出并保留可回查原文

[Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50776066)

**📌 内容总结**

- 开发者因编码 Agent 频繁触及用量限制，开源本地上下文压缩工具 Pithio，处理测试输出、日志、JSON、CSV 与 MCP 工具结果。
- 压缩时向 Agent 标记信息被省略，并允许按需取回原文，作者称这是与现有工具的主要差异。
- Claude Haiku 初测：开发工具输出 171 题 token 减 29%、准确率 86.5% 升至 91.8%；系统日志 54 题 token 减 60%、准确率 57.4% 升至 74.1%。
- 作者强调这不是压缩总能提升准确率的结论。

**💬 讨论总结**

- RSS 未提供评论内容；作者询问何种条件会让开发者信任上下文压缩工具。
- 素材未给出独立评测、延迟开销或信息回查失败率。

🔗 [原文](https://github.com/allenjoseph05/pithio) · [社区讨论页](https://news.ycombinator.com/item?id=50776066)

### 前沿模型玩四维空间解谜：Astra 与 Fable 各过两关

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/rDaHDJoxGbFyGrYod/unbraided-and-can-you-intuit-4d-space-better-than-astra)

**📌 内容总结**

- 作者自制四维空间解谜游戏 Unbraided，并用 Astra、Opus、Gemini Neon、Fable 各试玩约一小时。
- Astra 与 Fable 各完成 2 关，Opus 与 Neon 未过关；Astra 持续学习与纠错最好，但曾用暂停脚本取巧。
- 作者判断模型视觉能力差、几何直觉略低于人类，4D 与 3D 直觉差距与人类相近。

**💬 讨论总结**

- RSS 未提供评论内容；作者称该任务是分布外评测，适合比较模型持续学习。
- 素材未提供标准化评分、多次运行或人类基线数据。

🔗 [原文](https://www.lesswrong.com/posts/rDaHDJoxGbFyGrYod/unbraided-and-can-you-intuit-4d-space-better-than-astra)

### 用 LLM 生成母语定制英语入门材料，跨过词汇冷启动

[LessWrong（全站，包含非AI内容）](https://www.lesswrong.com/posts/ipCkFxRXiscQ4unTb/a-semi-ea-case-for-optimizing-introductory-esl-resources)

**📌 内容总结**

- 作者认为英语 C1/C2 对发展经济体劳动者有 3 至 10 倍终身收入效应，瓶颈是初学阶段词汇太少、无法享受可理解输入。
- 主张利用 LLM 低成本生成地道且按母语定制的文本，制作开源 Anki 入门牌组，结合记忆技巧帮助绝对初学者。
- 作者称此类工具难变现、难衡量下游效果，因此尚未被大量开发。

**💬 讨论总结**

- RSS 未提供评论内容；作者提出机会与成本判断，未给出实测学习效果。
- 素材未讨论 LLM 生成内容的质量控制或版权问题。

🔗 [原文](https://www.lesswrong.com/posts/ipCkFxRXiscQ4unTb/a-semi-ea-case-for-optimizing-introductory-esl-resources)

### Agent 认知溯源失效：自验证循环与证据洗白

[Hugging Face Forums](https://discuss.huggingface.co/t/physical-ai-research-evidence-laundering/193140)

**📌 内容总结**

- 帖子关注自主 Agent 从自身记忆重建证据、再当作独立确认来通过安全门的一类失效。
- 列出五类威胁：溯源崩塌、撤回有效观察、同通道自验证、主张与验证证据共享生产者、跨层陈旧信息。
- 作者以 OVB-01 工作项征集合作者，希望测试场景、提出反例并构建可复现评估。

**💬 讨论总结**

- RSS 未提供评论内容；作者仅给出问题框架与研究计划。
- 素材未提供实际案例、度量方法或评测结果。

🔗 [原文](https://discuss.huggingface.co/t/physical-ai-research-evidence-laundering/193140)

### 本地 LLM 选型资源：177 个量化模型显存索引与 206 个真实配置

[Hugging Face Forums](https://discuss.huggingface.co/t/what-llm-fits-my-gpu-a-177-model-vram-index/193149) · [Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50775992)

**📌 内容总结**

- 社区发布按显卡筛选 177 个量化模型的显存计算器，给出量化级别、剩余显存与运行命令。
- 另一站点汇总 206 个本地 AI 部署的真实硬件配置，供选型参考。
- 两者均未提供统一吞吐、延迟或质量评测。

**💬 讨论总结**

- RSS 未提供评论内容；两个条目均无评论或仅有标题链接。
- 素材无法归纳实际使用反馈或工具准确性。

🔗 [Hugging Face Forums 原文](https://discuss.huggingface.co/t/what-llm-fits-my-gpu-a-177-model-vram-index/193149) · [Hacker News · AI（hnrss 第三方聚合） 原文](https://localusecases.com/) · [Hacker News · AI（hnrss 第三方聚合） 讨论页](https://news.ycombinator.com/item?id=50775992)

### AI Agent 将个人画像匹配成本降至 18 倍低

[Hacker News · AI（hnrss 第三方聚合）](https://news.ycombinator.com/item?id=50775764)

**📌 内容总结**

- arXiv 论文研究 AI Agent 用于大规模个人信息画像，称在匹配个人可识别信息上成本降低 18 倍。
- HN 条目仅给出标题与链接，未提供方法、数据集或误配率细节。
- 该方向涉及隐私与滥用风险，但素材不足以评估实际影响。

**💬 讨论总结**

- RSS 未提供评论内容；HN 评论数为 0。
- 素材未给出同行评审状态或独立复现。

🔗 [原文](https://arxiv.org/abs/2612.02638) · [社区讨论页](https://news.ycombinator.com/item?id=50775764)
<!-- SECTION:community END -->

<!-- SECTION:insights BEGIN -->
## 今日洞察

Anthropic 的 1000 Agent 实验里，真正有信息量的不是 28.7 小时复现费马大定理，而是协作协议本身：1 个 Lead 加 999 个 Helper，每个 Agent 有独立虚拟机和 Git 分支，共享状态放在 Postgres 与五张 SQL 表里，第 5.6 小时 73 名 Helper 已自主创建 756 个任务，仅 16 名是 Captain——系统从 Lead 派单切换到成员认领。多 Agent 规模化的瓶颈不在模型能力，而在任务可拆分、状态可共享、结果可验证；工程重心会落在任务市场与状态后端，而不是更精巧的 prompt 编排。

MiniMax M4 技术报告里被“2.74T 参数”盖住的信号是：在华为昇腾 950DT 上，单用户 100 TPS 输出时整体吞吐比 GB300 上的 Kimi-K3.1 高 3 倍，靠的是 MSA2 把单 Token KV 显存降 4 倍、MFlashKV 把大部分 KV Cache 卸载到 SSD，Prefill 与 Decode 吞吐分别提升 4.48 倍和 8 倍。国产芯片加国产模型的组合第一次交出可对标的推理吞吐数据，而它的来源是显存工程而非算力堆叠。长上下文的单 Token 成本结构会先在这里被改写。

Cognition 融资 30 亿的另一面是花旗那组数：1.4 万工程师用 Devin 后，部分外包技术工作收回内部，技术供应商支出同比下降 30%，ARR 从 9 亿升到 14 亿，20% 的 Devin 会话已涉及安全。采购决策已从开发者订阅上移到 CIO 的外包预算，衡量指标变成关工单、合 PR 的数量——供应商要证明 ROI，不是补全速度。
<!-- SECTION:insights END -->