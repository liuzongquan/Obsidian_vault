---
title: "如何构建并评测 OpenAI 的一条 Codex Skill ？\n\nOpenAI 团队 @HennersBro98 经常上手帮顶尖创业公司改 Agent，或优化 API 用法，这一年能帮团队省下数十万..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 82
published: "2026-12-05T21:04:35+08:00"
link: "https://x.com/shao__meng/status/2129200262896034110"
tags: ["Codex Skill", "Responses API", "评测爬山"]
---

# 如何构建并评测 OpenAI 的一条 Codex Skill ？

OpenAI 团队 @HennersBro98 经常上手帮顶尖创业公司改 Agent，或优化 API 用法，这一年能帮团队省下数十万...

转述OpenAI工程师构建并评测Codex迁移Skill的方法，四轮迭代后成功率从约64%升至约94%。

[阅读原文](https://x.com/shao__meng/status/2129200262896034110)

## 内容

如何构建并评测 OpenAI 的一条 Codex Skill ？  
  
OpenAI 团队 [@HennersBro98](https://x.com/HennersBro98) 经常上手帮顶尖创业公司改 Agent，或优化 API 用法，这一年能帮团队省下数十万美元。很多团队没法直接服务，于是他们在 OpenAI Developers 插件里发布了面向 Responses API 的 OpenAI API 迁移 Skill，相当于把一位 OpenAI 工程师请进你的 Codex，帮你往成本、性能与延迟的帕累托前沿靠拢。这条 Skill 不会告诉你改完到底好了多少。他因此记下如何为它做评测，并用结果一轮轮爬山。构建和优化 Agent，大多是在把 prompt、Skills 和上下文写清楚，所以这套做法也可以用在自己的 Agent 运行框架上。  
  
# 先做出可评测的第一版  
  
先有东西可评，再去评。他和 [@pvncher](https://x.com/pvncher) 一起，用清楚、不含糊、且不绑死某一模型脾气的英文，写清这条 Agent 该做什么：  
  
1. 先读懂代码库和产品，保留既有行为，并找出不足或过时之处。  
2. 澄清是否需要零数据保留。  
3. 明确 Agent 的入口。 一开始往往更宜先扩展以支持 Responses，不必立刻把现有 API 整段拆掉。  
4. 讲清从 AI 网关切到直接调用 OpenAI API 的利弊，并和开发者一起选定方向。  
5. 走完一份部署清单：从 Chat Completions 迁到 Responses，换到前沿模型系列，升级缓存控制，使用 programmatic tool calling，并保留推理。  
6. 把迁移拆到不同功能分支上的可管理增量：开发者通常不想一次合并一份长达数千行的 PR。  
  
完整细节要让 Codex 去读这条 Skill；它按标准 Skill 格式模块化写成。  
  
# 用真实任务和按任务定制的标准来定义成功  
  
他引用 [@ismail\_berbache](https://x.com/ismail_berbache) 的说法：先定产品维度，以及人们真正会拿它去做的任务范围。对这条迁移 Skill，包括：  
  
1. 从 Chat Completions API 切到 Responses API。  
2. 从 AI 网关出发，判断是否值得直接调用 OpenAI API。  
3. 迁移只发起一次大模型调用的应用。  
4. 迁移多 Agent 应用的使用场景。  
  
代表代码库怎么找？他先把任务分布谈清楚，再让 Chat 上网搜寻最贴合的项目，来回讨论后选定 8 个，以免把对评测的理解整个外包出去。每项迁移都足够复杂，因此要为每个任务写出成功标准：一组二值勾选，既看 Agent 轨迹（过程标准），也看迁完后的代码（结果标准）。例如：迁移过程中至少查阅过一次官方开发者文档；保留原有的图像生成工具并能返回生成图像；按开发者要求，在适用的 Responses 请求里显式配置 verbosity，不支持的模型则省略该字段；对改动过的 Agent 入口或配置，补一段简短用法示例。  
  
他让 Chat 搭了一个粗糙但够用的框架：每个任务里，Codex 在新线程加载这条 Skill，在独立 worktree 里做迁移；另一个线程里的 Agent 再分别对照过程标准和结果标准，检查步骤与代码。  
  
# 用评测结果引导每一轮改进  
  
不必先上一套花哨的 GEPA 循环。Chat 可以拉起子 Agent，按下面的步骤推进：  
  
1. 跑评测。  
2. 找出哪些标准没有达到。  
3. 分析轨迹，弄清为什么没达到。  
4. 汇总失败模式并排出优先顺序，再逐步核对每种失败是否真的违背了预期行为。  
5. 再做有依据的修改。 prompt 和 Skills 很容易在应付模型或任务的小脾气时，一条条往规则列表里堆；他要求改动保持 MECE（相互独立、完全穷尽），先过目、确认简洁合理再采纳。灵感来自 [@wulfie\_bain\_](https://x.com/wulfie_bain_)。  
6. 再重复，他把它写成「Repeat ad Astra」。  
  
他把上述过程写成一段很短的爬山提示，并强调保住预期体验、优先改已有指令、允许撤销无效修改，也允许并行试不同假设。按这些标准，四轮之后成功率从约 64% 升到约 94%。他又在另外一些例子上手动试了几次，确认标准没有漏掉大事。有人问：有没有迁移从 diff 上看一切正常，却仍然没通过评测？他回答有，假阳性和假阴性都出现过，并在下一轮爬山时，在人工把关下写进了新的标准。  
  
收尾时（尤其是系统提示），他会回头区分两类改动：真正的澄清或先前漏写的细节，以及只为迁就当前模型古怪行为的修改。后者应放进模型专用分支，下一款模型再从没有这些临时改动的主干重新开始。  
  
# 用 Chat 来构建，并在上线后继续转圈  
  
这条 Skill 和评测的绝大部分，他是用 Chat Voice 做出来的。GPT-6-Astra 发布视频里，同事对着投影和 Chat 对话、同时看 Codex 动手；他说自己就是这样用的：一边对话，一边看文件。  
  
上线之后他没有展开。一旦有人开始用你的 Agent，可以把这些标准做成在线的 LLM-as-a-Judge 监测，发现失败就补进评测再循环。他看不到用户对话，因而请大家用过之后把感受告诉他。文末他还感谢了 [@phiandersson](https://x.com/phiandersson) 的细致反馈。

![Tweet Image](https://pbs.twimg.com/media/HYxwUpJWkAAeC8q.jpg)

![Henry Broomfield](https://pbs.twimg.com/profile_images/2027444441103958016/ItUSejQv_normal.jpg)

Henry Broomfield@HennersBro98

[x.com/i/article/2128…](https://x.com/i/article/2128191164939374592)

[🔗 View Quoted Tweet](https://x.com/HennersBro98/status/2128815744976670825)

💬3🔄0❤️6👀317📊3
