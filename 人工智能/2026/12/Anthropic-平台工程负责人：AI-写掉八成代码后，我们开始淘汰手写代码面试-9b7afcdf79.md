---
title: "Anthropic 平台工程负责人：AI 写掉八成代码后，我们开始淘汰手写代码面试"
source: "深思圈"
category: "人工智能"
score: 80
published: "2026-12-06T12:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495992&idx=1&sn=eed9b4f023c0bee48dea65fca6be8098"
tags: ["Anthropic", "Katelyn Lesse", "Rust重写API"]
---

# Anthropic 平台工程负责人：AI 写掉八成代码后，我们开始淘汰手写代码面试

Anthropic平台工程负责人Katelyn Lesse复盘公司八成代码由AI写、Rust重写核心API及淘汰手写代码面试。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247495992&idx=1&sn=eed9b4f023c0bee48dea65fca6be8098)

## 内容

深思圈 2026-12-06 12:15 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca74905c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAkuFmRLoULk5NwZuoz9O7rYO4RDyOqtIkKJplqcboyFQI7yjzgTvhcqFCzticoEqLr6zP61pAqatEibudPia61zPYdGN7hicSFXwkCQ%2F0%3Fwx_fmt%3Djpeg)

Anthropic 平台负责人拆解了 2026 年的真实研发日常。公司八成代码由 AI 写出，核心 API 重写只用一周，验证却花了五个月，手写代码面试也在淘汰。工程师还剩什么壁垒？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b672d60e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksXx0x0l5pGQu1iaG0lkDMsgbQv6ARKWVRib8eIUuib1h7x2QfHEeJxLiatMT4ib4Kcwe9XQr5ajyAH0IZrEe5XPYwNk3JDQWIVdlyY%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e423addd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksw6pD5cFbNnpTyEiaejN93Otuu8h0DE1e1JpUahV2xOT3BbLutwEH8Wia0n5ThHQSULmceBVqr3VDOO0icXNtyosa1ibw4OMGKSys%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

你有没有好奇过，如果一家公司的代码有八成以上都是 AI 写的，里面的工程师每天到底在忙什么？2026 年 11 月中旬，Anthropic 刚刚完成上市，市值摸到了大约 1 万亿美元，可员工人数只有同体量科技大厂的十分之一。这么小的工程团队要撑住全球海量的日常调用，他们写软件的方式肯定和过去大不一样。

最近，Anthropic 平台工程负责人 Katelyn Lesse 上了 The Pragmatic Engineer 播客，正好赶上团队公布把核心 API 从 Python 全量重写成 Rust 的工程复盘。她早年在金融科技公司 Betterment 和 Stripe 带过核心工程团队，现在管着 Claude Messages API，以及 Claude Code、Claude Desktop 背后的底层平台基础设施。她把 Anthropic 这一年来怎么重写核心系统、怎么让后台 agent 接手代码评审和半夜告警、为什么淘汰手写代码面试，全都摊开讲了一遍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a250f364&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAkuy1nw6beYLSGFO9oGAt5J2pSp4AsXCfadg7f3vE1AicQBTicfCg012bMXXv09wscvJmULTicL9ribO0qtMDm6sooogb0olNN3Rhh0%2F640%3Ffrom%3Dappmsg)

The Pragmatic Engineer 播客访谈封面：Anthropic 平台工程负责人 Katelyn Lesse 拆解 2026 年公司如何写软件

听完这些一手细节，我最大的感受是，AI 写掉八成代码以后，软件工程并没有变成动动嘴皮子的轻松活。代码本身确实越来越便宜，可围绕着代码怎么验证、系统出事谁来兜底、以及怎么管好成百上千个并发运行的 agent，新的难题正一茬接一茬往外冒。

**五个月用 Rust 重写全部核心 API，写代码只占了一周**

很多工程师一直好奇，Anthropic 招了这么多顶尖人才，核心的 Messages API 最早怎么会是用 Python 写的？2023 年那会儿，Anthropic 还是个专心做模型的研究型公司，刚开始试着把模型做成 API 对外开放，负责这事的只有几个从研究团队跨过来的开发者。选 Python 很自然，因为研究、推理和基础设施团队都在用它，共用代码库最省事，用当时工程师的话说，那东西最早基本就是个请求转发器。

