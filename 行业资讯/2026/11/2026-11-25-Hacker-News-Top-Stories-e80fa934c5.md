---
title: "2026-11-25 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 64
published: "2026-11-25T07:34:40+08:00"
link: "https://supertechfans.com/cn/post/2026-11-25-HackerNews/"
tags: ["Yann LeCun", "Dario Amodei", "Ladybird"]
---

# 2026-11-25 Hacker News Top Stories

HN 日报汇总：LeCun 发帖指责 Anthropic CEO 夸大 AI 风险以推动限制开放模型，帖中未提供证实动机的材料。

[阅读原文](https://supertechfans.com/cn/post/2026-11-25-HackerNews/)

## 内容

# 2026-11-25 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#2026-11-25-hacker-news-top-stories)

1. Andreas Kling 宣布 Ladybird Alpha 可在 macOS 和 Linux 下载，采用从头编写的独立引擎，并会滚动自动更新；团队明确提醒仍会遇到网页不兼容和崩溃。
2. Yann LeCun 在社交媒体上指责 Anthropic CEO Dario Amodei 夸大 AI 风险，意在推动限制开放模型；这是一项动机指控，帖子没有提供能证实动机的材料。
3. Jon 的 Arm Reference 公告称，收到 Arm 律师要求下架的通知后，打算在 12 月 4 日停站，并考虑怎样让已有书签和链接继续有效。
4. Farid Zakaria 把 trynix.dev 的默认引擎改为将 Linux 编译到 WebAssembly 的 unkernel；所列初次运行测试比旧版 QEMU 快 2 至 32 倍，最极端的多层 Firefox 演示仍耗时逾四小时。
5. Michael Harley 想用 Claude Code 从 Instagram 短视频找到 Bandcamp 购买链接，却在站点加入访问检查后遇到拒绝，因此开始考虑自托管代理。
6. 纽约州州长 Kathy Hochul 签署 A10411A，限制对购车或租车时已预装、激活后无需持续成本或支持的功能收取订阅费；联网服务和软件依赖的驾驶辅助等获明确豁免。
7. Stalwart 1.2.0 在 AGPL 社区版加入 MAPI over HTTP、EWS、ActiveSync 和 Autodiscover，为自托管 Exchange 迁移提供过渡，但新版 Windows Outlook 和若干企业功能仍不支持。
8. 维护九年的开源笔记应用 FSNotes 据作者称从欧洲 App Store 下架；他已提交合规与登记材料，却未收到两次支持工单的答复，GitHub 仍提供免费构建。
9. 一位分析者称，有账户在特朗普公开表态前约 89 分钟完成约 4,649 美元的集中押注，按结果结算价值约 71,518 美元；链上记录不能证明账户身份或其是否掌握内幕。
10. Kagi Mail 开启 60 天公测体验，随后每年 99 美元另计适用税费，Ultimate 已包含；服务基于 Stalwart，并支持自定义域、IMAP、JMAP 和 CalDAV。

## 1. Ladybird 发布 Alpha，独立浏览器引擎开放下载 (Ladybird is now in alpha) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#1-ladybird-%e5%8f%91%e5%b8%83-alpha%e7%8b%ac%e7%ab%8b%e6%b5%8f%e8%a7%88%e5%99%a8%e5%bc%95%e6%93%8e%e5%bc%80%e6%94%be%e4%b8%8b%e8%bd%bd-ladybird-is-now-in-alpha)

<https://ladybird.org/posts/alpha/>

Ladybird 项目发布了 Alpha 测试版，在 macOS 和 Linux 上提供可下载的构建。Andreas Kling 强调，网页引擎是项目自行构建的，不是从现有浏览器引擎分叉；浏览器外壳目前功能相对简单。此前用户需要从源码构建才能跟进开发，现在 Alpha 渠道会定期自动更新。

用户可以在应用内报告损坏的站点，崩溃后可先查看报告，再选择是否提交。项目也支持 WebDriver 和 Firefox DevTools 协议，方便网站开发者使用现有工具查问题。团队把这次发布定位为扩大测试：并非所有站点都可用，也不对当前安全性作保证。

### HN 热度 2375 points | 评论 593 comments | 投稿者：janvdberg | 发布时间：2026-11-24 00:13:12 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-2375-points--%e8%af%84%e8%ae%ba-593-comments--%e6%8a%95%e7%a8%bf%e8%80%85janvdberg--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-001312-0800)

<https://news.ycombinator.com/item?id=50614249>

* 有读者认为，使用 SQLite 和 Skia 等成熟组件，让团队更能集中精力开发浏览器引擎。
* 有长期关注者推荐项目的视频更新，因为其中记录了兼容性测试和网站支持的变化。
* 有人把广告拦截视为采用新浏览器的前提，希望看到内建方案或 uBlock Origin 支持。
* 独立引擎让人期待，但 Alpha 的安全提示也让用户开始考虑测试时应与日常账号隔离到什么程度。
* 一位正在用 Alpha 发帖的读者说，自己的几个网站都能正常工作。
* 也有人不喜欢近似 Chrome 的界面，希望它更贴合操作系统的原生交互。

## 2. Yann LeCun 指责 Dario Amodei 借风险叙事争夺开放模型控制权 (“Dario is hyping the dangers so OSS models are illegal and he stays in control”) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#2-yann-lecun-%e6%8c%87%e8%b4%a3-dario-amodei-%e5%80%9f%e9%a3%8e%e9%99%a9%e5%8f%99%e4%ba%8b%e4%ba%89%e5%a4%ba%e5%bc%80%e6%94%be%e6%a8%a1%e5%9e%8b%e6%8e%a7%e5%88%b6%e6%9d%83-dario-is-hyping-the-dangers-so-oss-models-are-illegal-and-he-stays-in-control)

<https://twitter.com/ylecun/status/2124550037912920090>

原 X 链接未能直读，以下依据公开索引中同一账号、同一帖子 ID 的正文整理。LeCun 声称，从 GPT‑2 时代起，Amodei 就通过强调 AI 危险来推动对开放模型的限制，并把 Amodei 离开 OpenAI 也解释为控制权之争。他以限制印刷术的历史类比表达对少数机构掌握知识渠道的担忧。

这条帖子的实质是对监管叙事及行业权力的批评。它没有举出可以证实个人动机的内部记录，也没有评估哪项监管提案会限制哪些模型。LeCun 的推断、开放权重的政策效果和不同 AI 风险的证据，应分别看待。

### HN 热度 1980 points | 评论 1165 comments | 投稿者：MrBuddyCasino | 发布时间：2026-11-24 01:07:26 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1980-points--%e8%af%84%e8%ae%ba-1165-comments--%e6%8a%95%e7%a8%bf%e8%80%85mrbuddycasino--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-010726-0800)

<https://news.ycombinator.com/item?id=50615308>

* 有读者主张依据可验证的风险证据讨论政策，推断高管的私下动机无法回答模型究竟有多危险。
* 一种观点区分了人利用 AI 实施滥用与人对系统失去控制，这两类风险不应使用同一套论证。
* 有回复指出，认为某个团队更适合管理风险，并不必然等于认定其他人都没有能力。
* 有人提醒，开放下载权重和开放训练代码、数据及过程不是同一件事。
* 有回复以 AI2 的 OLMo 为例，指出也存在公开程度超出权重的项目。
* 对以低价订阅制造依赖的判断，有读者认为没有真实用量与成本结构就无法证实。

## 3. Jon 的 Arm 指令参考站应 Arm 要求拟于 12 月 4 日关闭 (Per Arm’s request, this site will be discontinued on 4 December 2026 :() [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#3-jon-%e7%9a%84-arm-%e6%8c%87%e4%bb%a4%e5%8f%82%e8%80%83%e7%ab%99%e5%ba%94-arm-%e8%a6%81%e6%b1%82%e6%8b%9f%e4%ba%8e-12-%e6%9c%88-4-%e6%97%a5%e5%85%b3%e9%97%ad-per-arms-request-this-site-will-be-discontinued-on-4-december-2026-)

<https://arm.jonpalmisc.com/>

Jon’s Arm Reference 提供 Armv8-A 与 Armv9-A 的 AArch64 指令和系统寄存器资料，读者可通过索引搜索，也可按基础指令、SIMD、SVE、SME 等分组浏览。站长 Jon 在首页称，Arm 的律师要求撤下网站，否则可能采取法律行动；他据此计划在 2026 年 12 月 4 日停止服务。

Jon 感谢多年使用站点的读者，并表示会研究能否维持书签与外部链接。页面没有公开律师函、具体条款或 Arm 的回应，因此不能只凭公告判断最终法律依据、资料可以怎样再分发，或是否会有后续替代站点。

### HN 热度 1157 points | 评论 283 comments | 投稿者：tech234a | 发布时间：2026-11-24 03:17:55 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1157-points--%e8%af%84%e8%ae%ba-283-comments--%e6%8a%95%e7%a8%bf%e8%80%85tech234a--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-031755-0800)

<https://news.ycombinator.com/item?id=50617499>

* 有使用者认为，官方架构资料的获取体验近年有所下降，第三方索引因此更有价值。
* 有人回忆芯片厂商过去会向程序员发纸质手册，认为方便查阅有助于扩大硬件生态。
* 有回复提醒，指令行为本身与沿用原手册的表达文字，在版权讨论里是不同问题。
* 有读者指出 Arm 官网已有可浏览的官方文档，可以作为查阅渠道。
* 站长回应，站点当前没有开源，但考虑过单独公开不含 Arm 内容的部分。
* 有观点认为，厂商若认可第三方阅读体验，可以考虑接纳这项工作，而不是只要求下架。

## 4. TryNix 用 unkernel 在浏览器里运行 Nix 图形应用 (2035 came early) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#4-trynix-%e7%94%a8-unkernel-%e5%9c%a8%e6%b5%8f%e8%a7%88%e5%99%a8%e9%87%8c%e8%bf%90%e8%a1%8c-nix-%e5%9b%be%e5%bd%a2%e5%ba%94%e7%94%a8-2035-came-early)

<https://fzakaria.com/2026/11/23/2035-came-early>

Farid Zakaria 受到 Gary Bernhardt 关于浏览器成为操作系统的演讲启发，介绍如何在 trynix.dev 用浏览器运行 Nix 软件包。早期使用 QEMU 的浏览器版，速度更适合展示；新引擎 unkernel 将 Linux 内核编译为 WebAssembly，只模拟用户程序，因此作者列出的首跑基准在不同任务上比原方案快约 2 至 32 倍。

浏览器页面可合成 Wayland 窗口，通过 WebGL2 支持画面，也能播放声音和经中继联网。作者还演示在 Firefox 标签页中启动 Firefox，再用它打开 TryNix 并嵌套启动另一层。该演示花了四个多小时并需要调整图形与运行时设置，不能当作常规桌面应用的速度参考。

### HN 热度 945 points | 评论 359 comments | 投稿者：setheron | 发布时间：2026-11-24 14:30:33 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-945-points--%e8%af%84%e8%ae%ba-359-comments--%e6%8a%95%e7%a8%bf%e8%80%85setheron--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-143033-0800)

<https://news.ycombinator.com/item?id=50624497>

* 有读者指出，这个演示依赖 WebAssembly，不能直接算作当年关于 JavaScript 的字面预言兑现。
* 能把浏览器放进浏览器再继续嵌套，令有读者惊讶，哪怕它暂时只是技术演示。
* 有回复补充 TryNix 早已存在，后来才更换为 unkernel，项目与底层引擎应分别归功。
* 有读者报告网页没能成功加载演示，实际运行仍受设备与浏览器环境影响。
* 有人想知道除了演示和试用软件外，这种环境有没有更长期的用途。
* 一位试用者成功安装了 GCC 并编译运行小程序，同时指出下载本身已有约 118 MB。

## 5. Michael Harley 用买歌经历说明托管 AI 代理受供应商政策约束 (LLM agents work for their parent companies, not for you) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#5-michael-harley-%e7%94%a8%e4%b9%b0%e6%ad%8c%e7%bb%8f%e5%8e%86%e8%af%b4%e6%98%8e%e6%89%98%e7%ae%a1-ai-%e4%bb%a3%e7%90%86%e5%8f%97%e4%be%9b%e5%ba%94%e5%95%86%e6%94%bf%e7%ad%96%e7%ba%a6%e6%9d%9f-llm-agents-work-for-their-parent-companies-not-for-you)

<https://michaelharley.net/posts/2026/11/01/llm-agents-work-for-their-parent-companies-not-for-you/>

Michael Harley 原本用 Claude Code 制作一个音乐发现流程：从 Instagram 短视频识别歌曲，再寻找可以付费支持作者的 Bandcamp 页面。Bandcamp 给搜索接口加入访问检查后，Claude 表示不会帮助绕过，原流程无法照常运行。Harley 说，代理在另一路径上却愿意帮助取得 YouTube 音频，令他觉得产品的行为边界和他的付费购买目标并不一致。

他由此讨论云端代理的控制权，并担心将来供应商可能给付费推荐或平台利益更高权重。他想改用本地模型，也承认开放权重不等于知道训练过程，更不意味着模型没有自己的偏差或限制。这是个人经历及对未来的担忧，不能据此认定现在已有付费排名或定向操纵。

### HN 热度 866 points | 评论 365 comments | 投稿者：surprisetalk | 发布时间：2026-11-24 20:40:15 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-866-points--%e8%af%84%e8%ae%ba-365-comments--%e6%8a%95%e7%a8%bf%e8%80%85surprisetalk--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-204015-0800)

<https://news.ycombinator.com/item?id=50627340>

* 有读者指出，由一次拒绝推断整个行业的意图属于作者立场，不能当成客观结论。
* 有人借搜索和社交平台的广告经验，担忧托管代理以后也会优先满足商业激励。
* 也有人认为，厂商能否长期抽取超额收益要看市场能否形成竞争，锁定并非唯一可能结果。
* 有读者用本地 Qwen 和 LangGraph 实现自己的代理，发现相当一部分工作可以交给常规代码。
* 一种观点认为，能否控制代理部署和迁移数据，比服务商是否把它称为个人助手更能说明用户掌握多少权力。
* 将代理框架与模型后端拆开，可让使用者自行决定哪些任务在本地跑、哪些适合外部服务。

## 6. 纽约州限制对部分预装车载功能收取订阅费 (New York Bans Subscription and Post-Purchase Fees on Cars) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#6-%e7%ba%bd%e7%ba%a6%e5%b7%9e%e9%99%90%e5%88%b6%e5%af%b9%e9%83%a8%e5%88%86%e9%a2%84%e8%a3%85%e8%bd%a6%e8%bd%bd%e5%8a%9f%e8%83%bd%e6%94%b6%e5%8f%96%e8%ae%a2%e9%98%85%e8%b4%b9-new-york-bans-subscription-and-post-purchase-fees-on-cars)

<https://www.governor.ny.gov/news/money-your-pockets-governor-hochul-signs-bill-restricting-exploitative-vehicle-subscription>

纽约州州长 Kathy Hochul 宣布签署 S.9348A／A.10411A。签署文本禁止制造商、经销商或其代理为满足两个条件的车载功能提供订阅：购买或租赁时已经安装所需硬件及组件；激活后不需经销商、制造商或第三方持续支出或支持。预装座椅加热是文本举出的例子。正式法条把订阅定义为重复付款，不宜依标题推断一切售后单次收费都被禁止。

条文排除导航更新、资讯娱乐、卫星广播、车载 Wi‑Fi、远程信息、道路救援、依赖软件的驾驶辅助或驾驶自动化，以及依赖数据网络持续运行的服务。生效条款写的是成为法律之后第 90 天；州长新闻稿另列 2027 年 2 月 27 日，与签署日期按日推算不一致，故这里以条文措辞为准。

补充来源：
<https://www.nysenate.gov/legislation/bills/2025/A10411/amendment/A>

### HN 热度 757 points | 评论 399 comments | 投稿者：DeepLogin | 发布时间：2026-11-24 10:27:02 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-757-points--%e8%af%84%e8%ae%ba-399-comments--%e6%8a%95%e7%a8%bf%e8%80%85deeplogin--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-102702-0800)

<https://news.ycombinator.com/item?id=50622774>

* 一种预期是车企会把一部分原来的订阅收益并回整车售价。
* 有回复认为，即使标价提高，买家也更容易在购车时比较总成本。
* 有读者翻查例外条款，指出不能据此断言依赖软件的自动驾驶功能不得收费。
* 有人担心厂商可能把原本离线的功能改造为持续联网服务，从而挑战条文边界。
* 支持者认为，不需要持续成本的已装功能应由车辆所有者继续使用，并希望类似保护扩及其他硬件。
* 也有人认为，统一预装硬件再按需开通可能比让消费者事后改装便宜，并不总是坏交易。

## 7. Stalwart 1.2.0 增加 Exchange 协议，支持经典 Outlook 连接 (Stalwart is now a drop-in replacement for Microsoft Exchange) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#7-stalwart-120-%e5%a2%9e%e5%8a%a0-exchange-%e5%8d%8f%e8%ae%ae%e6%94%af%e6%8c%81%e7%bb%8f%e5%85%b8-outlook-%e8%bf%9e%e6%8e%a5-stalwart-is-now-a-drop-in-replacement-for-microsoft-exchange)

<https://stalw.art/blog/microsoft-exchange-replacement/>

Stalwart 1.2.0 宣布支持经典 Windows Outlook 使用的 MAPI over HTTP，以及 EWS、ActiveSync 和 Autodiscover。邮件、日历、联系人等数据进入同一账户，也可以由 JMAP、IMAP、CalDAV 等客户端访问；发布稿列出共享邮箱、委派及服务端规则等能力。这些协议进入 AGPL 社区版，在官方构建中默认关闭。

项目将其定位为分阶段迁移的桥梁：先用 Vandelay 从本地 Exchange 或 Microsoft 365 迁移邮箱，再逐步更换客户端。兼容范围并不覆盖新版 Windows Outlook 的 Exchange 连接、公共文件夹、归档邮箱、移动设备管理、老式 RPC over HTTP 或 NTLM／Kerberos 登录。部署前仍要核对现有工作流与认证需求，不能把标题里的直接替换理解为无条件等同。

### HN 热度 684 points | 评论 343 comments | 投稿者：shaunpud | 发布时间：2026-11-24 06:32:29 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-684-points--%e8%af%84%e8%ae%ba-343-comments--%e6%8a%95%e7%a8%bf%e8%80%85shaunpud--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-063229-0800)

<https://news.ycombinator.com/item?id=50620349>

* 有自托管 Exchange 用户说，微软改为年度授权后，团队一直在寻找迁移方案。
* 有读者认为，实现 MAPI 可以争取迁移时间并减少授权成本，但并未消除客户端造成的锁定。
* 有测试从业者担心，兼容层若漏掉企业用户依赖的角落功能，出了问题会增加支持成本。
* 新版 Outlook 的方向让一些读者质疑，维护经典协议的收益能持续多久。
* 对小型邮件服务器管理员而言，是否比现有 Postfix 和 Dovecot 组合更易维护，可能比 Exchange 兼容更重要。
* 一位 Stalwart 用户认可产品，但指出外部邮件接收方的 IP 信誉规则仍可能影响自托管邮件投递。

## 8. FSNotes 开发者称应用从欧洲商店下架，两次求助未获答复 (Apple removed my open-source app from EU App Stores after 9 years) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#8-fsnotes-%e5%bc%80%e5%8f%91%e8%80%85%e7%a7%b0%e5%ba%94%e7%94%a8%e4%bb%8e%e6%ac%a7%e6%b4%b2%e5%95%86%e5%ba%97%e4%b8%8b%e6%9e%b6%e4%b8%a4%e6%ac%a1%e6%b1%82%e5%8a%a9%e6%9c%aa%e8%8e%b7%e7%ad%94%e5%a4%8d-apple-removed-my-open-source-app-from-eu-app-stores-after-9-years)

<https://github.com/glushchenko/fsnotes/discussions/2056>

FSNotes 维护者在 GitHub 发公开信，称自己的 macOS 和 iOS 笔记应用从欧洲 App Store 下架，没有得到清楚解释。他最初注意到 10 月销售款未到账，随后于 11 月 5 日、17 日分别联系支持。他表示已在 App Store Connect 完成欧盟《数字服务法》相关信息，并提交乌克兰商业登记文件；截至发帖仍未收到工单答复。

维护者担忧销售收入、搜索排名与既有用户发现渠道受影响。他承诺继续通过 GitHub 提供源码和免费构建，并要求苹果审查材料、说明原因、给出补救渠道。公开信是开发者一方的叙述，不能据此确认具体触发规则、地区范围或款项与下架之间的因果关系。

### HN 热度 613 points | 评论 164 comments | 投稿者：fluder | 发布时间：2026-11-24 02:48:10 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-613-points--%e8%af%84%e8%ae%ba-164-comments--%e6%8a%95%e7%a8%bf%e8%80%85fluder--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-024810-0800)

<https://news.ycombinator.com/item?id=50616933>

* 有读者不满开发者似乎只能靠公开发帖获得注意，希望正常支持渠道也能及时工作。
* 有人建议确认是否用过苹果正式的 App Review 申诉入口。
* 一位多次使用苹果开发者支持的读者说，自己过去也得到过令其失望的处理。
* 有读者核对到美国和英国商店仍可访问，推测可能涉及欧盟商家身份要求，但没有苹果的确认。
* 另一位开发者报告，自己应用在近期规则变化后等待约一个月才通过欧盟商家审核。
* 有评论指出，即使触发因素是法规，平台仍可把缺了什么材料和如何补正说清楚。

## 9. 链上分析追查黄仁勋复任前的 Polymarket 大额押注 (Investigation of Polymarket Insider Trading on the Reinstatement of Jensen Huang) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#9-%e9%93%be%e4%b8%8a%e5%88%86%e6%9e%90%e8%bf%bd%e6%9f%a5%e9%bb%84%e4%bb%81%e5%8b%8b%e5%a4%8d%e4%bb%bb%e5%89%8d%e7%9a%84-polymarket-%e5%a4%a7%e9%a2%9d%e6%8a%bc%e6%b3%a8-investigation-of-polymarket-insider-trading-on-the-reinstatement-of-jensen-huang)

<https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/>

作者根据 Polygon 的成交记录重建一个预测合约的交易时间线。合约问的是黄仁勋是否会在 2026 年末前回归英伟达。文章称，某账户在四笔交易中以每份 0.065 美元买入约 71,518 份肯定合约，总成本约 4,649 美元，最后一笔比特朗普在 Truth Social 公开支持复任约早 89 分钟。如果按每份 1 美元结算，这批份额的总价值约 71,518 美元，包含本金，不等于净利润。

作者将集中押注、钱包较新和交易时点视为可疑线索，也承认无法确认账户背后是谁或下注者为何这样做。链上可观察的成交不是对实际控制人、非公开信息传递或违规的证明；这是一份个人分析，并非监管机关的认定。

### HN 热度 465 points | 评论 268 comments | 投稿者：oska | 发布时间：2026-11-24 19:13:55 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-465-points--%e8%af%84%e8%ae%ba-268-comments--%e6%8a%95%e7%a8%bf%e8%80%85oska--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-191355-0800)

<https://news.ycombinator.com/item?id=50626578>

* 大额收益也可能来自一次高风险押注，单看结果并不能证明下注者是内幕人士。
* 有人追问此前是否已有公开暗示，判断信息优势需要把较早的公开时间线纳入。
* 一种观点认为，信息更充分的人参与会提高即时预测质量，但也会让普通参与者面临更大的信息劣势。
* 有回复指出，即使信息交易能提高预测能力，用金钱奖励泄露敏感消息仍可能造成公共风险。
* 有读者认为应区分投资与博彩，也担心普通参与者看不清交易对手拥有什么信息。
* 有人进一步担忧，下注奖励的不只是率先揭示消息，也可能鼓励有权力的人促成对自己有利的结果。

## 10. Kagi Mail 公开测试：邮件、日历和 50 GB 存储 (Kagi Mail (public beta)) [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#10-kagi-mail-%e5%85%ac%e5%bc%80%e6%b5%8b%e8%af%95%e9%82%ae%e4%bb%b6%e6%97%a5%e5%8e%86%e5%92%8c-50-gb-%e5%ad%98%e5%82%a8-kagi-mail-public-beta)

<https://blog.kagi.com/kagi-mail-public-beta>

Kagi 发布邮件与日历服务 Kagi Mail 的公开测试版，提供 50 GB 存储、kagimail.com 地址、自定义域名和不限数量的别名。服务器基于开源 Stalwart，并支持 IMAP、JMAP 和 CalDAV，因此可以用兼容的第三方客户端。测试体验期为 60 天，之后年费 99 美元另加适用税费，Kagi Ultimate 已包含。

公告列出跟踪像素防护、陌生发件人筛选、传统 Sieve 规则及可关闭的 AI 功能。共享地址已经可设，但共享邮箱仍标为即将推出；通讯录和原生移动应用也未上线。Kagi 称离开服务后账号仍可在六个月内访问：前 60 天可收发，余下四个月可读取、导出。这是公测服务的现有计划，兼容协议和关闭 AI 并不等同于端到端加密承诺。

### HN 热度 455 points | 评论 375 comments | 投稿者：rdmuser | 发布时间：2026-11-24 01:17:01 +08:00 [#](https://supertechfans.com/cn/post/2026-11-25-HackerNews/#hn-%e7%83%ad%e5%ba%a6-455-points--%e8%af%84%e8%ae%ba-375-comments--%e6%8a%95%e7%a8%bf%e8%80%85rdmuser--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-24-011701-0800)

<https://news.ycombinator.com/item?id=50615481>

* 一位 Fastmail 用户觉得每年 99 美元偏高，若价格接近现用服务才会考虑迁移。
* 有企业用户认为，若文档和表格也能一起替换，搬离 Google 的动力会更大。
* 也有人认为，选邮件服务前要弄清服务器能看到什么，以及存储采用什么加密方式。
* 因为邮件往往是其他账号恢复的入口，有读者更重视供应商的长期可靠性，不愿只为新界面搬迁。
* 日历 API 被列为实际需求，有开发者希望它比现有主流服务更方便集成。
* 有人欢迎市场多一个选择，但刚从 Gmail 搬出来，现用 Fastmail 对他已经足够。
