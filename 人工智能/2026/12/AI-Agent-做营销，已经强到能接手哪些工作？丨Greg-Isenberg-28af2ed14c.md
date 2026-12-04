---
title: "AI Agent 做营销，已经强到能接手哪些工作？丨Greg Isenberg"
source: "晚点再听LaterCast"
category: "人工智能"
score: 74
published: "2026-12-04T20:53:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489704&idx=1&sn=d147ffbd46448f37b01d00a887955e18"
tags: ["AI Agent", "营销流程", "Graphed"]
---

# AI Agent 做营销，已经强到能接手哪些工作？丨Greg Isenberg

Cody Schneider演示用编码Agent接数据做静态广告与数字人口播视频，单条成本约5美元。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489704&idx=1&sn=d147ffbd46448f37b01d00a887955e18)

## 内容

原创 Capihom 2026-12-04 20:53 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b8acdfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUNwPtic6UWKYJglI43wrgq1VWM6Q2KdRPlqqwKnbfoUhuv0NjRzf7TknG12nwzQicO6SgEj9RDDSwfkqda1ic4fIpVEibrQRel79jFmjbCfs6BE%2F0%3Fwx_fmt%3Djpeg)

从数据接入到静态广告、数字人口播和真人协作，Cody Schneider演示AI营销流程，并讨论怎样检查质量、回收投放结果。

每天挑选一期硅谷AI科技值得关注的播客，让你与前沿同频。如果你现在没空可以收藏进 晚点再听LaterCast，在通勤、走路或做家务时一篇篇轻松听完

"你必须给这些 Agent 提供完成工作所需的全部基础设施。"

"这样做出这条广告，大约需要5美元。"

"你可以在工作流里设一道关：如果达不到质量标准，就再跑一轮。"

给 Agent 一个品牌网址，它就开始研究用户、提炼广告角度，再生成一组素材。这是 Cody Schneider 在节目中演示的工作流，但网址并不是全部输入：背后已经接好了工具、数据和执行步骤。

在这期与 Greg Isenberg 的对谈中，Cody 用自己在做的 Graphed 平台，展示静态广告和 AI 数字人口播视频的制作，也解释了怎样自行连接相关服务。他们讨论的是，怎样让编码 Agent 承担从前需要文案、设计、剪辑等角色配合的工作；素材能否带来客户，仍要交给投放数据判断。

## 先接数据，再谈自动投放

Cody 认为，先要为 Claude Code、GrokBot 等 Agent 准备三样东西：业务数据、可调用的工具，以及广告平台或网站的操作权限。少了这些，要求它“帮我做营销”，往往只能得到建议，执行仍得靠人补齐。

数据也不能只是把广告账户里的数字一股脑塞进对话。他提醒，Agent 直接反复查询各个平台，容易遇到上下文过多、重复建库和 API 限流等问题。他介绍的自建方案，是用 Airbyte 将 Facebook Ads、Google Analytics、HubSpot 等来源同步进 ClickHouse 数据仓库，再让 Agent 查询。

这样，团队可以把广告关联到网站行为、CRM、支付和客户生命周期价值，判断哪些素材带来收入、哪些吸引了长期价值更高的客户。在他的架构中，Agent 从仓库读数据，广告平台 API 则主要用于上传素材、调整或关闭广告，减少对原始接口的高频读取。

让 Agent 看见完整业务链路，比单独给它一份广告点击报表更有用。 Cody 用团队的 Google Ads Agent 举例：它会检查搜索词的购买意图，是否匹配所指向的着陆页；他说，一次能在约20秒内审查5,000个词。这是他介绍的已有工作流，并非现场完整展示的性能测试。

执行端还需要图像、视频、转录和联系人数据等工具。他提到 Kie.ai、fal、OpenRouter，以及 Apollo 等服务；也用 Graphed 将这些能力和数据访问整合起来，方便多人共用。Greg 在节目中说明，自己与 Graphed 没有关联。

## 一个网址，怎样变成广告素材

现场制作从 Idea Browser 开始。Cody 已安装 Graphed CLI 和静态广告 skill，调用后输入品牌网址，Agent 便提取网站的品牌风格，寻找现有的 Facebook 广告，再研究 Reddit 等平台上用户讨论的痛点与期望。