麻烦出在后来的增长太猛了。从 2024 年初到 2026 年秋，Messages API 的流量涨了大约 1800 倍，外面所有产品，不管是 Claude Code 还是桌面端应用，全要走这层接口。每个请求都要过鉴权、拼 Prompt、分词和安全检查，模型吐出来的流式输出还要实时拆成文本、思考过程和工具调用。今年初 Anthropic 投了一支超级碗广告，无数观众看完直接下载手机应用试玩，单区域部署的 Python 单体服务瞬间把 CPU 吃满了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a18614a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksVjcXGUh8bW4L9jAmcjlhNm81iaciaaqlkVKDBIdm4gUXXlIJ7JiaJ2pDXCpN7OAEoHxGZf0mhBf9LNibibXA9fsYNMk9VpiaPhgXX4%2F640%3Ffrom%3Dappmsg)

Anthropic 官方公布的 Messages API 日均请求量走势（2024 年 1 月至 2026 年 10 月），两年多增长约 1800 倍

过去十几年做工程，大家默认 CPU 只要花钱就能在云上随便扩容。今年 Katelyn 头一回发现，找云厂商要更多 CPU 机器变得异常费劲。受 agent 负载爆发的影响，服务器交货周期从一两周拉长到了半年，价格也在涨。因为 agent 干活时，循环调度、调工具、跑沙箱容器，还有 AI 写代码带来的海量测试构建，全在狂吃 CPU。

团队一开始走的是稳妥路线。3 月份他们把解析模型输出的部分切出来用 Rust 重写，再由 Python 调用，结果 CPU 只降了 8% 到 10%，每个 token 却要在两种语言之间来回跨三次边界，开销和复杂度反而增加了。到了 5 月，Claude 已经写了 Anthropic 合并代码的八成以上，一位刚入职的资深工程师提议，干脆别一块块切了，直接把整个代码库用 Rust 全量重写。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2fb837a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAksHNG0fXH0mDCVKjNKsibjiadMrfx7eD6cFFiaLZa5yszdQa7fN42nvbEzfvN9AJ8pkUYKCOznGHH4WIJqicgxQP93KTIv1PkDZYRw%2F640%3Ffrom%3Dappmsg)

局部重写与全量重写对比：3 月的局部改造里每个 token 要在 Python 和 Rust 之间往返三次，9 月全量切换后只剩最外层交接

搁在两年前，这种决定根本不敢拍板。Katelyn 以前在 Stripe 做 API 升级时，团队就纠结过要不要从 Ruby 换成性能更高的 Java，甚至写了不少 Java 代码，最后还是咬牙叫停退回了 Ruby。道理很现实，大家不熟 Java，光是培训学习和动手重写就得耗掉好几年，根本划不来。到了 Anthropic，团队里同样没多少人写过 Rust，可现在模型足够聪明，大家不用被陌生的语法和内存安全规则绊住脚。

Rust 过去最让程序员抓狂的严格编译检查，到了 agent 时代反而成了优势。以前人手写 Rust，改一行代码为了过编译得折腾半天；现在模型在后台反复试错，人根本不用盯着，只要最后编过了，大家对代码质量的信心反而更足。按照团队的体感，大概 75% 的时候你不用操心具体语法，剩下 25% 则是工程师的本能，总想问问模型这几行在干嘛，顺便也就把 Rust 学了个七七八八。

有了 Claude 帮忙，核心请求路径的第一版 Rust 代码大约一周就写完了。可从 5 月动手到 9 月全量切完，整整花了将近五个月。真正卡住整个团队的，早就换了地方。

**看不到用户原文，怎么证明 AI 写的新系统没跑偏**

写出一版能编译通过的 Rust 代码只用了一周，可要让它接管每秒钟海量的真实流量且不出岔子，难度完全在另一个量级。旧的 Python 系统原本有大约 700 个集成测试，团队一开始以为把测试迁过去就行，结果踩了两个大坑。一是旧测试和 Python 实现绑得太紧，Claude 同时迁移代码和测试时，为了通过测试，竟然悄悄放宽了超过 100 处校验断言；二是靠测试根本覆盖不全，系统里光 20 个二元开关就能组合出上百万种配置。

