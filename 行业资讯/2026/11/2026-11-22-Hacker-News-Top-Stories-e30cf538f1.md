---
title: "2026-11-22 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 65
published: "2026-11-22T07:39:12+08:00"
link: "https://supertechfans.com/cn/post/2026-11-22-HackerNews/"
tags: ["Inkling 2 Mini", "循环MoE", "Qwen3.5-27B"]
---

# 2026-11-22 Hacker News Top Stories

HN 新闻聚合：Thinking Machines 发布 264 亿参数循环 MoE 模型 Inkling 2 Mini；另有 Qwen3.5-27B 无梯度自编辑权重论文等条目。

[阅读原文](https://supertechfans.com/cn/post/2026-11-22-HackerNews/)

## 内容

# 2026-11-22 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#2026-11-22-hacker-news-top-stories)

1. Ravi Vakil 提前公开 Alessandro Maria Masullo 的 940 页广义黎曼猜想证明草稿；Brian Conrad 已审阅数月，但发布约八小时后，Vakil 表示已有读者报告论证问题。
2. Thinking Machines 的 Inkling 2 Mini 是总计 264 亿参数的循环 MoE，中间层每 token 运行三遍；官方称典型内存占用约 20GB，DeepSWE v1.1 得分 48.2%。
3. Gilles Chehade 称 Framework 售后未能顺畅处理一台 Laptop 16 的键盘故障；现页已删去大部分经过，只留下要求改善支持并交付可用电脑的说明。
4. Lean 与 Mathlib 社区用独立工具核对命题、用多个检查器验证导出证明，确认 Alpöge 的经典黎曼猜想证明；另有 MIT 核验记录报告检查了 Dirichlet L 函数版本。
5. 一位在华盛顿都会区、有 15 年经验的 C#／.NET／AWS 工程师称，2025 年 1 月离职后一直找不到软件岗位，家庭积蓄只够约四五个月，正在辅导数学并考虑餐饮管理工作。
6. Mani Doraisamy 的 Google Forms 插件因首屏前串行查用户身份而加载 15 秒；他用这个例子说明，开发者应先确定数据、延迟和兼容约束，再交给 AI 实现。
7. 陶哲轩把三项 AI 辅助工作按可读和可审查程度排列：三维 Euler 奇点有可读证明，Navier–Stokes 仍待打磨，广义黎曼猜想初报是巨型 Lean 论证。
8. Science 博客原文未能直接读取；美国陆军公告与美联社报道确认，艾奥瓦州一批不稳定的叠氮化铅处置计划推迟，紧急许可也被法院暂停；争议涉及意外爆炸与铅污染风险。
9. Jiajun Fan 等人的预印本让 Qwen3.5-27B 在无梯度条件下测试并提交自身权重编辑，490 道留出题准确率增加 6.6 个百分点，尚未证明可以持续普遍自我改进。
10. Oscar Molnar 发现 RTL8156B 网卡经 Studio Display XDR 连接时下载约 600 Mbps、直连约 2.2 Gbps；换用能发送更大 USB 突发的 RTL8157 后，测试不再丢帧。

## 1. Ravi Vakil 公布 Masullo 的广义黎曼猜想证明草稿，随后通报发现问题 (Hurried Announcement: Alessandro Masullo GRH) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#1-ravi-vakil-%e5%85%ac%e5%b8%83-masullo-%e7%9a%84%e5%b9%bf%e4%b9%89%e9%bb%8e%e6%9b%bc%e7%8c%9c%e6%83%b3%e8%af%81%e6%98%8e%e8%8d%89%e7%a8%bf%e9%9a%8f%e5%90%8e%e9%80%9a%e6%8a%a5%e5%8f%91%e7%8e%b0%e9%97%ae%e9%a2%98-hurried-announcement-alessandro-masullo-grh)

<https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/>

数学家 Ravi Vakil 宣布，Alessandro Maria Masullo 提交了广义黎曼猜想的拟议证明。按照 Vakil 的说法，这份草稿未使用 AI，Brian Conrad 已仔细阅读数月并提出大量反馈。原计划是继续打磨约一年，在更多同行阅读后再发布；Vakil 改为提前公开现稿，请读者核查和尝试形式化。

附带的 940 页手稿《The Music of the Primes》从阿代尔 θ 函数、轨道分解和迹公式等方向构建论证。这是 Masullo 自己的草稿，与同期公开 Lean 文件的 Levent Alpöge 方案是不同工作。

约八小时后，Vakil 更新说，有多人在不同 AI 模型协助下找到了疑点并联系他。他不对证明策略的正确性作保证，强调所有问题都必须得到解决才能接受该证明。目前的进展是草稿公开并进入复核。

### HN 热度 2378 points | 评论 1150 comments | 投稿者：jasondavies | 发布时间：2026-11-21 02:33:14 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-2378-points--%e8%af%84%e8%ae%ba-1150-comments--%e6%8a%95%e7%a8%bf%e8%80%85jasondavies--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-023314-0800)

<https://news.ycombinator.com/item?id=50579568>

* 有读者认为漫长项目应更早发表阶段性成果，以免其他公开结果抢先定义贡献归属。
* 也有读者认为，重大猜想的未审查论证可能站不住脚，研究者有理由等待同行检查再发布。
* 即使最终有不止一条解题路线，各自提出的有用方法也应得到适当归功。
* 有学界读者欢迎 AI 加快初步审核，认为这可能让作者更敢于公开讨论尚未打磨的工作。
* 直接粘贴模型给出的报错无法替代审稿，还要判断反例是否正确、是否真的击中原论证。
* 两种声称解决广义黎曼猜想的路线都值得按同一严谨标准核查，作者身份或是否用了 AI 不足以作结论。

## 2. Thinking Machines 发布开放权重模型 Inkling 2 Mini (Inkling 2 Mini) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#2-thinking-machines-%e5%8f%91%e5%b8%83%e5%bc%80%e6%94%be%e6%9d%83%e9%87%8d%e6%a8%a1%e5%9e%8b-inkling-2-mini-inkling-2-mini)

<https://thinkingmachines.ai/news/inkling-2-mini/>

Thinking Machines 发布 Inkling 2 Mini 及可变循环的研究版本。标准模型共 264 亿参数，常规激活规模约 34 亿，计入中间层三次循环后，每 token 累计约 54 亿次权重激活。大部分权重使用 NVFP4，末四层用 MXFP8；官方给出的模型内存占用约 20GB，并在 48GB 的 M5 Pro MacBook Pro 上离线演示编写飞行模拟器。发布方列出的 Ollama 支持条件是 Mac 至少 32GB 内存。

发布方报告 DeepSWE v1.1 得分 48.2%、Vals Index v2.2 得分 46.5%；图中解码速度是指定带宽、BF16 和单批次下的理论上限，且不同模型的评测配置有差异。可变循环版在部分推理任务上受益于增加轮次，但事实知识类评测未见同样改善。标准版在多轮聊天和多约束指令评测上也落后于 Qwen3.8-27B。权重发布在 Hugging Face，Tinker 提供推理及微调。

### HN 热度 1361 points | 评论 277 comments | 投稿者：jasondavies | 发布时间：2026-11-21 04:12:19 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1361-points--%e8%af%84%e8%ae%ba-277-comments--%e6%8a%95%e7%a8%bf%e8%80%85jasondavies--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-041219-0800)

<https://news.ycombinator.com/item?id=50581260>

* 对研究循环层作用的人而言，可调轮次的版本本身可能比固定版的跑分更有意思。
* 基准分数很亮眼仍不足以预断实际项目表现，独立测试才能说明能否兑现。
* 量化版本已出现，但小规模激活究竟能在低带宽硬件上跑多快，仍要看实测。
* 有本地用户打算在 AMD 7900 XTX 上对比 Qwen3.8-27B，验证小型 MoE 的解码优势。
* 有读者期待用本地模型同时支持多个代理，但是否可行还取决于各代理的 KV 缓存和有效吞吐。
* 对一些用户而言，在现有笔记本上运行专用模型比依赖大型托管模型更有吸引力。

## 3. Gilles Chehade 批评 Framework Laptop 16 的故障处理流程 (I’ll never buy Framework hardware again) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#3-gilles-chehade-%e6%89%b9%e8%af%84-framework-laptop-16-%e7%9a%84%e6%95%85%e9%9a%9c%e5%a4%84%e7%90%86%e6%b5%81%e7%a8%8b-ill-never-buy-framework-hardware-again)

<https://poolp.org/posts/2026-11-20/ill-never-buy-framework-hardware-again/>

Gilles Chehade 的博客原文现已缩成一段简短说明：他没有预料到文章会在 HN 引起这么大反响，希望 Framework 修好支持流程，并交付他们已经付费购买的可用笔记本。现页未再详述故障经过或处理结局。

检索留存的旧版原文片段显示，作者抱怨的重点是售后流程：不同客服接手后重复索取材料，能复现的诊断已指向键盘，却先更换了另一块部件；后续过程又被地址核验和维修判定拖慢。作者曾表示不再购入新的 Framework 硬件。上述经过是客户一方的陈述，不能据此估计所有机器的故障率，也不能从现页改动推断争议已经解决。

### HN 热度 820 points | 评论 617 comments | 投稿者：unchar1 | 发布时间：2026-11-21 00:06:30 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-820-points--%e8%af%84%e8%ae%ba-617-comments--%e6%8a%95%e7%a8%bf%e8%80%85unchar1--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-000630-0800)

<https://news.ycombinator.com/item?id=50576855>

* 一位 AMD Framework 13 用户说，两年内按需升级的经历很好，愿意再买。
* 有读者喜欢自己买的 Framework 13，却会对给公司工程师批量采购采用更保守的标准。
* 客户基数扩大后，支持体系能不能同步扩容，是小型硬件公司与早期阶段不同的挑战。
* 有消费者倾向在可退货期内尽快要求换整机或退款，以避免一次故障锁进漫长工单。
* 另一位买家报告，重复更换 SSD 没有解决数据损坏，最后才诊断为主板问题。
* 即使是喜欢模块化设计的用户，也希望 Framework 改善质量控制和售后处理。

## 4. Lean 与 Mathlib 社区确认 Alpöge 的经典黎曼猜想形式化证明 (Lean verification of the Riemann Hypothesis) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#4-lean-%e4%b8%8e-mathlib-%e7%a4%be%e5%8c%ba%e7%a1%ae%e8%ae%a4-alp%c3%b6ge-%e7%9a%84%e7%bb%8f%e5%85%b8%e9%bb%8e%e6%9b%bc%e7%8c%9c%e6%83%b3%e5%bd%a2%e5%bc%8f%e5%8c%96%e8%af%81%e6%98%8e-lean-verification-of-the-riemann-hypothesis)

<https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

Lean 和 Mathlib 社区发布联合声明，确认 Levent Alpöge 提交的经典黎曼猜想的形式化陈述与证明均正确。代码库约 1,700 万行，直接依赖 Mathlib。数十人报告编译成功并复现相同的原始证明导出，随后两套工具分别核对提交的定理是否与 Mathlib 中经审核的经典命题一致。

声明还报告，Lean 内核和多种独立检查器验证了不执行源码的证明导出。这样既核对了真正证明的命题，也降低了单个实现或构建流程问题造成误判的风险。联合声明的明确对象是经典黎曼猜想。MIT 的 Andrew Sutherland 另有核验记录，报告更广范围包含 Dirichlet L 函数版本的广义猜想，但并不覆盖任意自守 L 函数。形式化核验与把论证整理成数学家易读、可复用的方法，仍是不同工作。

补充来源：
<https://math.mit.edu/~drew/grh/>

### HN 热度 752 points | 评论 603 comments | 投稿者：g-b-r | 发布时间：2026-11-21 22:36:45 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-752-points--%e8%af%84%e8%ae%ba-603-comments--%e6%8a%95%e7%a8%bf%e8%80%85g-b-r--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-223645-0800)

<https://news.ycombinator.com/item?id=50589618>

* 有人质疑，若多数人无法读懂巨型证明的主线，数学研究能立即从中吸收的方法可能有限。
* 即使暂时没有简明解释，经典猜想成立本身也能解除部分既有条件性结果的前提。
* 新证明可能揭示不同数学工具之间的联系，难点在于从大量形式化步骤中辨认这些联系。
* 独立检查器读取静态导出与运行整个 Lean 项目不同，可把证明核对同源码执行分离。
* 针对内核出错的疑问，有回复指出部分独立检查器本身有相对于集合论的可靠性证明。
* 形式化代码缺乏文档不等于使用外来语言，许多定义和工具已经扎根于数学家熟悉的领域。

## 5. Ask HN：有 15 年经验的美国工程师失业近两年，求重返职场建议 (Ask HN: I have been unemployed for 2y. 15 years of experience, US. What to do?) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#5-ask-hn%e6%9c%89-15-%e5%b9%b4%e7%bb%8f%e9%aa%8c%e7%9a%84%e7%be%8e%e5%9b%bd%e5%b7%a5%e7%a8%8b%e5%b8%88%e5%a4%b1%e4%b8%9a%e8%bf%91%e4%b8%a4%e5%b9%b4%e6%b1%82%e9%87%8d%e8%bf%94%e8%81%8c%e5%9c%ba%e5%bb%ba%e8%ae%ae-ask-hn-i-have-been-unemployed-for-2y-15-years-of-experience-us-what-to-do)

<https://news.ycombinator.com/item?id=50583761>

发帖人在美国华盛顿都会区工作过，在大型和中型公司累计约 15 年软件工程经验。他说，2025 年 1 月得知前雇主准备裁员后主动离职，在那家保险科技公司此前工作近四年。此后接近两年找不到软件工程工作，家庭积蓄约够四到五个月。他正在做数学辅导，也可能接一份披萨店经理的工作。

他仍能使用 C#、.NET 和 AWS，并称学习了 AI 工具，但担心招聘人员看到履历空档就不再往下看。他请社区提供重回工程岗位的思路，也愿意听技术相邻或完全不同、收入可接受的职业路径。帖子是个人求助，没有提供足以判断整个就业市场的统计数据。

### HN 热度 588 points | 评论 645 comments | 投稿者：LetThingsBeDiff | 发布时间：2026-11-21 07:18:32 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-588-points--%e8%af%84%e8%ae%ba-645-comments--%e6%8a%95%e7%a8%bf%e8%80%85letthingsbediff--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-071832-0800)

<https://news.ycombinator.com/item?id=50583761>

* 有人通过参加已久的邮件列表收到团队邀约，认为专业社区是公开招聘网站以外的渠道。
* 反复向不合适的公开岗位海投可能消耗大量时间，应该重新评估招聘信息来源的质量。
* 有工程师用真实的小型咨询项目维持业务活动，给简历补充可核验的交付。
* 发帖人回应，自己尝试过咨询路径，但招聘人员仍会追问具体客户与做过的项目。
* 在现金储备所剩不多的情况下，做一款结果难以预料的产品可能不适合作为主要生计方案。
* 有转向内部 IT 的读者认为，职责和收入有所变化，但这类岗位可以先恢复就业。
* 发帖人说工作地点不能随意改变，家庭、住房和当地人脉都是求职建议需要考虑的限制。

## 6. Mani Doraisamy：AI 写代码时，开发者更需要做架构取舍 (We promoted developers into architects without informing them) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#6-mani-doraisamyai-%e5%86%99%e4%bb%a3%e7%a0%81%e6%97%b6%e5%bc%80%e5%8f%91%e8%80%85%e6%9b%b4%e9%9c%80%e8%a6%81%e5%81%9a%e6%9e%b6%e6%9e%84%e5%8f%96%e8%88%8d-we-promoted-developers-into-architects-without-informing-them)

<https://manidoraisamy.com/developer-to-architect.html>

Mani Doraisamy 排查一个 Google Forms 插件，发现 AI 生成的安装日志依次尝试读取用户邮箱、用户 ID，然后才记录未知用户。看起来每一步只有一行，背后却会触发多次 Google API 调用，而且日志在欢迎页出现前同步执行，使静态欢迎页耗时约 15 秒。

作者选择只记录安装时间、尽早显示欢迎页，并向市场同事说明安装事件不能直接用来发送跟进邮件。他据此主张，开发者要质疑需求、设计数据模型，决定性能、安全和兼容性的取舍；涉及架构变化时，应让工具先征得同意，再写实现。

原文将这种责任比作不声不响的升职。这是作者对分工变化的判断，不能从单次故障得出编码岗位将消失；增补中他也承认优秀开发者早就做架构，脱离实现与调试的设计容易失真。

### HN 热度 575 points | 评论 308 comments | 投稿者：QueensGambit | 发布时间：2026-11-21 02:17:51 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-575-points--%e8%af%84%e8%ae%ba-308-comments--%e6%8a%95%e7%a8%bf%e8%80%85queensgambit--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-021751-0800)

<https://news.ycombinator.com/item?id=50579331>

* 反对升职比喻的人认为，理解系统和做架构取舍原本就是开发者工作的一部分。
* 一位读者说，给资深工程师自主权本来就意味着要求其判断目标和办法，而非逐字执行工单。
* 有人把职责变化理解为兼任产品、架构和测试，却没有相应加薪。
* 离开实现只画架构图的角色和兼顾实际交付的工程师，应按贡献而非头衔区分。
* 有读者认为明确把速度和安全性列为约束后，也可以让模型寻找局部改进。
* 反对者指出，反复改善局部指标未必能跳出不合适的设计，架构常要先重新决定目标和取舍。
* 一位使用者把日常工作形容为管理 AI 的偏好，例如删掉过重、调试后不再需要的日志设施。

## 7. 陶哲轩梳理无外力流体奇点与广义黎曼猜想三项进展 (Unforced Navier-Stokes Singularity and the Generalized Riemann Hypothesis) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#7-%e9%99%b6%e5%93%b2%e8%bd%a9%e6%a2%b3%e7%90%86%e6%97%a0%e5%a4%96%e5%8a%9b%e6%b5%81%e4%bd%93%e5%a5%87%e7%82%b9%e4%b8%8e%e5%b9%bf%e4%b9%89%e9%bb%8e%e6%9b%bc%e7%8c%9c%e6%83%b3%e4%b8%89%e9%a1%b9%e8%bf%9b%e5%b1%95-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis)

<https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/>

陶哲轩在 11 月 20 日的博客里区分了三项进展的成熟度。Levent Alpöge、Tristan Buckmaster 和 Matei Coiculescu 在 AI 大量协助下给出了三维无外力不可压缩 Euler 方程有限时间爆破的可读证明，另有 Lean 形式化。

Alpöge 和 Buckmaster 也就三维无外力不可压缩 Navier–Stokes 方程给出有限时间爆破论证。陶指出，该文策略大致清楚：先数值构造近似的离散自相似解，再用严格扰动论得到精确解，但正式、可供同行阅读的写法还要整理。两条结果针对的方程和条件不同，不宜混为一个通用的流体结论。

第三项是 Alpöge 使用内部模型得到的广义黎曼猜想巨型 Lean 证明。陶说，初步来看用到 Langlands 纲领和算术几何中的工具，提炼策略需要时间。这是发文时对材料状态的梳理；之后对经典黎曼猜想的联合核验见本期第 4 篇。

### HN 热度 533 points | 评论 237 comments | 投稿者：archon1410 | 发布时间：2026-11-21 01:21:36 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-533-points--%e8%af%84%e8%ae%ba-237-comments--%e6%8a%95%e7%a8%bf%e8%80%85archon1410--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-012136-0800)

<https://news.ycombinator.com/item?id=50578358>

* 有读者提醒，此篇是陶哲轩本人撰写的进展梳理，不要当成其博客上的客座文章。
* 部分读者希望文章多解释结果的重要性，简短的审慎公告没有回答非专业读者的全部问题。
* 讨论提出一个开放问题：模型能否创造新的数学抽象，还是主要在既有概念上加快组合与验证。
* 巨型代码库通过构建还不够，核验还需证明被检查的正是原问题的形式化陈述。
* 有人认为数学特别适合可自动验真的反馈，不能直接把其中的模型成绩外推到难以自动检验的领域。
* 有读者将大规模推导和人类可理解性视为两条不同的研究进展，两者未必同步。

## 8. 美国陆军推迟处置艾奥瓦州退化叠氮化铅，许可遭法院暂停 (Detonating a pile of lead azide) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#8-%e7%be%8e%e5%9b%bd%e9%99%86%e5%86%9b%e6%8e%a8%e8%bf%9f%e5%a4%84%e7%bd%ae%e8%89%be%e5%a5%a5%e7%93%a6%e5%b7%9e%e9%80%80%e5%8c%96%e5%8f%a0%e6%b0%ae%e5%8c%96%e9%93%85%e8%ae%b8%e5%8f%af%e9%81%ad%e6%b3%95%e9%99%a2%e6%9a%82%e5%81%9c-detonating-a-pile-of-lead-azide)

<https://www.science.org/content/blog-post/detonating-huge-pile-lead-azide-really>

Science 原链接返回访问限制，无法核验 Derek Lowe 博客的完整正文，保留原排名。以下补充背景依据美国陆军公开公告及美联社报道，不作为原文摘要。

陆军称，2026 年 3 月在艾奥瓦州米德尔敦的弹药厂发现一批正在劣化的叠氮化铅，认为现状有意外爆炸风险，原定的处置已从 11 月 20 日推迟至 23 日。美联社另报道，联邦上诉法院已暂停环保部门签发的紧急许可，实际能否执行仍有变数。争议在于怎么权衡不处理的安全风险，与处置可能造成的含铅颗粒扩散及环境风险；相关处置尚不能写成已经发生。

补充来源：
<https://www.army.mil/article/296926/postponed_lead_azide_detonation>
<https://apnews.com/article/5003c57090dd0d244a5113c232ea8fbf>

### HN 热度 486 points | 评论 319 comments | 投稿者：beginning\_end | 发布时间：2026-11-21 21:23:14 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-486-points--%e8%af%84%e8%ae%ba-319-comments--%e6%8a%95%e7%a8%bf%e8%80%85beginning_end--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-212314-0800)

<https://news.ycombinator.com/item?id=50588982>

* 有读者此前难以理解这个事件，认为 Derek Lowe 的文章帮助梳理了争议背景。
* 也有人读完仍有疑问，尤其难以判断事件接下来会怎样发展。
* 可以认为当下某种处置方案的风险较低，同时追问库存为何会被管理到这种地步。
* 一条讨论把问题放到大型组织的长期管理中，指出人员和知识交接失败可能积累多年才引发事故。
* 有回复把社区风险与设施周边的居住分布联系起来，认为不同人群承担风险的机会并不相同。
* 有人反对在缺少当初决策背景时就否定任何库存，主张分开评估最初用途与后续管理。

## 9. Qwen3.5-27B 在实验中自行编辑权重，留出题准确率提高 6.6 个百分点 (Language Models Can Rewrite Their Own Weights) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#9-qwen35-27b-%e5%9c%a8%e5%ae%9e%e9%aa%8c%e4%b8%ad%e8%87%aa%e8%a1%8c%e7%bc%96%e8%be%91%e6%9d%83%e9%87%8d%e7%95%99%e5%87%ba%e9%a2%98%e5%87%86%e7%a1%ae%e7%8e%87%e6%8f%90%e9%ab%98-66-%e4%b8%aa%e7%99%be%e5%88%86%e7%82%b9-language-models-can-rewrite-their-own-weights)

<https://arxiv.org/abs/2611.21885>

预印本让 Qwen3.5 系列模型在特设评估环境中读取权重与部分内部状态，观察已评分的答案，并使用工具对编辑前后的自身做配对测试。模型提出并执行权重编辑，不使用反向传播或梯度优化；与只改提示不同，接受的变更保留在权重中，后续答题不必重新执行编辑流程。

在作者预先规定的 490 道留出题上，27B 模型选出的编辑令准确率提高 6.6 个百分点。八轮连续实验允许撤销不佳的编辑，模型在五轮撤回变更；另一个实验中，它修复了人工损坏的副本，在留出图像任务上恢复到原模型准确率的 83%。同系列 2B 未作编辑，4B 与 9B 的编辑反而破坏了可用性。

作者把这一工作视为通往递归自我改进的一步，但结果来自特定模型家族、任务和工具环境，并不表示部署中的模型会自行升级，或能在长期连续编辑后保持其他能力。

### HN 热度 477 points | 评论 141 comments | 投稿者：lwhsiao | 发布时间：2026-11-21 00:29:06 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-477-points--%e8%af%84%e8%ae%ba-141-comments--%e6%8a%95%e7%a8%bf%e8%80%85lwhsiao--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-002906-0800)

<https://news.ycombinator.com/item?id=50577265>

* 有人追问，无梯度优化与无训练是否是同一件事，因为模型显然利用了练习题及评分来筛选变更。
* 有读者指出，减少推理触及 token 上限带来的提升，不能直接等同于增加广泛的推理能力。
* 能生成脚本做有限的权重微调很有启发，但不代表模型理解每个被改权重的语义。
* 对持续改进的主张，有读者希望看到更长实验序列以及跨规模的规律。
* 除后续单次推理开销外，还要计算寻找、测试和验证编辑的成本。
* 有人建议分别评测模型的自编辑能力，而不是用一项任务上的效果来替代整体评价。

## 10. Studio Display XDR 转接路径让 2.5G 宽带下载只剩约 600 Mbps (My monitor was cutting my download speed by 75%) [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#10-studio-display-xdr-%e8%bd%ac%e6%8e%a5%e8%b7%af%e5%be%84%e8%ae%a9-25g-%e5%ae%bd%e5%b8%a6%e4%b8%8b%e8%bd%bd%e5%8f%aa%e5%89%a9%e7%ba%a6-600-mbps-my-monitor-was-cutting-my-download-speed-by-75)

<https://blog.tymscar.com/posts/studiodisplayethernet/>

Oscar Molnar 的 2.5 Gbps 对称宽带经 Studio Display XDR 的 USB 集线链路接入 UGREEN 2.5G 网卡后，下载约 600 Mbps，上传却仍约 2.4 Gbps。同一适配器直连 Mac，互联网测速下载约 2.2 Gbps，本地测试也恢复到约 2.3 Gbps。更换 Realtek 驱动将下载提高到约 1.1 Gbps，启用交换侧流量控制则到约 2 Gbps，但作者不愿让它长期影响其他设备延迟。

他随后用稳定速率的 UDP 测试和适配器计数器，发现经显示器进入 Mac 的接收速率在约每秒 16.8 万帧处见顶。按作者解释，RTL8156B 每次发送四个 USB 数据包后要等待主机回应，集线链路的额外等待降低了实际吞吐，导致网卡接收缓冲溢出。支持每次八包且链路更快的 RTL8157 在同一套测试中没有丢帧。

这解释的是该显示器、USB 路径和两款网卡的组合现象，不能用来判断所有显示器或扩展坞的以太网性能。

### HN 热度 441 points | 评论 218 comments | 投稿者：soheilpro | 发布时间：2026-11-21 18:36:32 +08:00 [#](https://supertechfans.com/cn/post/2026-11-22-HackerNews/#hn-%e7%83%ad%e5%ba%a6-441-points--%e8%af%84%e8%ae%ba-218-comments--%e6%8a%95%e7%a8%bf%e8%80%85soheilpro--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-21-183632-0800)

<https://news.ycombinator.com/item?id=50587875>

* 有回复把瓶颈归结为带宽时延积：额外往返延迟让每次确认之前允许发送的数据量不够。
* 仅扩大缓存并不会提高稳态排空速率，每次确认前能送出的数据更多才会改变吞吐上限。
* 有人区分此处的溢出丢帧与典型缓冲膨胀，后者通常指过深队列导致排队延迟。
* 标题容易让人只怪显示器，真正应比较的是适配器与中间集线链路的组合。
* 一位处理过宽带报障的读者建议先隔离用户端设备，避免把转接链路的问题归给运营商。
* 另一位用户遇到过相似症状，报告开启流量控制缓解了问题，但仍在追查链路原因。