![Graphed 的静态广告和 UGC 视频 skill 界面](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4481712&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUNwPtic6UWKbkrzcXp5LXQdn8160ZojgSKtrVrbKtRl078fFMHCcoRGbqaNPasPH2bAthEiaMh2TnbTXxHRbRoDWsGmpSzSzOHNWdWndR2OJw%2F640%3Ffrom%3Dappmsg)

静态广告、UGC 视频等流程被整理为可交给编码 Agent 运行的 skills，工具与访问能力需要预先接好。

它为 Idea Browser 提出五个方向，包括“别再猜该做哪个创业点子”“做用户已经在搜索的东西”“别把六个月浪费在一个没人要的点子上”。这些是系统生成的广告文案，展示的是怎样从产品信息和用户讨论里找切入点。

"这不是挪动一些文字；它会真的去做研究，像人制作创意那样把流程走完。"

这条流程先确定为什么有人会买，再把这个理由做成符合品牌风格的素材。 现场还为 Late Checkout、Cursor 和消费品牌启动了类似任务。字体、颜色等信息可以从网站提取，也可以通过 Markdown 品牌规范文件提供；模型也能更换，不必把整个流程绑在某一个图像模型上。

完成后，Cody 说明可以继续让 Agent 把素材上传到指定 Facebook 广告账户的新广告组，但现场暂停了这一步，没有展示实际投放结果。生成素材、上传广告和验证转化，是这条链路中不同的环节。

## 数字人视频，怎样控制成本

接着，他把已经提炼出的广告角度交给 UGC 视频 skill，生成口播脚本。这里的 UGC 是模仿用户口吻的广告形式，出镜者可以是 AI 数字人，后面也可以换成真人创作者。

![原片介绍静态广告与 AI UGC 两类制作流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc60cdbb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUNwPtic6UWKbowu1fxXiag4icOOgiaA9oHk44JVgyrbq82kAYBePrZ9fkzSWsBomVTlIzOoEpUVe9QoRy04C8BRN1vEzy3ibbyAzdAerwgOdhP7k%2F640%3Ffrom%3Dappmsg)

本期展示静态广告与 AI 数字人口播两条流程；数字人样片还需经过配音、口型和后期处理。

Cody 没有直接把脚本交给视频模型，让它自由发挥。他先用 fal 上的语音工具制作确定的口播音频，再把 MP3、人物参考图和脚本一起交给 Seedance，约束声音、形象与表达内容。他解释原因时说：

"如果我只把脚本直接交给 Seedance，它就会给我它那一刻自己想出来的东西。"

人物参考图也用于减少形象随机变化和过分光滑的“塑料感”。先生成480p版本，再用 FFmpeg 做放大、模糊等后期处理；同时做逐词转录，与脚本核对。若某个品牌名读错，可以根据时间码定位，再修正对应片段。他举过 Calendly 被读错的例子。

脚本、配音、视频生成和后期分开处理，让每一步都能单独约束和修正。 得到口播视频后，再交给 Mirage 的 Tesseract 添加字幕、动效和行动提示。Cody 还说，这套流程可以放在云端运行，批量制作，不必一直占着本地电脑。

Cody 说，样片大约五分钟能渲染完成。他读取的预估成本约为4.75美元，加动效后约5美元；对比人工制作一条带后期的广告，他给出的经验价格是300至500美元。这些是这次演示和他的成本估算，视频没有展示对应的获客成本或回报。

## 把“创意总监”做成检查流程

样片生成后，画面和动效并非第一次就完全对齐。Greg 提议增加一个“创意总监 Agent”：像代码审查一样，先看首版视频、发现问题、要求修改，达到他设定的八分或九分标准后，再交给人看。

Cody 认可这个方向，并表示会在节目后把逐帧检查动效的步骤加进 skill。因此，这个完整的视频质量闭环在当时是准备补上的功能，现场没有展示它已经自动运行。

"你可以在工作流里设一道关：如果达不到质量标准，就再跑一轮。"

有用的检查，需要写清楚什么算合格、发现什么问题就要返工。 Cody 介绍，他们为金融等有严格宣传约束的客户做静态素材时，已经用视觉模型检查哪些内容能说、哪些承诺不能作，再把修改要求送回生成环节；按他的经验，通常会经历两三轮。他也承认，视频生成偶尔仍会失败。

所谓“创意总监”不必被想象成一个拥有完整人格的虚拟员工，更实际的做法，是拆出优秀广告投手在做的具体判断，再把它们变成有规则、能读取实时数据的工作流程。