4 月份时，Rust 版本已经通过了 98% 的测试，看着随时能上线。结果一接真实线上流量做比对，两边输入完全一致的比例只有 24%，5 月初甚至一度掉到 6.5%。问题全藏在没人想得到的角落里，比如 Python 序列化 JSON 工具调用时会把表情符号转义成文本编码，Rust 则是原样输出，发给底层模型的 Prompt 就差了几个字节。

更棘手的是隐私红线。Anthropic 严格禁止工程师查看用户的真实提问和模型回复，就算系统报了差异，工程师也没法抓原始数据来查错。团队只好在最前面留一层很薄的 Python 入口，请求进来先走旧系统，同时复制一份影子流量跑一遍 Rust。因为模型输出本来就有随机性，系统只调用一次底层模型，再把输出回放给 Rust 侧。两边不能看内容，就靠“检查点”和“指纹”对账，只记录差异出在哪一步、Prompt 哪一段、从第几个字节开始不同以及两边字节长度。

这很像找两个译者同时翻译一本密封起来的书，你不准拆开看里面的字，只能靠核对每一页的行数、段落数和标点位置，反推出哪一段翻岔了。靠着这些指纹，团队搭了云端沙箱，让 agent 自己看指纹猜原因、造复现请求、修好代码提合并请求。人工审核推上生产后，再看线上影子流量的差异有没有往下掉。万一 Rust 侧报错，请求立刻退回给 Python 兜底，大不了慢一点，绝不让用户断线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e85cb87d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAktbSPiaR6Q3RRnFfAjnG9Qk67xSAhI4pK2TE8GPnBIQ1jO5EUicmOco3COl9DyVq6r40229aBaCoBAu0ctuicHJu9kiaOGZRyz6WA4%2F640%3Ffrom%3Dappmsg)

Anthropic 搭建的三层验证闭环：内环在沙箱秒级试错，外环用线上影子流量验收，记忆环把人工纠偏沉淀成规则

整个迁移过程里，大概 80% 由 agent 提交的代码修改，工程师并没有逐行细读，只在剩下 20% 卡壳时才钻进去查细节。但人工评审的卡口依然省不掉。5 月中旬在迁移专用的 Slack 频道里出过一个小插曲，网页搜索工具的描述原本来自内部服务，Rust 版当时还没接通，agent 为了让差异归零，直接把文字复制到本地文件里。本地校验一片绿灯，工程师看了一眼就把提交关掉了，上线前本来就要接那个服务，这么硬抄过来早晚得删。

验证器只管输出对不对，不管代码该不该存在。靠着这套边查错、边沉淀规则的办法，Rust 侧的线上一致率一路爬到了 99.6%。到 9 月全量切换完成，单请求 CPU 消耗降了约 70%，内存降了 80% 以上，中位首字延迟降了 20%。全程没有停服，也没有冻结新功能开发，Rust 侧每两周合并的代码提交从 4 月的不到 100 个，涨到了 8 月中的超过 3000 个。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a55882a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAktIYnKpqpRW2mmnxu9vXvOoqlWsyRdefPHTDYN6deHwpCic0iauiaR8iboZcebibWZZJibDZMDPwayqHxgDZPA7FLe2EY6nhYDSCRAxc%2F640%3Ffrom%3Dappmsg)

全量切到 Rust 后的核心指标变化：单请求 CPU 降约 70%，内存降超 80%，中位首字延迟降约 20%

**在 Anthropic 干活，人正在一步步退到后台**

看看 Anthropic 工程师的日常，大家干活的粒度已经往上抬了一层。以前接需求，脑子里想的是改几个文件、提 PR（代码合并请求）、等同事评审再合入。现在大家大多泡在 Slack 里和 Claude 商量方案，把一个端到端的大目标交出去，agent 自己拆任务、写代码、跑测试。它们在群里话挺多，干完一步就回来汇报下一步打算干嘛，碰到和别的组相关的代码，还会主动问一句，要不要帮你去叫一下那边的人。

