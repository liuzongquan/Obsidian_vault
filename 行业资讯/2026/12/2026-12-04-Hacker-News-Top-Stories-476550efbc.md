---
title: "2026-12-04 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 70
published: "2026-12-04T07:59:39+08:00"
link: "https://supertechfans.com/cn/post/2026-12-04-HackerNews/"
tags: ["MiniMax M4", "2.74万亿参数", "百万上下文"]
---

# 2026-12-04 Hacker News Top Stories

HN 日报汇总：MiniMax 公布原生多模态模型 M4，2.74 万亿总参数、每 token 激活 660 亿、100 万 token 上下文。

[阅读原文](https://supertechfans.com/cn/post/2026-12-04-HackerNews/)

## 内容

# 2026-12-04 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#2026-12-04-hacker-news-top-stories)

1. 药物研发作者 Derek Lowe 批评 Anthropic CEO Dario Amodei 关于不到十年让癌症等疾病成为过去的预测，并翻出微软、FDA 和癌症研究机构早年提出过的类似时间表。
2. 密码工程师 Filippo Valsorda 从 NSA 的算法清单推断部分 256 位椭圆曲线可能比预想脆弱，但这不是官方证实，作者也未提供证明或可复现攻击。
3. WireGuard 作者 Jason A. Donenfeld 说项目已开始研究 v2，并提醒现有版本能增加 256 位预共享密钥；新协议还没有规格或发布日期。
4. Dwarkesh Patel 建议把 Dario Amodei 的等待期提案改成「同等能力的模型先向公众部署至少 90 天」，才允许实验室用它开发更强的后续模型。
5. Cloudflare 称约 73% 的浏览器连接已使用后量子加密，接下来将加速升级证书等身份认证组件，目标是 2027 年内覆盖所有产品和内部基础设施。
6. 做了 17 年自由网页开发的作者说，低价编程代理压缩了自己的接单空间；与此同时，Claude Code 又让他能在几天内完成日法词典等过去可能要做几周的个人项目。
7. Airwars 与 AI Now 通过一篇虚构的互动报道讨论，军事决策过度依赖自动化时，错误和不确定性如何一路累积，以及事后应由谁负责。
8. Grilled 联合 DeSmog 报道，拜耳的「Feed a Bee」宣传鼓励公众种花，公关公司的奖项申报材料却把在六州协助反对农业法规列作成绩。
9. Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 联合支持采用 NIST 的后量子密码标准，但没有披露具体新发现或统一完成日期。
10. MiniMax 公布原生多模态模型 M4，技术报告列出 2.74 万亿总参数、每 token 激活 660 亿参数以及 100 万 token 上下文；仓库说明权重将稍后发布。

## 1. Derek Lowe：别再给「治愈癌症」定期限 (I wish we’d stop talking about how we’re going to cure cancer) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#1-derek-lowe%e5%88%ab%e5%86%8d%e7%bb%99%e6%b2%bb%e6%84%88%e7%99%8c%e7%97%87%e5%ae%9a%e6%9c%9f%e9%99%90-i-wish-wed-stop-talking-about-how-were-going-to-cure-cancer)

<https://www.science.org/content/blog-post/stop-it-just-stop-it>

Derek Lowe 在《Science》的 In the Pipeline 博客回应了 Dario Amodei 在一段拟上市相关视频中的说法。Amodei 说，他认为癌症、阿尔茨海默病、心脏病和精神疾病可能在不到十年内成为过去。Lowe 认为，这类期限超出了现有研究所能支持的判断，并回顾微软 2016 年谈到五至十年内治愈癌症、时任 FDA 负责人 2003 年提出到 2015 年消除癌症造成的痛苦和死亡，以及 Fred Hutchinson 癌症研究中心负责人 2015 年对十年内治疗多数癌症的乐观表态。

这篇短文针对的是公开许诺日期的做法，没有评测 AI 药物研发工具。Lowe 的主张是，比起用时间表争取头条或投资者注意，更值得做的是研究本身；离能谈治愈多数癌症仍有很长一段路。原页未能直接打开，正文通过《Science》的公开订阅源核验。

补充来源：
<https://www.science.org/digital-feed/pipeline>

### HN 热度 1231 points | 评论 754 comments | 投稿者：surprisetalk | 发布时间：2026-12-03 20:40:15 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1231-points--%e8%af%84%e8%ae%ba-754-comments--%e6%8a%95%e7%a8%bf%e8%80%85surprisetalk--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-204015-0800)

<https://news.ycombinator.com/item?id=50744748>

* 有读者同意应压低宣传口径，同时认为只要有人在推销产品或想法，乐观修辞就不会消失。
* 夸大的承诺不仅给人不切实际的希望，也会让公众误解药物从研究到验证的过程。
* 有人特别担心，公开许诺会让正在面对癌症的患者和家属把宣传当成有把握的预期。
* 有读者认为，企业有动机夸大能力，同时也可能真的做出有价值的产品，两件事可以同时成立。
* 有人担心，极端的技术许诺被驳回后，连范围较窄且真正有用的研发应用也会被一并否定。
* 有读者提醒，应先界定「治愈癌症」是什么意思，因为部分癌症已经可以预防或治愈，而其他类型仍难处理。

## 2. Filippo Valsorda 如何解读 NSA 的后量子密码公告 (What to Make of the NSA Advisory) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#2-filippo-valsorda-%e5%a6%82%e4%bd%95%e8%a7%a3%e8%af%bb-nsa-%e7%9a%84%e5%90%8e%e9%87%8f%e5%ad%90%e5%af%86%e7%a0%81%e5%85%ac%e5%91%8a-what-to-make-of-the-nsa-advisory)

<https://words.filippo.io/nsa-advisory/>

Filippo Valsorda 把 NSA 给国家安全系统的通告、细则和跨部门声明放在一起读。他注意到文件特别要求盘点部分传统算法，却仍在一定范围内接受 RSA 或 P-384 作过渡，由此怀疑 P-256、Curve25519 等 256 位椭圆曲线可能受到尚未公开的经典密码分析进展影响。这是作者从措辞和算法清单做出的推断，公开材料没有确认发生了针对这些曲线的实用破解。

他的行动建议是，把支持 ML-KEM 的密钥交换和向 ML-DSA 认证迁移的工作往前排；对暂时换不了证书体系的场景，则准备好更新和轮换。NSA、CISA 等部门公开说的是近期进展目前没有造成「立即且广泛」的威胁。文中的猜测、过渡方案和官方要求应分开理解。

### HN 热度 1117 points | 评论 321 comments | 投稿者：jvdheyden | 发布时间：2026-12-03 03:24:41 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1117-points--%e8%af%84%e8%ae%ba-321-comments--%e6%8a%95%e7%a8%bf%e8%80%85jvdheyden--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-032441-0800)

<https://news.ycombinator.com/item?id=50734452>

* 有读者要求先考虑算法清单的其他解释，并询问是否有论文或独立披露支持经典破解的推断。
* 混合密钥交换和可替换的认证方式本来就在迁移计划里，推进它们不依赖传闻成真。
* 有人试用新版 SSH 混合签名，发现自己用的 GitHub 和 Forgejo 实例尚不支持，暴露出部署链的兼容性问题。
* NSA 早在 2015 年就推荐过 384 位椭圆曲线，因此没有列出较小曲线这一点本身不算新证据。
* 有运维人员指出，密钥交换比证书发行和硬件 SSH 密钥更易换，后两项还得等生态支持。
* 对保密期限长于迁移周期的数据，即使风险预计几年以后才出现，也可能值得现在开始升级。

## 3. WireGuard 开始研究 v2，现有协议已有预共享密钥选项 (Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#3-wireguard-%e5%bc%80%e5%a7%8b%e7%a0%94%e7%a9%b6-v2%e7%8e%b0%e6%9c%89%e5%8d%8f%e8%ae%ae%e5%b7%b2%e6%9c%89%e9%a2%84%e5%85%b1%e4%ba%ab%e5%af%86%e9%92%a5%e9%80%89%e9%a1%b9-post-quantum-wireguard-wireguard-v2-ongoing-ai-discoveries-and-so-forth)

<https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html>

Jason A. Donenfeld 在 WireGuard 邮件列表说明，团队已开始研究协议升级。他提醒，现有协议可以为连接额外配置 256 位预共享密钥（PSK），前提是双方能够安全交换和保管。邮件也提到，若无法离线预分发，可考虑用额外的后量子密钥协商获得共享密钥；这是讨论里的过渡思路，不是现有 WireGuard 握手已原生支持后量子协商的声明。

关于 v2，Donenfeld 说会沿用以协议版本管理密码原语的思路，但尚未公布最终设计或迁移时间表。他认为既要保留 WireGuard 的简洁性，又要适应新原语的工程取舍，是接下来需要解决的问题。

### HN 热度 982 points | 评论 224 comments | 投稿者：cpach | 发布时间：2026-12-03 05:26:00 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-982-points--%e8%af%84%e8%ae%ba-224-comments--%e6%8a%95%e7%a8%bf%e8%80%85cpach--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-052600-0800)

<https://news.ycombinator.com/item?id=50736464>

* 有管理员分享，自己早已给 WireGuard 服务器启用预共享密钥，觉得多一层防护值得维护。
* 有读者希望新设计考虑硬件加速差异，在保持选项有限的前提下也能使用硬件擅长的算法。
* 有团队已在自己开发的网络方案里采用 iroh 的后量子密钥交换，但工程投入高于直接用现成网关。
* 有读者关心建立在 WireGuard 上的 Tailscale 要怎样跟进。
* 有使用者说，预共享密钥增加了客户端配置的维护负担，生成配置的工具会好用一些。
* 有 VPN 提供方的参与者贴出此前做过的相关工作，并邀请读者审阅改进中的方案。

## 4. Dwarkesh Patel 提议：内部模型先公开部署 90 天，再参与研发下一代 (Anthropic and OpenAI should release their secret internal models) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#4-dwarkesh-patel-%e6%8f%90%e8%ae%ae%e5%86%85%e9%83%a8%e6%a8%a1%e5%9e%8b%e5%85%88%e5%85%ac%e5%bc%80%e9%83%a8%e7%bd%b2-90-%e5%a4%a9%e5%86%8d%e5%8f%82%e4%b8%8e%e7%a0%94%e5%8f%91%e4%b8%8b%e4%b8%80%e4%bb%a3-anthropic-and-openai-should-release-their-secret-internal-models)

<https://www.dwarkesh.com/p/no-internal-external-gap>

Patel 回应了 Amodei 关于限制 AI 递归自我改进速度的提案。Amodei 设想先为使用新模型研发下一代设下等待期；Patel 还要求在等待期先让外部用户用到同等能力的版本，建议至少 90 天。他明确不主张训练一完成就公开，也没有要求发布裸权重，认为面向公众的版本仍应配有防护。

作者担心，如果领先实验室把最强能力留给内部研发，外界会缺乏观察和评估的机会，公众和政府反应会慢一拍，领先者也更容易扩大优势。他还认为，一个对公众都不够可控的模型，不应被直接信任来建设下一代。这是一项政策倡议，关于内部模型与公开模型差距的判断有推测成分，文章没有独立验证所有实验室的内部能力。

### HN 热度 851 points | 评论 554 comments | 投稿者：jekude | 发布时间：2026-12-03 04:28:54 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-851-points--%e8%af%84%e8%ae%ba-554-comments--%e6%8a%95%e7%a8%bf%e8%80%85jekude--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-042854-0800)

<https://news.ycombinator.com/item?id=50735572>

* 有读者不同意把模型递归自我改进排在所有人类风险之首，认为这一排序需要更多依据。
* 有人指出，公司本来有利用强模型赚钱的动机，也得承担公开部署后的责任，延迟不能一概归因于拒绝透明。
* 有读者更想看到架构和研究细节，认为这样才便于其他团队理解和复现进展。
* 有人要求先拿出公开证据，证明头部实验室确有能力显著高于公开版本的内部模型。
* 有读者赞同文章的关键追问：如果监控还不足以支撑对外使用，凭什么相信它足以保障内部研发？
* 有人支持扩大外部访问来观察模型表现，同时保留对强制监管力度的疑问。

## 5. Cloudflare 把全产品后量子化目标从 2029 年提前到 2027 年 (Cloudflare will be fully post-quantum in 2027) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#5-cloudflare-%e6%8a%8a%e5%85%a8%e4%ba%a7%e5%93%81%e5%90%8e%e9%87%8f%e5%ad%90%e5%8c%96%e7%9b%ae%e6%a0%87%e4%bb%8e-2029-%e5%b9%b4%e6%8f%90%e5%89%8d%e5%88%b0-2027-%e5%b9%b4-cloudflare-will-be-fully-post-quantum-in-2027)

<https://blog.cloudflare.com/project-quantum-leap/>

Cloudflare 发布 Project Quantum Leap，将全产品后量子化的目标从 2029 年提前两年。公司说，浏览器到其服务的连接已有约 73% 使用后量子加密，但这些连接的证书仍采用传统密码来认证对端。新计划在 2027 年第一季度准备好签发后量子 Merkle Tree Certificates（MTC），第二季度让内外部接口支持后量子 JWT、TLS 和 SSH，并计划在年内完成产品与基础设施迁移。

这些是公司的目标。访客到 Cloudflare、Cloudflare 到源站，以及客户端认证是不同的链路，各自取决于两端能否使用兼容协议。公告也说，进展有赖浏览器、标准机构、第三方厂商和开源项目一起配合。

### HN 热度 727 points | 评论 399 comments | 投稿者：jupenur | 发布时间：2026-12-03 20:26:38 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-727-points--%e8%af%84%e8%ae%ba-399-comments--%e6%8a%95%e7%a8%bf%e8%80%85jupenur--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-202638-0800)

<https://news.ycombinator.com/item?id=50744609>

* 有读者肯定迁移，同时担心代理流量、DNS、域名和证书都交给同一家供应商会增加集中风险。
* 有人支持技术升级，但认为管理层在社交媒体上使用危机式措辞会损害可信度。
* 不用 Cloudflare 的网站和项目仍需要自己的迁移方案，不能把一家公司的进展当成互联网整体完成。
* 有读者用风险的紧迫性衡量时间表，认为交付目标还可以更早。
* 即使站点经过 Cloudflare，也需要分别确认回源链路的配置和支持情况。
* 有读者希望公司公开更多促成时间表调整的依据，以判断风险到底改变了多少。

## 6. 做了 17 年的自由开发者，开始考虑结束网页业务 (The end of freelance web development) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#6-%e5%81%9a%e4%ba%86-17-%e5%b9%b4%e7%9a%84%e8%87%aa%e7%94%b1%e5%bc%80%e5%8f%91%e8%80%85%e5%bc%80%e5%a7%8b%e8%80%83%e8%99%91%e7%bb%93%e6%9d%9f%e7%bd%91%e9%a1%b5%e4%b8%9a%e5%8a%a1-the-end-of-freelance-web-development)

<https://marcarea.com/weblog/2026/11/04/ai-and-me>

作者认为，客户可以用更低的成本获得部分网页开发成果，使自己的生意难以持续。工作却没有变成放手让机器做：他形容需要逐行核对模型输出，开发越来越像连续的代码审查。文章没有把自己 17 年的经营经历扩成关于全行业就业的数据结论。

他也列举了亲身受益的例子：用 Claude Code 把公开的 Jibiki 日法词典数据转成 macOS 原生词典，修复旧版《Le Petit Robert》在新系统上的可用性；以及用语音分离、WhisperX 转录和 Claude 翻译生成带时间轴的日法字幕。他说词典项目各用数天，字幕流程用数小时，仍需要手动订正。

### HN 热度 613 points | 评论 506 comments | 投稿者：vishnugupta | 发布时间：2026-12-03 02:00:41 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-613-points--%e8%af%84%e8%ae%ba-506-comments--%e6%8a%95%e7%a8%bf%e8%80%85vishnugupta--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-020041-0800)

<https://news.ycombinator.com/item?id=50732864>

* 一位开发者认同作者的区分：工具可以自己写代码，但当前的监督更像逐项盯进度，而非真正委派。
* 有人指出，老板付钱往往是为了把网站、邮件等事务交给一个可靠的人维护，长期责任不会随生成成本一起消失。
* 一位读者反而比往年收到更多建站咨询，有时会直接建议来问的人自己用订阅工具试做。
* 有读者看到一些网页公司转向 SEO、营销等整套服务，认为它们卖的东西已经变了。
* 有人认为简单展示页可以自助完成，但带数据库和业务逻辑的网站仍需要专业设计及运维。
* 也有人指出，WordPress 模板和自助建站工具早已压缩了一部分低复杂度接单市场，AI 延续了这一变化。

## 7. Airwars 用虚构案例呈现军事 AI 误判与平民风险 (A fictional, and simplified, account of an AI-enabled attack) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#7-airwars-%e7%94%a8%e8%99%9a%e6%9e%84%e6%a1%88%e4%be%8b%e5%91%88%e7%8e%b0%e5%86%9b%e4%ba%8b-ai-%e8%af%af%e5%88%a4%e4%b8%8e%e5%b9%b3%e6%b0%91%e9%a3%8e%e9%99%a9-a-fictional-and-simplified-account-of-an-ai-enabled-attack)

<https://ai-killchain.airwars.org>

Airwars 与 AI Now 制作了一份互动报道，用一个虚构且经过简化的情境，说明数据不完整、自动化判断出错和人工审核不足如何相互放大，最终伤及平民与救援人员。报道提示，看上去精确的系统输出可能掩盖原始信息里的不确定性，也讨论为何时间压力使人工核查变得更困难。

作者明确说，故事不是对某次真实事件的重建，也没有照抄某国的军事流程；技术说明的作用是供公众讨论监督和问责。这个案例可以解释人为决策为什么不能被一个分数取代，但不能单独用来估计某支军队实际使用何种系统、误判率有多高。

补充来源：
<https://airwars.org/investigations/>

### HN 热度 531 points | 评论 407 comments | 投稿者：tastyface | 发布时间：2026-12-03 16:18:38 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-531-points--%e8%af%84%e8%ae%ba-407-comments--%e6%8a%95%e7%a8%bf%e8%80%85tastyface--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-161838-0800)

<https://news.ycombinator.com/item?id=50742477>

* 有读者说，随着页面展开才意识到叙事里的人无法改变结局，认为这种表达比抽象讨论更容易感受到平民风险。
* 有人认为互动形式使自主武器的公共讨论更容易进入，相关争议早就需要更多解释。
* 自定义滚动在部分设备上卡顿，读者希望也能用普通网页读到同一材料。
* 有读者肯定可视化，但无法由虚构例子判断多大程度符合实际部署，尤其担心高风险决定依赖语言模型。
* 有人质疑案例把多次失误叠在一起，认为不能据此推断真实部署比既有做法更容易造成平民伤亡。
* 有读者反对把决定使用致命武力的责任交给算法。

## 8. 调查：拜耳「Feed a Bee」护蜂宣传与农药游说并行 (Bayer’s ‘Feed a Bee’ campaign was used to fight bee protections) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#8-%e8%b0%83%e6%9f%a5%e6%8b%9c%e8%80%b3feed-a-bee%e6%8a%a4%e8%9c%82%e5%ae%a3%e4%bc%a0%e4%b8%8e%e5%86%9c%e8%8d%af%e6%b8%b8%e8%af%b4%e5%b9%b6%e8%a1%8c-bayers-feed-a-bee-campaign-was-used-to-fight-bee-protections)

<https://www.grilled.media/feed-a-bee/>

调查记者取得公关奖项的申报材料，并比对州级游说记录。报道称，拜耳 2012 至 2019 年间经营蜜蜂保护项目，包括种花承诺、奖项和社区活动；公关公司 Porter Novelli 在材料里把支持政府事务、影响监管环境列为目标，并宣称协助在六州对抗相关法规。2017 年公关预算为 160 万美元，同年用于种植蜂友好花卉的资助不到 40 万美元。

调查还列出明尼苏达、马萨诸塞等州未能通过相关新烟碱类农药限制的例子，但申报文件没列明那六个州，也不足以证明拜耳是每项法案失败的唯一原因。拜耳没有回答具体针对哪些州，回应称仍支持传粉昆虫健康与生物多样性项目。

### HN 热度 488 points | 评论 159 comments | 投稿者：randycupertino | 发布时间：2026-12-03 22:43:06 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-488-points--%e8%af%84%e8%ae%ba-159-comments--%e6%8a%95%e7%a8%bf%e8%80%85randycupertino--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-224306-0800)

<https://news.ycombinator.com/item?id=50746447>

* 有读者把这套宣传与美国回收广告类比，认为企业容易把治理责任转成消费者个人的选择。
* 有人主张公众追究参与策划的公关公司，认为只盯着出资品牌会漏掉宣传链上的责任。
* 有读者希望针对误导性的商业宣传加强约束。
* 有人问，掌握最终决策权的管理者究竟看到了哪些内部信息，是否也在被组织自己的说法误导。
* 有读者提醒，养殖蜜蜂和野生原生蜂不是同一指标，只关注前者可能盖过野生传粉昆虫的下降。

## 9. OpenAI 等八家公司联合支持加快后量子密码迁移 (Joint statement on transition to post-quantum cryptography) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#9-openai-%e7%ad%89%e5%85%ab%e5%ae%b6%e5%85%ac%e5%8f%b8%e8%81%94%e5%90%88%e6%94%af%e6%8c%81%e5%8a%a0%e5%bf%ab%e5%90%8e%e9%87%8f%e5%ad%90%e5%af%86%e7%a0%81%e8%bf%81%e7%a7%bb-joint-statement-on-transition-to-post-quantum-cryptography)

<https://openai.com/index/joint-statement-post-quantum-cryptography/>

OpenAI 刊出一份很短的联合声明，八家签署公司支持美国政府近期提出的指导，呼吁尽快采用 NIST 后量子密码标准，并表示正在协助组织和政府实施。它确认了几家供应商在迁移方向上的共同立场，没有列出各公司产品计划，也没有宣布哪种密码已经被破解。

与本期关于同一主题的其他投稿相比，Cloudflare 给的是自己的实施时间表，Valsorda 给的是对 NSA 指引的个人解读，而这份联署只说明各公司公开承诺支持加快采用标准。不能从签署方数量或措辞推定某项具体技术结果。

### HN 热度 459 points | 评论 427 comments | 投稿者：thomasm6m6 | 发布时间：2026-12-03 11:58:00 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-459-points--%e8%af%84%e8%ae%ba-427-comments--%e6%8a%95%e7%a8%bf%e8%80%85thomasm6m6--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-115800-0800)

<https://news.ycombinator.com/item?id=50740554>

* 有人认为八家公司同时发布声明反映协调程度很高，但是否有未公开研究驱动仍只是猜测。
* 有读者说，想让外界准确评估风险，应尽可能用具体的公开材料解释联合声明。
* 声明的措辞留下太多解释空间，有人读成紧急风险，也有人读成提醒大家执行既定计划。
* 有读者找到了 Anthropic 刊出的对应声明，用来确认这不是 OpenAI 单方面表态。
* 有人认为可以认真看待时间表突然提前，同时避免把它读成立即可发生全面危机。

## 10. MiniMax 公布 M4 技术报告，开放权重仍待发布 (MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model) [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#10-minimax-%e5%85%ac%e5%b8%83-m4-%e6%8a%80%e6%9c%af%e6%8a%a5%e5%91%8a%e5%bc%80%e6%94%be%e6%9d%83%e9%87%8d%e4%bb%8d%e5%be%85%e5%8f%91%e5%b8%83-minimax-m4-an-open-weight-natively-multimodal-mixture-of-experts-model)

<https://github.com/MiniMax-AI/MiniMax-M4>

MiniMax 在 GitHub 公布 M4 的技术报告和发布状态。这是一个原生多模态的混合专家模型。报告强调硬件和模型共同设计：用稀疏注意力及 MFlashKV 减轻显存压力，允许把部分推理缓存移到 SSD；后训练把不同集群分别训练的专门能力汇入一个模型。

MiniMax 报告了长流程编程和代理任务评测，并称在昇腾 950DT 的推理测试中，M4 的吞吐和延迟可优于若干在 GB300 上运行的较小模型。这是跨硬件的厂商自测，不能当作同条件的通用结论。仓库注明权重将稍后发布，目前能核验的是模型规格、报告和公开发布说明。

补充来源：
<https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf>

### HN 热度 380 points | 评论 138 comments | 投稿者：cmrdporcupine | 发布时间：2026-12-03 23:52:34 +08:00 [#](https://supertechfans.com/cn/post/2026-12-04-HackerNews/#hn-%e7%83%ad%e5%ba%a6-380-points--%e8%af%84%e8%ae%ba-138-comments--%e6%8a%95%e7%a8%bf%e8%80%85cmrdporcupine--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-12-03-235234-0800)

<https://news.ycombinator.com/item?id=50747624>

* 有人担心基准成绩受到专项优化影响，希望先看真实任务中的可用性。
* 推理效率比单看模型规模更吸引一位读者，他尤其关注昇腾平台的结果。
* 有使用者初试后对效率和成本印象不错，但也说要继续测试再给出数据。
* 有读者对照 FrontierCode2 后认为，M4 的成绩仍不能说明它在高难度编程上追平最强闭源模型。
* 以前在本地跑 M3 时遇到过回复夹杂中文的读者，想验证 M4 是否改善了这个问题。
* 对个人部署来说，即使每个 token 只激活部分参数，总模型规模仍是很高的硬件门槛。
