---
title: "2026-11-02 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 68
published: "2026-11-02T07:06:00+08:00"
link: "https://supertechfans.com/cn/post/2026-11-02-HackerNews/"
tags: ["Karpathy", "HackerTube", "Claude Opus 5.5"]
---

# 2026-11-02 Hacker News Top Stories

HN 每日摘要：Karpathy 称用约两小时借助 Claude Opus 5.5 做出 HackerTube，收录 6454 个视频并归入约 150 个主题。

[阅读原文](https://supertechfans.com/cn/post/2026-11-02-HackerNews/)

## 内容

# 2026-11-02 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#2026-11-02-hacker-news-top-stories)

1. Karpathy 称用约两小时将近 4 万条 HN 视频推荐整理成 HackerTube，收录 6,454 个视频、覆盖约 150 个主题，以视频中点帧取代上传缩略图，无需账号即可本地推荐。
2. 帕尔马农民 Claudio Grossi 在 1990 年代种下阁楼发现的老种子，重新推广约 1.8 米高、呈七穗形态的“奇迹小麦”；报道也指出其易倒伏、面团不易保持形状等代价。
3. HackerBooks 当前收录 15,362 本书、270,334 次提及，并区分推荐与批评；400 条提及上的双模型标签一致率为 85%，不能当作人工验证准确率。
4. CVE-2026-98432 影响 Linux IPv4 TCP 握手中的并发内存释放，CNA 评分 9.8；已有上游修复，MPTCP 是已报告远程 root 利用链的条件，不能视为漏洞仅影响 MPTCP。
5. Visit Norway 展示风景公路沿线的设计厕所：Stegastein 借景峡湾、Utsikten 使用太阳能、Ostasteidn 以苔藓融入环境；不少路段冬季关闭，设施也需应对严酷天气。
6. Jiahao Shao 称自己只让 Claude 提交训练任务和分析数据，却遭到“训练竞争模型”相关拦截、降级或会话终止；这是一名用户的报告，尚不能推成 Anthropic 面向所有人的统一封禁结论。
7. Memdoor 用 Qwen3.8-27B 扮演多个角色，在 10 道 LiveCodeBench Hard 题、5 轮测试中通过 49／50；Fable 5 单次调用对照为 80%，样本、算力预算和运行方式均限制结论。
8. 据 The Drive，Plymouth 市议会 9 月 22 日决定停用 Flock，次日禁用本地账户并通知厂商；总部迟迟未回应，警察局长随后下令断电，记者实地确认两台摄像头已拔线。
9. Xusheng Li 的研究显示，ThinkPlus FU100 的指纹验证只控制 USB 连接，取出 SD 卡即可读取未加密数据；这是 2025 年发现、2026 年公开的特定产品问题，不能泛指所有联想存储设备。
10. JetStream 介绍巴西劳动法院处罚隐藏提示注入的案件：白字指令试图让 Galileu 浅表处理材料，文章称罚款为诉讼标的的 10%；这不等于注入已成功操纵判决。

## 1. HackerTube：用 HN 推荐重做 YouTube 浏览体验 (HackerTube: YouTube built from videos recommended by HN) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#1-hackertube%e7%94%a8-hn-%e6%8e%a8%e8%8d%90%e9%87%8d%e5%81%9a-youtube-%e6%b5%8f%e8%a7%88%e4%bd%93%e9%aa%8c-hackertube-youtube-built-from-videos-recommended-by-hn)

<https://karpathy.bearblog.dev/hacker-tube/>

Andrej Karpathy 因不满 YouTube 的夸张缩略图和推荐内容，让 Claude Opus 5.5 制作一个基于 Hacker News 历年视频推荐的浏览站 HackerTube。他称系统下载并筛选 HN 评论，再用 Sonnet 处理候选内容、排除垃圾信息，从约 4 万条推荐评论中整理出 2007—2026 年间的 6,454 个 YouTube 视频，归入约 150 个主题。

站点采用类似 YouTube 的界面，但以视频播放进度 50% 处的画面作为缩略图，减少对创作者上传封面的依赖；个性化状态保留在本地浏览器，不要求建立账号，并提供键盘快捷键和可导出的站点数据，便于另做界面或分析。这里重做的是发现与筛选层，内容仍来自 YouTube。

Karpathy 称主要工作约两小时完成，自己仍手动创建了获取 YouTube 元数据所需的 Google Cloud API 密钥、启动 VPS 并购买域名，其余主要通过对话指挥代理完成。这个时间是作者的开发体验，不是统一的工程成本测量；内容质量也代表他对 HN 筛选结果的偏好，不能理解为对全部视频质量的独立评审。

### HN 热度 2163 points | 评论 526 comments | 投稿者：karpathy | 发布时间：2026-11-01 03:56:53 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-2163-points--%e8%af%84%e8%ae%ba-526-comments--%e6%8a%95%e7%a8%bf%e8%80%85karpathy--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-035653-0800)

<https://news.ycombinator.com/item?id=50319510>

* 将内容托管与发现算法分开，让用户选择自己的筛选器，被视为摆脱平台注意力优化的一条可行路径。
* 有使用者发现，即使只按 HN 这一共同兴趣筛选，命中自己喜好的程度也高于 YouTube 的个性化首页。
* 较老的视频较多，按新近程度筛选和发现最近作品的能力仍值得加强。
* 推荐数据也可以发布成按主题或时间维护的 YouTube 播放列表，减少用户更换观看界面的成本。
* 视频说明栏中的链接和补充资料同样重要，只有播放器会遗漏作者要求观众参看的内容。
* 为家人屏蔽特定关键词和负面主题的需求，说明内容过滤不应只有平台默认的一套规则。
* 自述用代理制作电视客户端的评论者特别补充，先前配置好的设备权限和技能也是成功的前提。
* 一旦推荐规则广为人知，数据来源可能被有意操纵，因此有人希望保留固定时间截面的推荐库。

## 2. 意大利农民从阁楼老种子重新种出“奇迹小麦” (An Italian farmer found some unknown seeds in his attic and planted them) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#2-%e6%84%8f%e5%a4%a7%e5%88%a9%e5%86%9c%e6%b0%91%e4%bb%8e%e9%98%81%e6%a5%bc%e8%80%81%e7%a7%8d%e5%ad%90%e9%87%8d%e6%96%b0%e7%a7%8d%e5%87%ba%e5%a5%87%e8%bf%b9%e5%b0%8f%e9%ba%a6-an-italian-farmer-found-some-unknown-seeds-in-his-attic-and-planted-them)

<https://www.smithsonianmag.com/science-nature/italian-farmer-found-unknown-seeds-attic-with-nothing-lose-planted-them-result-biblical-180989644/>

《Smithsonian》讲述意大利帕尔马农民 Claudio Grossi 重新推广传统小麦的经历。1990 年代初，他在阁楼找到一袋来历不明的老种子，倒进粪肥堆后意外发芽。其中一种麦株约六英尺、即 1.8 米高，穗形呈一长六短的分枝结构，籽粒颜色多样；他由《圣经》联想到“奇迹小麦”，但报道并未测定这袋种子的保存年限。

后来帕尔马大学相关研究将其鉴定为 Triticum turgidum，文章称它属于曾在意大利种植、后被高产商品品种取代的传统谷物。Grossi 认为它耐旱、能遮蔽杂草、减少投入，风味也有吸引力；通过与面包师试验，少揉面、小批量及较高的发酵篮帮助解决面团支撑不足的问题。

优势伴随取舍：高秆遇大风、暴雨或冰雹易倒伏，他改以较矮品种混种提供支撑。文章还转述营养研究中较低麸质和部分矿物质较多的发现，但较低麸质并不等于无麸质。全文更广泛的主张是保存并利用作物多样性，以分散极端天气和病虫害风险，而不是所有古老品种都在产量、加工或用途上胜过现代小麦。

### HN 热度 750 points | 评论 197 comments | 投稿者：ecares | 发布时间：2026-11-01 06:41:06 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-750-points--%e8%af%84%e8%ae%ba-197-comments--%e6%8a%95%e7%a8%bf%e8%80%85ecares--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-064106-0800)

<https://news.ycombinator.com/item?id=50320963>

* 只写 Triticum turgidum 仍不足以准确识别品种，因为这一物种下不同亚种和栽培类型差别很大。
* 这更像对已有传统谷物的重新发现与利用，而不是发现一种从未存在于农业知识中的全新作物。
* 传统谷物是否被采用也取决于磨粉设备、加工成本与具体食品用途，风味好不代表适合所有产品。
* 麸质减少仍意味着存在麸质，而且它与面包保持结构有关，不能只把含量下降当作单向优势。
* 挑选几个含量较高的微量营养素来赞美一个品种，并不足以构成全面的营养优越性比较。
* 有读者补充丹麦磨坊和谷物知识中心的实践，说明保存、销售传统种子与面粉已形成持续活动。

## 3. HackerBooks：从 HN 评论中发现书籍与真实推荐 (Show HN: HackerBooks – HackerTube, but for books mentioned on HN) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#3-hackerbooks%e4%bb%8e-hn-%e8%af%84%e8%ae%ba%e4%b8%ad%e5%8f%91%e7%8e%b0%e4%b9%a6%e7%b1%8d%e4%b8%8e%e7%9c%9f%e5%ae%9e%e6%8e%a8%e8%8d%90-show-hn-hackerbooks--hackertube-but-for-books-mentioned-on-hn)

<https://hackerbooks.org>

HackerBooks 由 roansh 受 HackerTube 启发制作，作者在 HN 称主要由 Claude Opus 5.5 编写数据流程和网站。目前 About 页列出 2007—2026 年间的 15,362 本书、270,334 次提及，来自 217,954 条评论与 56,456 名评论者；这些是页面的当前数据，投稿时所述约 1.65 万本为较早数字。

流程从公开 HN 归档出发，以正则和轻量 NLP 找出书名、作者、链接与 ISBN，再匹配 Open Library 的作品 ID、出版信息和主题，随后回查全库提及；歧义书名交给小模型消歧。排序更重视不同评论者数量，避免单人高频提及主导；书籍页面链接回具体讨论。

页面现已把“提及”与“推荐”分开：Sonnet 5.5 将提及标成推荐、中性、批评或非该书，并另设推荐人数榜。作者称与 Opus 5.5 对照 400 条提及，标签一致率 85%；这是模型间一致性，不是人工测得的准确率。站点提供 CSV，个性化仅在浏览器 localStorage 中计算和保存，也承认分类和识别会有噪声。

### HN 热度 749 points | 评论 161 comments | 投稿者：roansh | 发布时间：2026-11-01 23:58:28 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-749-points--%e8%af%84%e8%ae%ba-161-comments--%e6%8a%95%e7%a8%bf%e8%80%85roansh--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-235828-0800)

<https://news.ycombinator.com/item?id=50326821>

* 必须区分提及与赞同，否则被大量批评或讨论的书也会被错误包装成热门推荐。
* 缺失已在 HN 出现的书目，说明名称匹配和候选抽取仍可能漏掉真实引用。
* 昵称、别名和跨学科书名容易造成归并或分类错误，用户反馈可以帮助校正。
* 除了热门榜，也有人更想发现只被少数人提到的长尾书籍，需要低频或反向排序。
* 类似书目网站过去曾消失，长期可访问性比短期上线热度更值得关注。
* 开放数据之外，公开项目源码也能方便社区修复问题和发展不同用法。
* 有界的主题目录仍然具有吸引力，简洁的文字版也可能比不断扩展的信息流更好用。

## 4. Linux IPv4 TCP 释放后使用漏洞，CNA 评分 9.8 (TCP Use-After-Free: CVE-2026-98432 / CVSS 9.8) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#4-linux-ipv4-tcp-%e9%87%8a%e6%94%be%e5%90%8e%e4%bd%bf%e7%94%a8%e6%bc%8f%e6%b4%9ecna-%e8%af%84%e5%88%86-98-tcp-use-after-free-cve-2026-98432--cvss-98)

<https://atlasum.net/blog/cve-2026-98432-linux-ipv4-tcp-uaf>

Atlas 文章整理 CVE-2026-98432：Linux 在处理 IPv4 TCP 握手或请求迁移时，可能把仍被另一 CPU 读取的 IP 选项内存释放，形成 use-after-free。内核 CNA 的原始公告确认问题可追溯至 4.4，评分为 CVSS 3.1 的 9.8；修复将相关释放操作改为等待 RCU 宽限期后的释放。

公告列出 5.10.272、5.15.223、6.1.190、6.6.159、6.12.113、6.18.56、7.2.10 与 7.3 等修复版本，但发行版可能以自己的包版本回补，不能只比较主版本号。文章称 Anthropic 已在带 MPTCP 监听器的服务器上构建远程 root 概念验证；这不意味着一般 TCP 路径没有漏洞，也不意味着任意配置均能按同一方式利用。Go 安全团队另指出，Go 1.24 起 Linux 监听套接字默认启用 MPTCP，实际行为仍受配置与内核支持影响。

红帽通告也将其列为严重漏洞，强调远程未认证攻击、并发时序和内存破坏风险。暂时过滤带 IPv4 选项的 TCP 包只能降低暴露，不能替代修补，也可能影响使用相应选项的网络。容器共享宿主内核，更新镜像不等于修复节点；文章没有实际验证网上公开的利用代码，不能据其数量断言已发生野外大规模攻击。

补充通告：
<https://access.redhat.com/security/vulnerabilities/RHSB-2026-016>

### HN 热度 693 points | 评论 323 comments | 投稿者：oger | 发布时间：2026-11-01 03:16:30 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-693-points--%e8%af%84%e8%ae%ba-323-comments--%e6%8a%95%e7%a8%bf%e8%80%85oger--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-031630-0800)

<https://news.ycombinator.com/item?id=50319143>

* 标题必须保留 Linux 这一范围，否则容易让读者误以为所有操作系统的 TCP 实现都有同一个漏洞。
* 应区分一般性的并发内存缺陷与已知利用链对 MPTCP 等环境的要求。
* 有网络实测发现带 IPv4 选项的包在上游路径被丢弃，但这种局部观察不能保证所有网络都受到同样保护。
* 上游已修复而常见服务器发行版尚未发布补丁的时间差，让运维者质疑安全更新的响应速度。
* 经过托管代理或负载均衡的服务，与直接接受不可信 TCP 连接的主机，需要按实际连接路径评估暴露。
* 不断出现的高危漏洞造成明显的告警疲劳，跟踪和安排修补已成为持续负担。
* 有运维者担心升级重启无法处理潜在入侵残留，希望漏洞处置同时说明恢复与排查方案。

## 5. 挪威风景公路上的建筑级公共厕所 (Restrooms along the Norwegian Scenic Routes) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#5-%e6%8c%aa%e5%a8%81%e9%a3%8e%e6%99%af%e5%85%ac%e8%b7%af%e4%b8%8a%e7%9a%84%e5%bb%ba%e7%ad%91%e7%ba%a7%e5%85%ac%e5%85%b1%e5%8e%95%e6%89%80-restrooms-along-the-norwegian-scenic-routes)

<https://www.visitnorway.com/plan-your-trip/travel-tips-a-z/norwegian-scenic-routes/worlds-best-toilets/>

Visit Norway 将公共厕所写成一份建筑与风景指南，展示挪威风景公路如何把基础服务变成景点。Stegastein 的厕所可以望向奥兰峡湾，Helgeland 海岸的 Ureddplassen 以波浪形建筑闻名，Eggum 休息区则位于旧雷达站遗址下方，并由 Snøhetta 设计。

不同地点采用不同的环境策略：Utsikten 的设施以太阳能运行，Ostasteidn 的外墙设计为逐渐长出苔藓，Tyrvefjøra 使用松木和仿佛悬浮的大屋顶。文章把这类项目放在挪威公共道路管理局负责的风景公路体系中，而不是只谈豪华装修；一项尚在推进的森林主题厕所计划使用约 60 至 70 棵树的干木材，不能当作已经建成。

文案带有明显的幽默与旅游推广色彩，“世界最好”并非统一评分的工程结论。实际旅行条件也有限制：部分高山路段只在夏季可达，冬季会封路，Oscarshaug 的厕所还曾因恶劣天气加装钢结构。设施的维护、清洁和正确使用，与建筑外观同样决定公共体验。

### HN 热度 664 points | 评论 387 comments | 投稿者：giuliomagnifico | 发布时间：2026-11-01 18:47:58 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-664-points--%e8%af%84%e8%ae%ba-387-comments--%e6%8a%95%e7%a8%bf%e8%80%85giuliomagnifico--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-184758-0800)

<https://news.ycombinator.com/item?id=50324388>

* 公共厕所也可以拥有安静、优美且值得停留的建筑体验，不必只是最低标准的附属设施。
* 旅行中的厕所密度和可获得性同样重要，日本的便利体验被拿来与景观建筑比较。
* 页面外观照片很多，却较少展示内部设施，难以完整判断实际使用体验。
* 把普通公共服务转化成有辨识度的旅游内容，是一种有效的目的地宣传方式。
* 也有评论提醒，挪威的油气财富与公共投入是理解这些设施的重要背景。
* 旅行经验补充指出，想看峡湾与相关风景应重点关注西海岸，而不只是东部的首都。
* 将带贬义的厕所措辞反转为旅游宣传，被一些评论解读为幽默而有力的政治回应。

## 6. 研究者称 Claude 阻断与模型训练相关的辅助任务 (Anthropic blocks users for anything touching training larger models) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#6-%e7%a0%94%e7%a9%b6%e8%80%85%e7%a7%b0-claude-%e9%98%bb%e6%96%ad%e4%b8%8e%e6%a8%a1%e5%9e%8b%e8%ae%ad%e7%bb%83%e7%9b%b8%e5%85%b3%e7%9a%84%e8%be%85%e5%8a%a9%e4%bb%bb%e5%8a%a1-anthropic-blocks-users-for-anything-touching-training-larger-models)

<https://twitter.com/jiahaoshao1/status/2116475922190922088>

Jiahao Shao 在 X 发文批评 Anthropic，称自己没有蒸馏 Claude，训练轨迹来自一个强开源模型，Claude 只是帮助提交作业和运行分析，却仍被标记为“训练竞争者”。他报告说，涉及 RFT、SFT 或训练更大模型的任务会遭到阻断、从 Opus 5.5 降到 Opus 5，或直接结束会话。

他的主要争议是用途边界：帮助整理、调度研究工作，与用模型输出直接训练竞争模型是否应被同等对待。他还批评厂商用开放网络资料训练自身模型，却限制付费用户在模型训练方向获得协助，认为这种做法体现了不对称的竞争立场。

这是一则用户自述及其后续短帖，未提供完整实验、后台审核理由和 Anthropic 对该个案的回应。无法仅凭帖子确认降级的技术原因，也不能把任务中的安全或用途拦截等同于账号已被永久封禁，更不能证明所有用户的所有机器学习研究都会受到同样处理。

### HN 热度 448 points | 评论 250 comments | 投稿者：pretext | 发布时间：2026-11-01 03:39:19 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-448-points--%e8%af%84%e8%ae%ba-250-comments--%e6%8a%95%e7%a8%bf%e8%80%85pretext--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-033919-0800)

<https://news.ycombinator.com/item?id=50319358>

* 专业工作流应准备替代模型和可切换接口，避免供应商用途政策变化立即阻断关键工作。
* 即使模型能力出色，长期把业务流程绑定到单一厂商仍可能形成难以摆脱的依赖。
* 会话被安全机制打断与账号被正式封禁不是同一个概念，讨论需要先厘清实际发生的事。
* 有使用者自述连自有代码重构或开发测试也出现误拒绝，认为边界不稳定会增加工作成本。
* 训练资料来源和学习方法若更透明，公众更容易讨论厂商对输入与输出采取的不同标准。
* 有机器学习研究者表示，频繁争论任务是否允许会消耗研究时间，因此转向开放模型或其他服务。
* 也有人报告在自己的游戏逆向项目中未遇阻断，说明不同任务和环境下的体验并不一致。

## 7. Memdoor 多角色 Qwen 工作流在十题样本中取得 49／50 (Memdoor: A team of 5 Qwen3.8-27B models beats Fable 5 on LiveCodeBench Hard) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#7-memdoor-%e5%a4%9a%e8%a7%92%e8%89%b2-qwen-%e5%b7%a5%e4%bd%9c%e6%b5%81%e5%9c%a8%e5%8d%81%e9%a2%98%e6%a0%b7%e6%9c%ac%e4%b8%ad%e5%8f%96%e5%be%97-4950-memdoor-a-team-of-5-qwen38-27b-models-beats-fable-5-on-livecodebench-hard)

<https://github.com/guregodevo/memdoor/tree/main/examples/workflows/team-solve>

Memdoor 的 team-solve 以 YAML 组织规划、双路构思、求解、管理审阅及修复流程，各角色使用新上下文，仅通过磁盘文件传递计划、程序与测试结果。项目复现 GVS5H 的提示和循环，评测时使用同一个 Qwen3.8-27B，公开样例驱动修复，最终成绩按隐藏测试计算。

在原作者题单的前 10 题上重复五轮，工作流通过 49 次、即 98%，原作者框架在同一小样本上的对照为 96%，Fable 5 单次调用为 80%。作者明确说 98% 与 96% 在这种规模下处于噪声范围，主张的是与原框架接近，而不是证明改进；Fable 对照取自原作者记录，并非在本框架中重新运行。

50 次运行通过 OpenRouter 托管，不是本地硬件实测；每次模型运行时间中位数约 40 分钟、费用中位数 0.39 美元。题目来自 2025 年，训练数据污染未排除。失分案例中，管理角色编造错误反例，反而把正确程序改错，另有正确程序被覆盖后才恢复的情形。有限题目和不同调用预算，不能支持“小模型团队在所有编程任务上胜过大模型”的结论。

### HN 热度 419 points | 评论 202 comments | 投稿者：guregodevo | 发布时间：2026-11-01 06:46:12 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-419-points--%e8%af%84%e8%ae%ba-202-comments--%e6%8a%95%e7%a8%bf%e8%80%85guregodevo--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-064612-0800)

<https://news.ycombinator.com/item?id=50320995>

* 为单项评测调出有效框架相对容易，让同一框架跨真实任务稳定泛化则困难得多。
* 多角色多轮消耗大量调用后与大模型单次回答比较，必须同时考虑推理预算是否公平。
* 只取十道旧题的结果不足以形成稳健结论，还需要更多题目和训练污染检验。
* 如果收益来自协作框架，就应测试强模型在同一框架中的表现，而不只比较弱模型团队与强模型单次调用。
* 基准成绩之外，还需要实际生产软件、游戏或用户项目来检验可用性。
* 有实践者表示，规划、研究、实现和审阅分工并通过文件沟通，在真实工作中也能取得好结果。
* 多角色的收益可能来自不同意见和交互纠错，但仍受沟通协议与计算资源限制。
* 按职责拆分上下文、只传递相关结果，被认为可能减少单个长会话里的噪声。

## 8. Flock 未回应撤约，Plymouth 警察局长下令拔掉摄像头电源 (Police chief unplugs cameras after Flock ignores contract cancellation) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#8-flock-%e6%9c%aa%e5%9b%9e%e5%ba%94%e6%92%a4%e7%ba%a6plymouth-%e8%ad%a6%e5%af%9f%e5%b1%80%e9%95%bf%e4%b8%8b%e4%bb%a4%e6%8b%94%e6%8e%89%e6%91%84%e5%83%8f%e5%a4%b4%e7%94%b5%e6%ba%90-police-chief-unplugs-cameras-after-flock-ignores-contract-cancellation)

<https://www.thedrive.com/news/my-city-canceled-flocks-contract-flock-ignored-it-so-the-police-chief-unplugged-the-cameras>

The Drive 的 Joel Feder 报道，Plymouth 市议会于 9 月 22 日表决结束 Flock 自动车牌识别服务，警察局次日暂停所有本地用户账户，并经市律师办公室咨询后以邮件和邮寄正式通知公司。警察局长 Eric Fadden 表示，除本地代表曾有沟通，总部和法务没有给出回复。

等待超过一周后，Fadden 下令工作人员拔掉摄像头电源，以确保设备不再工作或记录车牌。Feder 实地查看了两台设备，确认电源线已断开。禁用警方账户与停止设备采集是两个不同动作，报道没有提供足够证据证明断电前每台摄像头一直在录制。

Flock 的订阅服务包括硬件和软件，摄像头仍归公司所有；市方持续要求明确拆除时间，但局长说尚无确定答复。Flock 未回应记者多次询问。作者还自述，他和妻子曾被警方利用该系统追踪后错误拦截，因此报道也包含直接受影响者的视角。

### HN 热度 404 points | 评论 143 comments | 投稿者：entryleveljobsc | 发布时间：2026-11-01 22:36:13 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-404-points--%e8%af%84%e8%ae%ba-143-comments--%e6%8a%95%e7%a8%bf%e8%80%85entryleveljobsc--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-223613-0800)

<https://news.ycombinator.com/item?id=50326118>

* 合同终止后继续占用公共供电与基础设施是否应承担费用或其他责任，值得明确追究。
* 必须先读具体合同，区分终止订阅服务与厂商有义务在何时拆回设备。
* 也有人认为等待一周后断电未必证明恶意拖延，协调拆卸和法务回复本来就可能需要时间。
* 物理断电提供了直接可确认的停用方式，比只依赖后台账户状态更容易理解。
* 地方执法机构既可能扩张监控，也可能成为终止监控的推动者，不能简单视为单一立场。
* 供应商的伦理表现和退出时的合作态度，会反过来影响客户是否还愿意与其建立关系。

## 9. 联想 FU100 指纹 U 盘的旧研究：SD 卡数据实际未加密 (Lenovo’s ’encrypted’ fingerprint USB is just an unencrypted SD card in a case) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#9-%e8%81%94%e6%83%b3-fu100-%e6%8c%87%e7%ba%b9-u-%e7%9b%98%e7%9a%84%e6%97%a7%e7%a0%94%e7%a9%b6sd-%e5%8d%a1%e6%95%b0%e6%8d%ae%e5%ae%9e%e9%99%85%e6%9c%aa%e5%8a%a0%e5%af%86-lenovos-encrypted-fingerprint-usb-is-just-an-unencrypted-sd-card-in-a-case)

<https://www.reddit.com/r/technology/comments/1xl2pr3/lenovos_encrypted_fingerprint_usb_drive_is_just/>

HN 链接是一则 Reddit 转帖，其正文链接到 Tom’s Hardware 对 Xusheng Li 研究的报道。补充读取研究者公开的原始演讲稿后，可以确认 ThinkPlus FU100 案例的关键区别：产品宣传 AES-256 硬件加密，但被测设备只是用指纹或密码控制 USB 连接，内部 SD 卡上的数据本身没有加密，物理取卡即可绕过门禁。

演讲还分析另一个不同案例 TSD303：它确实加密数据，但早期方案把正确密码经 USB 传回电脑，修补后又出现可推导密钥的问题；最终改为在设备端验证。不能把 FU100 的“完全无数据加密”与 TSD303 的“密码处理有缺陷”合并成所有产品同一种漏洞。

研究时间线列出 2025 年 8 月报告、同年 12 月验证最终修正，2026 年 1 月分配相关 CVE，3 月演讲公开，并提醒已有设备需要服务才能采用修复。用环氧树脂覆盖 SD 卡只是早期临时措施。新闻标题中的后续 AI 辅助分析涉及其他产品，不能倒写成拆开 FU100 才发现 SD 卡也需要 AI，更不能据个别样品认定所有联想设备都未加密。

原始研究：
<https://github.com/xusheng6/breaking_encrypted_USB_drives_with_TTD/blob/main/Breaking_Encrypted_USB_Drives_v2.pdf>

### HN 热度 353 points | 评论 122 comments | 投稿者：entryleveljobsc | 发布时间：2026-11-01 22:34:43 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-353-points--%e8%af%84%e8%ae%ba-122-comments--%e6%8a%95%e7%a8%bf%e8%80%85entryleveljobsc--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-223443-0800)

<https://news.ycombinator.com/item?id=50326099>

* 在存储介质上使用可检查的软件加密，被一些读者视为比单靠设备外壳宣传更可信的方案。
* FU100 的明文问题与后续 AI 辅助逆向是不同工作，报道不应把两者混成同一次技术突破。
* 这是先前已披露的产品问题，新闻重新传播时应保留发现、通报与修复时间线。
* 既然已有控制器，就应该解释为何没有在写入介质前真正完成加密，而只添加解锁界面。
* 灌胶确曾作为临时措施，但增加取卡难度与提供密码学意义上的数据加密仍是两回事。
* 有评论补充厂商中国站的产品页面，回应它是否只是冒牌商品的疑问。
* 若产品明确声称加密，仅以防室友或防随手查看的简单门禁用途解释设计，并不能回答宣传与实现的落差。

## 10. 巴西法院因诉讼文件中的隐藏提示注入作出处罚 (Brazilian Court Sanctions Lawyers for Prompt Injection in Court Filing) [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#10-%e5%b7%b4%e8%a5%bf%e6%b3%95%e9%99%a2%e5%9b%a0%e8%af%89%e8%ae%bc%e6%96%87%e4%bb%b6%e4%b8%ad%e7%9a%84%e9%9a%90%e8%97%8f%e6%8f%90%e7%a4%ba%e6%b3%a8%e5%85%a5%e4%bd%9c%e5%87%ba%e5%a4%84%e7%bd%9a-brazilian-court-sanctions-lawyers-for-prompt-injection-in-court-filing)

<https://jetstream.security/insights/brazilian-court-sanctions-prompt-injection-filing/>

JetStream Security 这篇发表于 7 月 1 日的文章，介绍巴西 Pará 州 Parauapebas 第三劳动法院处理的一次提示注入事件。文章称，两名律师提交的诉讼文件以白字白底藏入指令，企图让阅读材料的 AI 浅表回应、不质疑文件，而不遵循原有任务。法官使用的 Galileu 系统识别了隐藏内容。

据文章转述，法院认为意图在于干预对方或法院的 AI 工具、影响诉讼审查，援引程序诚信及不得妨碍司法活动等义务作出处罚，罚款为诉讼标的 10%。文章采用约 84.2 万雷亚尔的标的额，并把罚款折算为约 1.6 万美元；汇率换算是报道中的近似值，并非另一笔独立罚款。

作者借此强调，文件责任不仅涉及人眼可见的文本，也涉及被机器读取的内容。其称该案可能是全球首例，不能据此断言已完成全球判例检索。文章明确说明判决使用 DeepL 从葡语翻成英语，本次摘要依据其英文转述，未取得葡语判决全文。它描述的是被发现和处罚的尝试，而不是证明法院决定已遭成功劫持。

### HN 热度 305 points | 评论 188 comments | 投稿者：doodlesdev | 发布时间：2026-11-01 10:19:53 +08:00 [#](https://supertechfans.com/cn/post/2026-11-02-HackerNews/#hn-%e7%83%ad%e5%ba%a6-305-points--%e8%af%84%e8%ae%ba-188-comments--%e6%8a%95%e7%a8%bf%e8%80%85doodlesdev--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-01-101953-0800)

<https://news.ycombinator.com/item?id=50322173>

* 对工具使用是否明智可以另作争论，但刻意向人隐藏、只供机器执行的指令与公开法律论证存在本质差异。
* 除了追究提交者，也必须审视法院把材料交给易受操纵的 AI 审查是否合适。
* 提示注入的边界需要清晰，避免把正常的说理和试图说服法院也当作应受罚的技术攻击。
* 从破坏诉讼基础设施的意图理解此事，比因为攻击文字看似自然语言就把它当成普通请求更合理。
* 有评论建议先把文件按可见页面渲染再 OCR，以减少白字或元数据等不可见内容进入模型。
* 回复提醒 OCR 只能去除部分载荷，不能作为防止提示注入的万能解决方案。
* 显式隐藏指令只是风险的一层，模型自身偏好与更隐蔽的语言诱导也会影响分析。
* 更强硬的立场认为刻意干扰司法程序的处罚不应止于罚款，还应考虑职业资格责任。