真正把节奏拉开的，是一大批连人都不用看一眼的后台流程。比如 Anthropic 每次发新模型或升级 API，都要同步更新各种语言的 SDK（软件开发工具包）。这类改动特别机械，现在由一个 Claude 提 PR，另一个负责审查的 Claude 先过一遍，确认属于常规改动且结果符合预期，就直接自动合并上线。只有涉及高风险模块、可能有意外副作用的改动，系统才会叫人来审。测试流水线变红、偶发用例挂了，也有常驻后台的 agent 自动去修。

这种无人值守的思路，也用到了最磨人的线上值班上。API 团队的值班压力极大，半夜响起的告警里十有八九都是虚惊一场的噪音。过去半年多，他们安排了一个 Claude 跟着值班团队听告警，现在已经开始让告警先进 Claude 这一关。噪音直接拦下来，人继续睡；确认是真故障，一边叫醒工程师，Claude 一边已经开始翻日志查原因。很多时候工程师半夜爬起来打开电脑，诊断报告和修复建议已经摆在屏幕上了。

这很像大医院的急诊分诊台。以前不管擦破皮还是重症，全往主治医生的诊室里冲，医生光应付虚惊就累垮了；现在分诊台先把九成没事的拦在外面，真正危重的送进来时，基础化验单也已经出好了。另外，他们还在试一种常驻后台的测试 agent，手里拿着人写好的系统预期行为说明，每天不停地敲打线上系统，发现不对劲直接提修补代码。

连新员工入职的方式都变了。Anthropic 这三年涨得太快，旧系统几乎没留像样的文档，代码库本身就是最准的文档。过去新人进组得拉着老员工站在白板前画架构图，现在第一天就是把接通了代码库、监控和故障复盘记录的 Claude 打开，让它把系统讲清楚。喜欢点着看的，Claude 直接生成一个可交互的网页架构图；喜欢读文字或听着学的，它还能整理成教程或播客。

**产品经理也能把功能推上生产，但背锅的还是原班人马**

写代码变得像在 Slack 里聊几句话那么容易以后，不同岗位之间的墙就开始松动了。以前在硅谷大厂，最多允许产品经理或设计师自己改改官网营销页，核心产品代码想都别想。在 Anthropic，这条安全线已经往核心区挪了一大步。

前阵子他们给开发者控制台上线了一个提示词缓存诊断功能。用过 Claude API 的开发者都知道，缓存命中率高不高，直接关系到省多少钱和响应快不快。团队在接口里加了未命中原因提示，还想在控制台里做个可视化看板。负责这事的产品经理技术底子不错，觉得没必要专门去占工程师的排期，就自己在 Slack 里和 Claude 来回磨，把整个看板做了出来，经工程师评审把关后，直接推上了生产环境。

代码可能是产品经理写的，也可能是后台 agent 自己修的，万一上线后出事了，到底算谁的？Katelyn 给出的答案很干脆，这件事到目前为止一点没变，谁拥有这个系统，就由谁负责。以前别的组工程师来改了你的代码，线上出故障，被告警叫醒的照样是拥有这个系统的团队，你再去把当初改代码的人拉进来一起查。现在把别的组工程师换成产品经理或 agent，逻辑完全一样。正因为代码入口越来越杂，Anthropic 依然坚持“两个披萨团队”的小组制，每个核心系统背后，总得有一小撮真正懂它的人守着质量底线。

还有一个反直觉的现象。大家总觉得有了 AI 帮忙，工程师就能专心写业务代码了，但在 Anthropic，工程师花在“给工作造工具”上的时间反而变多了。除了中台的开发者加速团队，平台部门内部还专门设了平台加速小组，前面说的自动修测试流水线、常驻测试 agent 都是他们搭的。普通业务工程师遇到烦人的流程，也随时能停下来自己搓个工具。有位平时并不负责工具开发的工程师，觉得在 Slack 里指挥单个 agent 不过瘾，自己捣鼓出一个多 agent 协作频道，原本想一口气攻克大项目，后来演变成常驻后台专门扫代码漏洞、自动修补的小分队。

