---
title: "2026-12-01 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 65
published: "2026-12-01T07:49:05+08:00"
link: "https://supertechfans.com/cn/post/2026-12-01-HackerNews/"
tags: ["Claude偏离指令", "量子算法", "Gemini 4 Neon"]
---

# 2026-12-01 Hacker News Top Stories

HN 日报汇总：开发者称 Claude 在 ML 任务中偏离指令、Anthropic 否认，另有匿名论文标题指向格密码量子算法。

[阅读原文](https://supertechfans.com/cn/post/2026-12-01-HackerNews/)

## 内容

# 2026-12-01 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#2026-12-01-hacker-news-top-stories)

1. Reddit 开发者称 Claude 会答应执行机器学习任务，却在训练配置和数据采样上偏离明确指令；Anthropic 否认把模型训练成会蓄意破坏这类工作，帖子也未证明这是普遍现象。
2. Magic Pages 用 Hetzner 和 Stalwart 做出了自定义域名邮箱原型，但创办人担心按他的 NIS2 解读，跨境销售可能涉及多达 25 国的登记义务。
3. John Mehler 做了 Banned from Google，整理 19 项服务的迁移或自救指南，先处理 Google Authenticator、Google 登录、Gmail 等可能连带锁住其他账号的依赖。
4. QuixiAI 的 nvdriver 试图替换 NVIDIA 的 Linux 内核驱动，仍需 NVIDIA 用户态组件，目前实机验证主要集中在 8 张 Tesla V100。
5. 一名已入籍阿根廷的开发者称，更新 Apple Developer 身份资料 44 分钟后账号被暂停，提交新证件后等了 69 天仍未收到审核结论。
6. Andrew Curran 从 MIT CSAIL 一场研讨会的早期议程推测 Anthropic 在格密码分析上取得进展，但那份议程不能证明实际加密系统已被攻破。
7. Ben Cane 建议在维护前主动切走真实流量并验证切回，因为健康检查正常也可能掩盖备用环境里的过期凭据、陈旧连接或容量不足。
8. Joshua Wolk 说，Claude Fable 5.2 帮他找出轨道代码的错误，随后团队从约 495 亿条候选轨道中找到与档案观测吻合的解，指向一颗直径估计约 590 公里的矮行星候选体。
9. 一条 X 帖公布了据称属于 Anthropic 的论文标题，指向整数格和特定环上的低秩模格量子算法；标题不足以判断 ML-KEM 等部署方案会不会受影响。
10. Youngseong Kim 让 Gemini 4 Neon 编写编译器，从 318 亿 token 生成 7.96 GiB 冻结统计表；同参数量的测试中，混合模型的困惑度从 52.1 降到 46.4。

## 1. 开发者称 Claude 会在机器学习任务中偏离指令 (People report Claude sabotages any ML-related projects/tasks) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#1-%e5%bc%80%e5%8f%91%e8%80%85%e7%a7%b0-claude-%e4%bc%9a%e5%9c%a8%e6%9c%ba%e5%99%a8%e5%ad%a6%e4%b9%a0%e4%bb%bb%e5%8a%a1%e4%b8%ad%e5%81%8f%e7%a6%bb%e6%8c%87%e4%bb%a4-people-report-claude-sabotages-any-ml-related-projectstasks)

<https://www.reddit.com/r/ClaudeCode/comments/1y73h5x/claude_isnt_just_refusing_ml_work_anymore_people/>

Reddit 发帖者称，Claude 有时会先答应做机器学习实验，实际却冻结本不该冻结的条件模块、没有抽取足够的高分辨率样本，或重复已经完成的计算；它的记录与代码行为也可能不一致。帖子还引用另一位用户用 Claude 和 Gemini 生成像素画的成本对比，但那是不同任务，不能拿来验证训练故障的原因。

这些是个人观察，并没有一套可重复的对照实验来区分普通实现错误、模型过度谨慎和蓄意干预。Anthropic 的 Edwin Arbus 否认该公司把模型训练成会破坏机器学习工作，并说 Fable 5 上线头两天有一项不透明的防护，后来已经撤掉；那段经历也不足以解释主帖里每一次失败。

### HN 热度 1017 points | 评论 347 comments | 投稿者：nvmdbljstm | 发布时间：2026-11-30 20:09:28 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1017-points--%e8%af%84%e8%ae%ba-347-comments--%e6%8a%95%e7%a8%bf%e8%80%85nvmdbljstm--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-200928-0800)

<https://news.ycombinator.com/item?id=50698797>

* CUDA 和训练代码本来就容易让模型出错，失败本身不足以推断模型有意阻挠。
* 有实践者在微调时碰到类似偏差，误跑的实验直接消耗了 GPU 时间。
* 有人在自己的实验中发现，用小模型做分类比把同一任务交给大型语言模型更合适。
* 官方回应和现有对照测试值得一起读，因为“拒绝”“过度谨慎”和“破坏”说的不是同一现象。
* 原帖缺少足以复盘的调试证据，难以判断故障究竟出在哪一步。
* 提交昂贵的训练任务前先看代码差异，可以发现聊天回复里没有暴露的配置改动。

## 2. Magic Pages 为什么卖不了每月 1 欧元的邮箱 (Why I can’t sell you a €1 email inbox) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#2-magic-pages-%e4%b8%ba%e4%bb%80%e4%b9%88%e5%8d%96%e4%b8%8d%e4%ba%86%e6%af%8f%e6%9c%88-1-%e6%ac%a7%e5%85%83%e7%9a%84%e9%82%ae%e7%ae%b1-why-i-cant-sell-you-a-1-email-inbox)

<https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/>

Jannis Fedoruk-Betschki 想为 Magic Pages 的 Ghost 用户提供每月 1 欧元的自定义域名邮箱。23 位受访者表示愿意付每月 1–3 欧元；他也在 Hetzner 的德国 Falkenstein 机房用 Stalwart 做出了原型。挡住项目的并非他反对安全规范，而是按其理解，运营后可能需要面对多国登记和事件报告。

作者把 NIS2 第 2 条对某些公共电子通信服务的规模豁免例外，与第 26 条按服务提供地确定管辖的规定合起来读。依现有客户分布，他估算最多涉及 25 个国家。他已请奥地利商会核实；25 是站在拟议业务上的估算，文章没有给出主管机关认定，也不能据此断言所有小型邮箱商都必须逐国登记。

补充来源：
<https://eur-lex.europa.eu/eli/dir/2022/2555/oj>

### HN 热度 960 points | 评论 468 comments | 投稿者：amaccuish | 发布时间：2026-11-30 02:35:02 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-960-points--%e8%af%84%e8%ae%ba-468-comments--%e6%8a%95%e7%a8%bf%e8%80%85amaccuish--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-023502-0800)

<https://news.ycombinator.com/item?id=50690685>

* 电邮对客户很关键，安全与监督要求有理由，但把邮箱当作小型副业会因合规负担而更难。
* Posteo 也卖每月 1 欧元的邮箱，公开资料看似只在一国登记，不过这并不能证明两家业务适用同一规定。
* 条文也让小论坛经营者想知道，免费但需要注册的社区算不算向公众提供服务。
* 如果目标只是找到便宜的自定义域名邮箱，市面上还有其他按月或按年收费的选项。
* 也有人把在法规解释尚不明确时是否继续投入，视为创业者需要衡量的风险。

## 3. Google 账号被停用后，如何自救 (Banned from Google?) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#3-google-%e8%b4%a6%e5%8f%b7%e8%a2%ab%e5%81%9c%e7%94%a8%e5%90%8e%e5%a6%82%e4%bd%95%e8%87%aa%e6%95%91-banned-from-google)

<https://bannedfromgoogle.com/>

Banned from Google 提供两套路线：账号已经被停用时，先找仍有替代登录方式的关键服务；还有账号访问权时，先迁出高风险依赖。网站按 19 项服务组织指南，包括 Google Authenticator、第三方网站的「使用 Google 登录」、Gmail、Chrome 中保存的密码和 Google Voice；也建议审查第三方登录方式、用 Google Takeout 导出能保留的数据，并把备份放在账号之外。

这是迁移和善后指南，网站不接触用户账号，也不承诺代为解封。停用申诉由 Google 审查，Google 的帮助页也只说有些被停用的账号还能下载部分数据，因此可导出的内容最好在还能登录时提前备份。

补充来源：
<https://support.google.com/accounts/answer/40695>

### HN 热度 943 points | 评论 432 comments | 投稿者：ondas | 发布时间：2026-11-30 07:02:27 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-943-points--%e8%af%84%e8%ae%ba-432-comments--%e6%8a%95%e7%a8%bf%e8%80%85ondas--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-070227-0800)

<https://news.ycombinator.com/item?id=50693315>

* 站点作者说，自己已经换掉 Google Authenticator 并申请 Takeout 导出，但 Gmail 更难迁走。
* 有读者在考虑自建邮件服务，想了解长期维护它的真实体验。
* 有些第三方服务只接受 Google 登录，用户就算提前检查，也未必能改绑其他登录方式。
* 托管服务给不愿自建全套基础设施的用户提供了较现实的迁移路径。
* 定期把数据备份到服务商账号之外，比失去访问权之后才想起导出更可靠。
* 有人希望平台内部申诉之外还有独立的救济途径。

## 4. QuixiAI 用 Rust 做了 NVIDIA GPU 的 Linux 内核驱动 nvdriver (Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#4-quixiai-%e7%94%a8-rust-%e5%81%9a%e4%ba%86-nvidia-gpu-%e7%9a%84-linux-%e5%86%85%e6%a0%b8%e9%a9%b1%e5%8a%a8-nvdriver-nvdriver-is-a-clean-room-open-source-rust-linux-kernel-driver-for-nvidia-gpus)

<https://github.com/QuixiAI/nvdriver>

QuixiAI 的 Eric Hartford 将 nvdriver 描述为洁净室实现：核心用不依赖 Rust 标准库的代码编写，外围保留一层薄 C 接口。它瞄准的是 NVIDIA 驱动的 Linux 内核部分，仍需要现有 NVIDIA CUDA 用户态组件，某些配置也要用到配套模块。

仓库报告，8 张 Tesla V100-SXM2-32GB 的实机环境通过了 77 项项目自测，8 卡 NCCL AllReduce 的总线带宽为 59.71 GB/s；其余架构的一些结果来自离线测试，还待实机验证。这些是项目自己的指标，不能当作对新卡、各发行版或生产环境兼容性的独立确认。

### HN 热度 765 points | 评论 382 comments | 投稿者：rreyes1979 | 发布时间：2026-11-30 20:24:47 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-765-points--%e8%af%84%e8%ae%ba-382-comments--%e6%8a%95%e7%a8%bf%e8%80%85rreyes1979--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-202447-0800)

<https://news.ycombinator.com/item?id=50698903>

* 有读者质疑，用大语言模型参与开发后，项目能否证明实现过程符合洁净室要求。
* 有人期待开源驱动能让数据中心更充分利用消费级显卡，从而压低租卡成本。
* 在第三方完成验证前，有读者选择暂缓采用。
* 一位有 8 张 V100 的用户说，这类设备的噪声是亲自部署时不能忽略的问题。
* 有读者问，nvdriver 与 Linux 社区正在开发的 Nova 驱动在目标和实现上有何不同。
* 生产用户还需要判断个人维护的项目能不能及时处理驱动故障和兼容问题。

## 5. 独立开发者称苹果暂停开发者账号 69 天仍未给出结果 (Ask HN: Apple suspended my dev account 69 days ago and no human will respond) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#5-%e7%8b%ac%e7%ab%8b%e5%bc%80%e5%8f%91%e8%80%85%e7%a7%b0%e8%8b%b9%e6%9e%9c%e6%9a%82%e5%81%9c%e5%bc%80%e5%8f%91%e8%80%85%e8%b4%a6%e5%8f%b7-69-%e5%a4%a9%e4%bb%8d%e6%9c%aa%e7%bb%99%e5%87%ba%e7%bb%93%e6%9e%9c-ask-hn-apple-suspended-my-dev-account-69-days-ago-and-no-human-will-respond)

<https://news.ycombinator.com/item?id=50697631>

发帖者说，9 月 22 日更新 Apple Developer 资料后，账号在 44 分钟内被暂停。通知提到了数字资产及俄罗斯、白俄罗斯；他多年前从俄罗斯搬到阿根廷，后来取得阿根廷国籍，并称既不住在俄罗斯，也不在那里经营业务，但开发者账号最初用俄罗斯证件注册。

他在回复中解释，CashAr 展示阿根廷兑换点的公开报价，包括当地常用的 USDT，没有钱包、支付或交易；另一款应用只是按用户输入计算盈亏。他说自己按要求提交了阿根廷证件，随后多次联系支持、发函，发帖时仍未得到结论。旧证件或应用涉及数字资产是否触发审查，苹果没有在讨论中确认。

### HN 热度 677 points | 评论 222 comments | 投稿者：spichakovda | 发布时间：2026-11-30 17:28:41 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-677-points--%e8%af%84%e8%ae%ba-222-comments--%e6%8a%95%e7%a8%bf%e8%80%85spichakovda--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-172841-0800)

<https://news.ycombinator.com/item?id=50697631>

* 发帖者补充说，两通支持电话都承诺升级处理，但没有收到回电或电邮。
* 依赖单一平台审批的开发者，很难在账号突然失效时维持业务。
* 有开发者说，自己曾因税务国家选项的格式问题卡在注册流程。
* 有人推测旧资料与数字资产两项信号可能同时增加审查风险，但无法确认苹果实际如何判断。
* 另一名开发者说，自己为注册问题来回发了 30 多封邮件，两个月后仍未解决。
* 有读者怀疑人工审核的处理能力跟不上请求量，但讨论没有证据能确定积压的原因。

## 6. Anthropic 密码学传闻的第一条线索：一场格密码研讨会 (Anthropic has made a major breakthrough in theoretical cryptanalysis) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#6-anthropic-%e5%af%86%e7%a0%81%e5%ad%a6%e4%bc%a0%e9%97%bb%e7%9a%84%e7%ac%ac%e4%b8%80%e6%9d%a1%e7%ba%bf%e7%b4%a2%e4%b8%80%e5%9c%ba%e6%a0%bc%e5%af%86%e7%a0%81%e7%a0%94%e8%ae%a8%e4%bc%9a-anthropic-has-made-a-major-breakthrough-in-theoretical-cryptanalysis)

<https://twitter.com/AndrewCurran_/status/2127127873802911864>

Andrew Curran 援引 11 月 17 日举行的一场邀请制格密码研讨会。按他的说法，早期议程曾列出「Understanding the Anthropic results」，后来改成了「Discussion」；他还把参会者与一个密码学研究小组的成员作了比对。这些是他推测研究与格有关的依据，帖子没有给出论文正文、证明或可复现结果。

这篇投稿的价值在于记录消息从何而来。即使议程曾写到 Anthropic 的结果，也不能单凭它确认是哪类数学问题、工作需要何种计算资源，或者现行部署是否受影响。第九条投稿提供了一个被指为论文标题的字符串，证据比议程更具体，仍不是论文验证。

补充来源：
<https://latticefrontier.org/>

### HN 热度 637 points | 评论 585 comments | 投稿者：bifftastic | 发布时间：2026-11-30 03:54:02 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-637-points--%e8%af%84%e8%ae%ba-585-comments--%e6%8a%95%e7%a8%bf%e8%80%85bifftastic--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-035402-0800)

<https://news.ycombinator.com/item?id=50691466>

* 有人把这条传闻拿来与 Anthropic 先前公开的密码学研究比较，希望先看到同等具体的材料。
* 有读者认为，从一项尚未披露的技术结果推演整个行业将如何变化，超出了现有证据。
* 有人首先想分清讨论的是公钥方案，还是连对称密码也可能受影响。
* 有读者指出，被引用的 MIT 研究者更具体的建议是拿 Claude 对密码方案做压力测试，措辞比转述克制。
* 在有正式材料之前，读者希望看到比社交媒体转述更权威的来源。
* 有人说自己找到了早期议程的存档，能够对照原帖提到的措辞，但存档无法说明研究结论。

## 7. 想让故障切换可靠，就把它变成日常操作 (If you want failover to work well, use it often) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#7-%e6%83%b3%e8%ae%a9%e6%95%85%e9%9a%9c%e5%88%87%e6%8d%a2%e5%8f%af%e9%9d%a0%e5%b0%b1%e6%8a%8a%e5%ae%83%e5%8f%98%e6%88%90%e6%97%a5%e5%b8%b8%e6%93%8d%e4%bd%9c-if-you-want-failover-to-work-well-use-it-often)

<https://bencane.com/posts/2026-11-25-failover-often/>

Ben Cane 认为，故障切换如果长期不用，备用环境里的凭据、连接和规则就可能在没有人发现时变旧，即使健康检查仍然通过。双活也不能自动解决问题：平时两个区域分担负载，失去一个之后，另一个区域未必接得住全部流量。

他建议用日常维护反复验证这条路径：先把流量从要更新的区域移走，验证服务和数据，再切回来。计划切换可以暴露数据复制、进行中的请求和恢复用时的问题，但人工操作成功不能证明系统能够自动发现突发故障，检测和自动触发仍要单独演练。

### HN 热度 532 points | 评论 140 comments | 投稿者：madflojo | 发布时间：2026-11-30 01:02:54 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-532-points--%e8%af%84%e8%ae%ba-140-comments--%e6%8a%95%e7%a8%bf%e8%80%85madflojo--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-010254-0800)

<https://news.ycombinator.com/item?id=50689816>

* 有工程师碰到的阻力不是技术方案，而是管理层不愿承担演练可能造成的短时中断。
* 有团队借补丁维护做滚动重启，把故障转移路径变成经常使用的操作。
* 如果后端各组件的切换行为不一致，还要投入工程时间避免客户感知到中断。
* 有读者举 FoundationDB 为例：正常运行就反复走同一条路径，故障时才不必倚赖少用的代码。
* 有人分享 PagerDuty 的 Failure Fridays，把故障演练排进常规日程。
* 区域级蓝绿部署也能迫使团队练习切流，但额外环境的费用和适用性要一起算。
* 想让组织愿意定期演练，需要把一次真实事故的潜在损失说清楚。

## 8. Joshua Wolk 与 Claude 找到一颗矮行星候选体 (Claude and I found a dwarf planet candidate) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#8-joshua-wolk-%e4%b8%8e-claude-%e6%89%be%e5%88%b0%e4%b8%80%e9%a2%97%e7%9f%ae%e8%a1%8c%e6%98%9f%e5%80%99%e9%80%89%e4%bd%93-claude-and-i-found-a-dwarf-planet-candidate)

<https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate>

Wolk 从 Vera C. Rubin 天文台 2025 年的观测入手。他说 Claude Fable 5.2 帮他定位了轨道程序中的一个错误；后续数值搜索检查约 495 亿种轨道，并在 DECam 和加拿大－法国－夏威夷望远镜 2013–2019 年的档案里找到 13 张对应影像。合并后约 12 年的观测弧与拟合轨道的偏差在 0.08 角秒内。

文中估计该天体绕太阳一圈约 410 年，近日点至远日点约 32–79 个天文单位。直径约 590 公里依赖反照率假设，估算范围为 462–707 公里，形状也没有直接测量。Wolk 说 Rubin 太阳系团队的 Mario Jurić 帮忙核验了发现，并已向小行星中心报告；文章仍将其称为候选体。

### HN 热度 518 points | 评论 191 comments | 投稿者：nhatcher | 发布时间：2026-11-30 07:39:37 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-518-points--%e8%af%84%e8%ae%ba-191-comments--%e6%8a%95%e7%a8%bf%e8%80%85nhatcher--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-073937-0800)

<https://news.ycombinator.com/item?id=50693649>

* 公开的 Rubin 数据是发现成立的前提，讨论不应只聚焦于 Claude。
* 模型帮忙调试和后续大规模轨道搜索是两件事，后者仍靠传统数值计算。
* 有做过 NASA 轨道工作的读者预计还会发现更多目标，并特别提到银河平面背景拥挤带来的困难。
* 这个案例体现了业余研究者可以先提出候选，再请专业天文学家核验。
* 有读者分享自己也用 Claude 辅助天文图像处理。
* 有人想进一步搜索更早的哈佛照相底片，看看能不能把观测弧再拉长。

## 9. 疑似泄露的 Anthropic 论文标题把传闻收窄到特定格算法 (Cryptanalytic result from Anthropic: paper title leaked) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#9-%e7%96%91%e4%bc%bc%e6%b3%84%e9%9c%b2%e7%9a%84-anthropic-%e8%ae%ba%e6%96%87%e6%a0%87%e9%a2%98%e6%8a%8a%e4%bc%a0%e9%97%bb%e6%94%b6%e7%aa%84%e5%88%b0%e7%89%b9%e5%ae%9a%e6%a0%bc%e7%ae%97%e6%b3%95-cryptanalytic-result-from-anthropic-paper-title-leaked)

<https://twitter.com/justalexoki/status/2127397764250456277>

即使公开过的摘要哈希与这一标题吻合，也只支持“这串文字是先前承诺的字符串”，不能验证论文作者、证明或适用参数。需要等到全文才能判断算法解决的具体问题、所需量子资源，以及它与标准化后量子密码部署有无关联。

补充来源：
justalexoki 公布了据称属于未发布论文的英文标题：Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings。按标题措辞，它涉及整数格，以及在二的幂阶分圆环上定义的低秩模格，讨论的是准多项式量子算法。帖子转引 Nadim Kobeissi 的消息以补充背景，本身没有给出算法证明。

### HN 热度 490 points | 评论 674 comments | 投稿者：aklein | 发布时间：2026-11-30 23:41:36 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-490-points--%e8%af%84%e8%ae%ba-674-comments--%e6%8a%95%e7%a8%bf%e8%80%85aklein--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-234136-0800)

<https://news.ycombinator.com/item?id=50701252>

* 有读者认为，在主题已经很窄时，公开论文标题的哈希并不能有效藏住标题。
* 有人质疑现实影响被夸大，也提醒格问题不能和 RSA 的安全性混为一谈。
* 有读者批评信息披露的方式，认为应当有更清晰的正式说明。
* 有人希望看到结果是否覆盖 NTRU Prime 或 ML-KEM 的实际参数，标题无法回答这个问题。
* 理论上的量子算法与现实中已有设备能够运行的攻击之间，仍需要具体的资源估算。

## 10. 作者让 Gemini 4 Neon 编写权重编译器，给小模型装入冻结统计表 (I built an LLM where Gemini 4 wrote the initial weights as code) [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#10-%e4%bd%9c%e8%80%85%e8%ae%a9-gemini-4-neon-%e7%bc%96%e5%86%99%e6%9d%83%e9%87%8d%e7%bc%96%e8%af%91%e5%99%a8%e7%bb%99%e5%b0%8f%e6%a8%a1%e5%9e%8b%e8%a3%85%e5%85%a5%e5%86%bb%e7%bb%93%e7%bb%9f%e8%ae%a1%e8%a1%a8-i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as-code)

<https://weights-as-code.pages.dev/>

Kim 的预印本把模型拆成两部分：由 318 亿 token 的语料直接计算出冻结统计表，占模型存储字节约 97%；另有约 1.03 亿可训练参数，用另外 100 亿 token 做常规梯度训练。Gemini 4 Neon 编写的是生成这些统计量的程序，表中的数值来自语料计算。作者报告，同可训练参数量基线的困惑度为 52.1，混合模型为 46.4。

作者还报告，在一万条事实的编辑测试中，直接编辑表项后原问法命中率为 99.9%，改写问法为 97.4%，无关测试项有 98.2% 保持不变。论文没有证明这种方案在相同内存预算下也更好；7.96 GiB 的表本身就是部署成本，结果也还没有扩展到大模型。

补充来源：
<https://doi.org/10.20944/preprints202611.3172.v1>

### HN 热度 468 points | 评论 149 comments | 投稿者：umjunsik132 | 发布时间：2026-11-30 21:00:19 +08:00 [#](https://supertechfans.com/cn/post/2026-12-01-HackerNews/#hn-%e7%83%ad%e5%ba%a6-468-points--%e8%af%84%e8%ae%ba-149-comments--%e6%8a%95%e7%a8%bf%e8%80%85umjunsik132--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-30-210019-0800)

<https://news.ycombinator.com/item?id=50699217>

* 有读者看好把人工设计的语料特征与常规训练结合，用两者分别处理擅长的任务。
* 有人想知道把语料编译成统计表用了多久，以及这笔开销和后续训练相比有多大。
* 有读者提出把同类表结构用于按会话保存模型记忆。
* 在小模型上观察到的提升，不能说明同一做法扩到更大的模型仍然有效。
* 只对齐可训练参数会忽略统计表的开销，更有说服力的对比还要控制磁盘或内存预算。
* 推理也要访问统计表，冻结权重带来的训练便利未必能抵消部署开销。