## 真人创作者怎样接进来

Cody 介绍，他们也通过 Tribe、SideShift 等创作者平台组织真人拍摄，由 Agent 辅助分发脚本、协调任务和管理交付，再把真人视频送进相同的字幕、动效流程。

他以每条40美元作为一个合作例子，也提到按视频计费、再按广告消耗设置奖金等方式。发给创作者的脚本可以作为方向，允许对方调整表达，不必把真人当成机械照读的数字人替代品。

创作者可以负责真实出镜和表达，Agent 则接手一部分协调与后期工作。 人也可以留在上线前的检查环节，提供审美判断；怎样分工取决于具体流程，并不要求所有事情都全自动。

Cody 说，偶尔同一段脚本由数字人读出，广告表现反而更好，他也未必能解释原因。这是他的经验描述，不能从一条看起来逼真的样片，直接推出数字人普遍更能带来转化。

## 让素材与效果回到同一个系统

Greg 认为，这套营销环境还少了一块：可持续积累的参考素材库。他称它为 swipe warehouse，意思是把优秀创意、不同表达方式和灵感整理成 Agent 能使用的上下文，而不只靠一句“做得好看一点”。他还提议把 David Ogilvy 的著作和优秀创作者访谈，作为创意审查的学习材料。

选哪些参考、为什么值得学，仍要有人判断；Cody 则强调，新流程和知识一旦整理好，也应该能供团队其他成员复用，而不只留在一个人的电脑上。

在投放上，Cody 更重视持续测试不同创意：他们会尝试按30条一批制作，而实际测试多少，仍要看广告预算和线索成本。他举例，有些软件广告获得少数几次演示预约后，就不再消耗预算，因此不能指望一条素材长期完成所有获客任务。

把生成素材的请求参数和投放结果关联起来，才有机会看清哪些创意值得继续。 向模型发送的 JSON 请求可以一并存进数据库，再与广告数据对应；结合前面的数据仓库，就能追踪素材、收入及客户质量之间的关系。

这也解释了他们所说的“营销工程”：工作重心从反复制作单条内容，转向组织数据、工具、执行和检查。

他还以 Mirage Tesseract 为例，谈到长播客去静音、去重录片段和跟踪发言人的能力。SEO、目标客户地图和外联，则是他们希望以后继续展开的方向。

## 写在最后

对已经有产品、却迟迟找不到客户的团队，低成本生成素材只是一个起点。先把素材制作、质量检查和结果回收接成能重复运行的流程，再考虑放大产量。 可以从一个真实客户痛点开始，提供清楚的品牌信息，试做一组素材，再用数据决定下一步。画面逼真、产出快，最终都要落到是否吸引了合适的客户。

内容来源："AI Agents are too good at marketing now"丨Greg Isenberg（嘉宾：Cody Schneider）

原视频：<https://www.youtube.com/watch?v=uJuxenfe-NU>

相关文章

* [《Graphite创始人Ethan Smith：如何让 ChatGPT 主动推荐你的产品丨 Lenny's Podcast》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247484566&idx=1&sn=f02bfee40842cec67916151ee391f232&chksm=f51d3c69c26ab57fb061974aa1c28f2567de3b60fffef687cdbad8c1fffefd34315b1ebc045c&scene=21#wechat_redirect)
* [《Trial Pay创始人：搜索已死，AI重构电商生态丨a16z》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247484563&idx=1&sn=7d2fc2619a19e9954899a43325808b45&chksm=f51d3c6cc26ab57a271de5cce9faf3bdff21f45cbc0ec8baa9feb1377cab8cacf721dcf344a5&scene=21#wechat_redirect)
* [《Claude Code 实战：如何用一个工具支撑整个小团队丨Aakash Gupta》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247485646&idx=1&sn=cf7fce1f981449dd556c30bbc55eb0da&chksm=f51d3031c26ab927b4982ba4b3c497f5050d2cce583adf3377e6c327bf98e1a805da45cfe785&scene=21#wechat_redirect)

如果你现在没空，可以收藏进晚点再听，通勤、走路或做家务时一次性听完⇣

⇣ 关注我，每天为你更新硅谷最新的 AI 创业／科技播客总结，让你与前沿保持同频 ⇣

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=97a58f54&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcxMDA5NTI0OA%3D%3D%26mid%3D2247489704%26idx%3D1%26sn%3Dd147ffbd46448f37b01d00a887955e18)