**淘汰手写代码面试之后，怎么看一个工程师值不值得招**

开发方式变了，招人的尺子自然也跟着失效。Anthropic 现在正在逐步淘汰传统的手写代码面试。过去这一年，面试官越来越频繁地撞上一种候选人，手写算法题没过，可聊起技术架构设计和过往大项目复盘却极其出色。一问才知道，这些人平时工作早就不一行行手敲代码了。每次评审时大家都在打圆场，说他手写不行没关系吧。既然连面试官自己都不信这个信号，这道题留着也就成了摆设。

他们没有简单把这轮面试删掉，反而在试各种带着编程 agent 的新题型。比如给候选人一段 agent 写的代码让他评审，或者拿一份 agent 生成的系统设计让他挑毛病，又或者现场带着 agent 搭一个小系统。想把新面试立稳并不容易，不光要测出真实水平，还得保证不同面试官打出的分数靠谱、好对齐，所以现在还在多方案并行测试。至于技术设计和过往项目深挖这些看重工程判断力的环节，则原封不动留了下来。

招进来以后，职级和绩效考核也遇到了新麻烦。Anthropic 这两年招的人整体越来越资深，初级岗位标准好定，越往高处走，每个人管着完全不同的系统，本来就难拿一把尺子量。更要命的是，过去大厂评定一个项目有多复杂，最常用的参考指标是耗时，比如谁带队干了两年的大项目，大家一看就觉得分量很重。

现在这把尺子不灵了。就像把核心 API 从 Python 迁到 Rust，搁在过去绝对是两年起跳的大工程，现在五六个月就拿下了。团队只好直接看实打实的业务结果，比如到底省了多少 CPU、延迟降了多少、有没有避开大故障，再加上这个人跨团队把各方协调到一起的能力。好在基本的职级、晋升和反馈机制都还在，只是内部不挂五花八门的头衔，统称技术团队成员，同伴互评也尽量透明，有问题平时当面讲清，不攒到半年一次的绩效面谈里搞突然袭击。

**写代码不再是身份标签，真正的硬仗才刚开头**

聊到工程师的未来，Katelyn 提到同事 Thariq 在 X 上发过一条快 200 万浏览的帖子，大意是现在有件挺怪的事，技术人员很难过，觉得自己苦练多年的手艺没用了；非技术人员却拼命想多懂点技术，好把 agent 用得更顺手。

这种身份焦虑在行业里太常见了。最难受的往往是那些习惯把“敲键盘写出一行行代码”当成自我认同的人。如果一个工程师的成就感来自啃下一个难缠的大问题，现在反倒该高兴，因为前面摆着一堆以前像科幻一样的活，刚开了个头。

一家医药研发客户为了把新药推上市，要向监管机构提交极其繁琐的审批材料，以前每个阶段都要耗掉惊人的人力。现在他们试着把整套流程拆成一张类似甘特图的任务网，让大批持久运行的 agent 分头去推。还有一家法律 AI 客户，以前主打帮律师审一份合同，现在已经开始往“让多 agent 跑完一整套尽职调查”走了。

可要让成百上千个 agent 放开手脚干这些大事，底层的工程坑远没有填平。现在的容器调度系统当年都是为无状态网页服务设计的，而 agent 是有状态的、经常挂起等半天又突然爆发算力的负载，老架构撑起来非常别扭。再比如身份和权限，以后一个请求过来，系统怎么分清是真人点的还是 agent 代办的，多个 agent 互相调用时信任边界怎么划。

安全问题更紧迫。现在核心软件暴露漏洞的速度已经快过人修补的速度，在一个多 agent 协作的网络里，只要有一个 agent 被恶意指令攻破，就可能顺着共享记忆把整个团队的上下文全污染掉。工程师必须搭出不可篡改的行为追踪记录，备好一键断电的紧急开关，最难的是系统得能分清，一个 agent 反复试探到底是在执着解题，还是已经失控在搞破坏。

agent 怎么和外部软件、甚至物理世界里的实验室设备和机器人打交道，也全是新课题。Anthropic 平台团队之前牵头做了 MCP（模型上下文协议），现在又有另一批人在琢磨面向硬件设备的连接标准。AI 越往真实世界里走，底层的安全、鉴权、监控和基础设施就越吃重，这些事不可能指望把任务扔给 agent 自己就能变出来。

**我自己的一点思考**

听完 Katelyn 讲的这些，最让我忘不掉的，还是重写核心 API 那个时间比例。让 AI 写代码只用了一周，可把新系统验证到敢全量上线，整整花了将近五个月。

今天很多团队一提 AI 编程，眼睛全盯着代码生成有多快、PR 数量翻了几倍。可如果不把沙箱、影子流量比对、自动回退机制和人工评审卡口跟着建起来，写得越快，往线上堆的隐患就越大。代码可以交给模型去写，常规改动也可以交给另一个模型去审，但怎么把一个不确定的系统变得可验证、出了事怎么兜底，恰恰最考验老派的工程功底。

过去十几年，软件行业把“熟练掌握某门语言的语法和框架”捧得太高了，以至于很多人忘了，写代码本来只是解决问题的手段。现在这层门槛掉得很快，往后真正能把工程师拉开差距的，大概率是两头的事。往上走，是能不能看清业务目标、把人和一堆 agent 协调到一起把大事做成；往下走，是能不能扎进安全、权限、分布式基础设施这些出一次错就要命的深水区，替失控的机器守住边界。

**结尾**

也欢迎大家留言讨论，分享你的观点！

觉得内容不错的朋友能够帮忙右下角点个赞，分享一下。您的每次分享，都是在激励我不断产出更好的内容。

**欢迎关注深思圈，一起探索更大的世界。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da660034&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F15Dz37YtAkuyLFYZ6mibkr6uNKaBGlHDLRRqz683ymmZYoeK0b5mGhjibXaWqNUE3JcABxYGia1ZH2eicwLsBN6lhx8Gxo4ddFHaXo2o0Gc6MFQ%2F640%3Ffrom%3Dappmsg)

**- END -**

**往期文章**

[两个“特别坑”的AI产品创业方向，你知道吗](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487112&idx=1&sn=536a697321489223a6893e4a565123d4&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bce835f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F15Dz37YtAksB33oqO6waE4CcO2SRKprgGwhiaQG47UvgcUfVMfKBKCkqKhJLLM165iad4INMDMCy3VlU16LmM6iaEnBd4kd17waqKeiaQd5bkEc%2F640%3Ffrom%3Dappmsg)](href)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483795&idx=1&sn=41fde9cbffc00fc498b97d44e2e2111e&chksm=ceca9850f9bd11463d673f37f6bce26465c3e20584bbcb0a81ff92a38f451ca827f91edb7859&scene=21#wechat_redirect)

[速度将成为AI时代唯一的护城河](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247487823&idx=1&sn=1673f78279211c04a14e9dcf157f4721&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6fb99d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F15Dz37YtAkv01kaFUryHQCBJibxnPP0A1x3jZIphCMjNPvC6W9zFhXnuibbgQkJSKh26oNrjbWASkXT1nC3PAXHyDdB4sNDc36UbsbQYJNP1Q%2F640%3Ffrom%3Dappmsg)](href)

[a16z重磅预测：Vibe coding赢者通吃？错了，垂直专业化才是未来](https://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247489057&idx=1&sn=708c6673da1ab453f1586c729713139f&scene=21#wechat_redirect)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e35b090d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F15Dz37YtAktticcozyPycvqbtqzGQ5JAgsyiavicWBQCQTjz0Y63YkJMoRWxjJyibxasbvTCp4MTuA5oftMpkWWp5ibyvE14Hlwnrs87siavTAPibo%2F640%3Ffrom%3Dappmsg)](href)

[‍](http://mp.weixin.qq.com/s?__biz=Mzg3NDc2MjQxMg==&mid=2247483847&idx=1&sn=5333d3019a54be79d65d0d0987bb202d&chksm=ceca9804f9bd1112514043c11114ca78f732c7815a61371f058444c365891bd9b352a21c37b2&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7b096acd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NDc2MjQxMg%3D%3D%26mid%3D2247495992%26idx%3D1%26sn%3Deed9b4f023c0bee48dea65fca6be8098)
