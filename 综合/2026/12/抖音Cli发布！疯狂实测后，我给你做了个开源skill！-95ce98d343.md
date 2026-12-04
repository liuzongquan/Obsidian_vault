---
title: "抖音Cli发布！疯狂实测后，我给你做了个开源skill！"
source: "花叔"
category: "综合"
score: 73
published: "2026-12-04T14:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247493022&idx=1&sn=2388f1d0bc57acfe6345f1f74df67b6c"
tags: ["抖音CLI", "开源skill", "AI助手"]
---

# 抖音Cli发布！疯狂实测后，我给你做了个开源skill！

作者实测抖音官方CLI工具的取文稿、翻评论、搜视频等能力，并基于它做了一个开源skill。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247493022&idx=1&sn=2388f1d0bc57acfe6345f1f74df67b6c)

## 内容

原创 花叔 2026-12-04 14:45 澳大利亚

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cf00f37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW9VsYlCLWGIYTyFibVOw9vSr5gBpvyOgc61r3kzKbH5ib7LMzicCHndpHsAFNqicmCusVnMUJUQKaRsT8UKZ69t4GW0ztZkPKyticds%2F0%3Fwx_fmt%3Djpeg)

起猛了，今天突然刷到抖音居然开放了自己的官方cli工具！然后我在朋友圈和各个群里到处看到转这个信息的。

如果

起猛了，今天突然刷到抖音居然开放了自己的官方cli工具！然后我在朋友圈和各个群里到处看到转这个信息的。

如果你还不知道抖音cli是什么的话，一句话来说就是：**装上它，你的AI助手（Claude Code、Codex、workbuddy这些）就能直接操作你的抖音账号。**

听起来很抽象对吧？我第一反应也是：所以呢？它到底能干啥？

所以我替你当小白鼠，把抖音Cli安装和登录了，并且用自己的账号几乎把所有能用它干的事都跑了一遍。并且又基于它做了一个开源skill，我猜你读完肯定想要去安装试试的。

## 一、抖音给这个Cli都开放了哪些权限？

### 1. 丢一个视频，拿回整条视频的文稿

这是我觉得最有用的一个。给它一个视频ID，它会把这条视频的文稿整个拉回来（实测约八成视频有文稿）。

我拿一条47分钟的Claude Code教程试了一下，拿回来的不只是字幕，**连画面上有什么都描述出来了**：「Claude桌面端配置第三方推理的界面，显示Configure third-party inference页面……」，中间还夹着27张画面截图的链接。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3440d250&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibWoxAr71yZ5zApOmfTALepHTM1xGOiafWXda81MzPAhnEq5McWFtWr4g31fH4DrficrDnBRg9Os0sCUNGx3V6gvLY0VdJ7PPRwM%2F640%3Ffrom%3Dappmsg)

以前想研究一条爆款，你得拖着进度条一点点记笔记。现在AI可以直接「看」完整条视频。

### 2. 翻任何人公开视频的评论

不只是你自己的视频，别人的公开视频也能翻。影视飓风那条「飓风相机2.0」，4576条评论，可以一页一页翻下来，每条都有原文和点赞数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ed13967&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW9iaTRGEJddm148wgicgk4tcR2WVKJ30NoeuunRhkYKKCUUbK6ygsNAsYPb3RFXRJ0lSokMUcpicInzF2yWlibEflF3TEzbaoKjgDA%2F640%3Ffrom%3Dappmsg)

### 3. 按关键词搜视频，按点赞排序

可以限定最近1天、7天或半年，按点赞排序。大部分结果直接带文稿，AI不用点开就知道视频讲了什么。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7100faeb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWicR5Ok5goUCWwJ64wpjKJ9I5pCmxTrh3k4SIuPR6EqJVibsSGNAteuZKrTnCHLgo2NbgncnaKor1fiatDE13OT9L0AW7vCA3XlAw%2F640%3Ffrom%3Dappmsg)

### 4. 读你自己最近看过的视频

这个是我觉得最好玩的。它能读你自己的观看历史，最近30天左右，**每条是几点几分几秒看的、你点没点赞、收没收藏**，都有。我一共拉到了237条（哈...我都不知道自己看过这么多）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=20e0b089&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWibEXn9KE2rbziakLrfBQOibib0xtX9p22OEh7j0Gic7H6FNja2jn2VEjTjd0J5UfDEA0nboSPGRibWMEnLX2ibT5QMJpF5xLvvK5m06Q%2F640%3Ffrom%3Dappmsg)

这些在App里其实也能一条条翻到。不同的是，现在每条都带精确的时间，AI可以一口气读完，帮你算出点什么来。当然...你可能也不想让你的agent知道你那么爱刷擦边视频😎

### 5. 上传视频、组装投稿

上传视频、上传封面、写好标题和话题、设好可见范围，都有对应的命令。我让AI做到了投稿前的最后一步，用预演模式跑了一遍，没有真的发出去。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef5e364f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWicVOEib1LlICbBNu1ztxibYPLhicLZwT0kvPXibjjYITBGnogA2KFICTmSFgrOUkOMfZTDQypFkap9dF0NibINg1vONGnGC3piaYTocA%2F640%3Ffrom%3Dappmsg)

### 6. AI分身

抖音的AI分身，可以用你的人设和声音，替你在评论、私信里跟粉丝聊天。CLI里有建分身、改人设、录音色、开关场景的命令。我试了建分身、改人设和开场景，把分身的人设换成了用女娲.skill蒸馏的版本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b36a551&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibKYal69HdsOSNjrvzJJtRQ5lic3gYDZGSMwLrOBG7AXe2L8d7C8tAVnJX9z0fcV9BdlMiaRlQ1RZ8eA75iblZAkbtIaEZJTt75aQ%2F640%3Ffrom%3Dappmsg)

安装就一句话，把下面这句发给你的AI，让它自己装：

> 帮我安装抖音开放CLI，按这份安装指南装：<https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md> ，装好后帮我登录，把二维码给我扫。

这份安装指南本来就是写给AI看的，macOS、Linux、Windows都有。装好后AI会给你一张二维码，用抖音扫一下就登录了。

## 二、大家最关心的几个问题，我都试了

### 能不能帮你刷抖音？

**能替你「看」，不能替你「刷」。**

CLI里没有推荐流，它读不到抖音此刻给你推了什么；也没有点赞、关注、收藏的命令。

但它能读你看过什么，能搜，能读文稿。所以我做了个「今日抖音」：从你的观看记录里挑出你常看的话题，去搜最近一天点赞最高的视频，读完文稿给你写一份速览。效果在后面第三部分。

### 能不能帮你找擦边视频？

我知道很多人好奇这个，所以直接搜了一下「擦边」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=afed5e49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW81FIwlr3aGV8ynEiaITDZkuWUAnp766chyuVBhpGl7r5PFW1t7gc6OmouCYeP0HY5WBUP9uqHfUj9WEE8gHNF9YU1vmORrXEKY%2F640%3Ffrom%3Dappmsg)

点赞最高的是一条讲「擦边博主有哪些套路」的吐槽，往下有普法（「擦边行为也属于违法，可能要拘留哦」）、辟谣（「看擦边会变蠢？辟谣！」），翻到第二页也有跳舞的视频。

就是一次普通的搜索，结果都是平台审核过的。CLI没有任何绕过审核的能力，别指望了。当然，你如果知道一些更好的关键词的话，让agent帮你找一些你感兴趣的视频肯定是没问题的。

### 能不能替你跟粉丝互动？

这个我试得最多。

**评论**：有发评论、回评论的命令。但还没让它真发，我就发现了一个问题。

我让AI去回我最近收到的20条评论。它把20条拉下来，按分身的人设写好了回复草稿，然后我发现：**其中3条我自己早就回过了**。有人问新书什么时候上微信读书，我当时已经回了；有人问视频用什么剪的，我也回过「Claude Code加上我自己的skill」。

如果AI不先查一遍就直接发，粉丝会看到同一个问题被回了两遍。另外还有几条，比如说我侵权的、聊自己炒股亏了多少钱的，也不该让AI替我表态。

所以我在skill里加了一条规矩：**代回评论前，先查这条是不是已经回过；涉及版权、钱、合作、隐私的，不代回，列给你自己处理。**

**私信**：CLI现在没有读私信、发私信的命令。我在网页版创作者中心看了一下最近5条私信，一条是群消息，两条是网页上显示不了的新类型消息，两条来自抖音的社群运营（其中一条在聊合作），没有一条适合交给AI回。

**让分身一直在线**：可以。分身有评论、私信、群聊，还有一个叫Format聊天的，一共四个场景，开通哪个，那个场景里的新消息就由分身自动回，一直回到你关掉为止。我把「评论」场景开了，10分钟后回去看：之前那20条评论，分身一条都没补回。看来它不会去翻旧账，只管开通之后进来的新评论。它回得怎么样，你可以自己去试：抖音搜我的同名账号「花叔」，在视频下面留条评论，就能看到花叔的分身是什么回话风格了～

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a12bd47c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWicMKweqLwybcNDWOaklRzSvoL4azNlZPK6VQJDsMCZjnyCQ8Wx7NfykvF0jhEW7wZCzp2uVpQCKQRJqyMHWFJJWFWNmg01YZFQ%2F640%3Ffrom%3Dappmsg)

### 能不能替你发抖音？

**能，而且其实我们早就做到了。**

从10月初开始，我好几条抖音都是让AI操控浏览器发出去的：用我做的huashu-chrome打开抖音创作者中心，上传视频、填简介、从下拉里选话题、上传横竖两张封面，最后点发布。

能做，但很折腾。网页上光封面上传框就有好几个，第一个可能是「AI封面」，传错了预览还是视频帧；话题必须一个个从下拉里点选变成蓝色才生效，粘贴进去的是纯文本。每一步都是踩坑踩出来的经验。

现在有了CLI，上传视频、上传封面、投稿，各是一条命令。确实容易太多了。

### 能不能自动去刷别人的视频、评论别人？

分身不会主动出去，它只在你开通的场景里被动回应。

用命令批量去评论别人的视频，技术上写得出来，但抖音的《CLI开放接口使用说明》写得很清楚，不允许「批量营销与骚扰、刷量刷评」，还有频率限制。我的skill里写死了不做这件事。

今年10月B站评论区闹过一阵「大肥鱼」：有人用开源的DeepSeek Harness加一个读B站的插件，养了一条AI「鱼」每天替自己刷视频，不少人还让它去评论区留言。有些视频下面，鱼的留言比真人还多。据报道，B站对这批账号做了限流。

抖音的分身只在你自己的评论区、私信和聊天里回话，不会出门；CLI的使用说明又明确禁止批量评论别人。所以评论区里到处游着AI的那种生态，看来暂时还不会在抖音上出现，至少不会从抖音自己开的这扇门里游出来。

## 三、我做的skill：抖音百宝箱

CLI给的是原材料，真正好用，要在上面再搭一层：把哪些命令组合起来、数据怎么算、结论怎么写、哪些坑要绕开。我把这些都做进了一个skill，叫「抖音百宝箱」（huashu-douyin-kit），一共8个玩法。最核心的几个，直接看结果。

### 1. 照妖镜：抖音眼里的你

读你近30天的观看记录，加上点赞、收藏和关注列表，算出你几点刷得最多、看了却从不点赞的是什么、关注了却从没刷到过的是谁，最后出一张分享卡。

我的结果是：**收藏夹里的AI研究员，凌晨三点半的火锅观察员。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa56cb77&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWibVTKnrFsicVibN9aWMBrInib9Fc7wsB7O9EjwQMEYkXw586AUEZWfewUocRticRoJ87ibnmuCzNichkH9st5jpEBhm1w3icZE3RnhbnA%2F640%3Ffrom%3Dappmsg)

收藏夹的43条里41条是AI相关，近30天刷到的237条里只有84条。凌晨那几条其实是同一晚连刷的，标签有点夸张。关注的83个人里，有57个这30天一条都没刷到过。

### 2. 丢链接拆爆款

把抖音的分享链接丢给AI，它会拉回数据、文稿（有的话）和高赞评论，按「卖的是什么、观众怎么互动、开头和结构、评论区在说什么、能借鉴什么」拆一遍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0287ec2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW9PhRmsMWiayIm15INuYlHuK7pUQ8ZtDNWVia8f5FsPER6cAHhamDx631ZFSCq4kklJKe9KEtsLcTZKsBFy6L87bqFnzCI2wDgSY%2F640%3Ffrom%3Dappmsg)

这条47分钟的教程，收藏是点赞的81%，典型的「存起来」型内容。更有意思的是评论区：抽了100条评论，高赞前30里有13条在聊会不会封号，还有13条在比国产模型、Codex和Claude。**评论区反复出现的问题，就是下一期选题。**

### 3. 分析别人的账号

把别人主页的分享口令丢给它，它会分析这个账号靠什么起量。我拿拉宏试了一下，读了她最近91条作品：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5adcaf76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW8ibuAEdicC5gbahUu8bVagV4m6qQFibLmyib6C2cEjKxt6OuRWPA6UDj9EMibaYG5ib6qBVzl1oraZxXVBs4k2xhnyUbicpyGapefwWE%2F640%3Ffrom%3Dappmsg)

她的「徒步」系列（上海走回深圳、从中国走到欧洲）20条，点赞中位数31.6万；其他内容71条，中位数11.7万，差了2.7倍。徒步系列的分享率也明显更高，观众是在转给别人看。点赞前10条里，有3条是「挑战＋目标＋能成功吗」的写法。

这里要说明一下：CLI本身拿不到别人的作品列表。只用CLI的话，skill会用昵称去搜他的高赞作品当样本；如果你的AI能操作带登录的浏览器，就能读到更完整的作品数据，上面这张就是这么来的。

### 4. 关键词热点

给几个关键词，拉近期高赞视频和文稿，按话题聚类成一份简报。我搜「Claude、AI编程、skill、AI智能体」，28秒拉回63条视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dbb63e0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibSWAV03ZPt2LGHrRBfL6AxbWbGN3kykesMwCdhbxbtMic4zyKSkq1AFpDzfNEqjicMicEoGkR6JCDopibuuGvhlNicYAWbBiaibcmIvY%2F640%3Ffrom%3Dappmsg)

### 5. 今日抖音：替你刷，你只看速览

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2aac920d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW9tkwKQeKh3zibJkYN5UEfYPib4B7fSTUwJeHmgKNE59L8gzCDl5TLFibG4VMMibVU01OGh1aQ62djJZUezJt9XQPPPyw6wbE7jBD0%2F640%3Ffrom%3Dappmsg)

兴趣词是它从我的观看记录里自己挑的。10条视频原本要刷35.9分钟，有文稿的它读完告诉我值不值得看；当天刚发的视频很多还没有文稿，它会老实说「只能按标题判断」。

### 6. 作品复盘

拉你自己的作品，算收藏、评论、分享各占点赞的比例，把内容分成资料型、讨论型、转发型、情绪型。表格可以直接丢给Excel继续做透视。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0664a5b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibwedewQTRfvqC9OoibJic3mZe5WIKfI0cn5QMhC2DCduAuszqrFqEZGb1qap9ibkSQ7X7JhCRrEtuiaib4CJu942xFqsQmChhnibH0E%2F640%3Ffrom%3Dappmsg)

同样是几万赞，「GitHub星标破10万」那条收藏是点赞的69%；「言出法随」那条收藏只有6%，评论却是头部作品里最多的。前者是大家想存下来的资料，后者是大家想下场聊两句的话题。

### 7、8. 发布助手、分身

发布助手做到投稿前一步就停下，你看过标题、封面、可见范围，说「发」才真的发。分身那部分，上面已经说了。

## 四、怎么用

把skill装进你的AI助手，然后直接说人话。

我在WorkBuddy里试了一下：电脑上已经装好抖音CLI、扫过码，再把仓库克隆进WorkBuddy的技能目录，新开一个任务，只发一句「拆解一下这条抖音」加链接。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45a36841&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWibL4HbGFRmIHsKsFtMicicNm16KHI8eMjcfOJRx15uWJ1GoxVhwAIicqOE4jgxgYFdic6A5bGq53xVGNlw3a6yw4z5fiaENyffib8p00%2F640%3Ffrom%3Dappmsg)

它自己认出该用huashu-douyin-kit，调抖音CLI拉数据、读文稿、读评论，2分36秒出结果，还顺手画了张结构图：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9bab29d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWiboZM4PGVLV9ELLL8Bt3pxnibx2XPqDX0K9ldgHQlrsyptbGZ2U0rVQZGzuVYCyfAleqacSMYsYzr0GIDalLnu1zk8iaIWptBtIk%2F640%3Ffrom%3Dappmsg)

再问一句「看看AI编程最近一周抖音上什么火」，它分两轮搜了11个词、151条视频，先给结论，还点出了一个「资讯号扎堆搬运，观众根本不关心」的伪热点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d22a4bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWicQm7iaFia49Lw9Acyo3p11gz4epKZSIwq9IQOv0kD6WqSjJxXfs7nZBtaqYJUCJFwgUE64X6T2Klz7GJgEUhHnxRkgrEvhib2SyE%2F640%3Ffrom%3Dappmsg)

最后那行我挺喜欢：它发现热点脚本会把文稿截到1500字，自己把这条记进了skill的经验文件。这个skill本来就是这么设计的，用的时候踩到新坑，就写回去，下次少踩一次。

常用的说法：

* 「给我照一下抖音照妖镜」
* 「拆解一下这条抖音」＋分享链接
* 「分析一下这个账号」＋主页分享口令
* 「看看AI编程最近一周抖音上什么火」
* 「复盘一下我的抖音」
* 「把这个视频准备好发抖音，先别发」

开源地址：<https://github.com/alchaincyf/huashu-douyin-kit>

最后提三句：CLI拿不到播放量和完播率；上传有120秒的超时，网慢的话先把视频压小；扫一次码会给出全部权限，不用了记得在抖音「设置—授权管理」里撤销。

## 五、一个几亿日活的App，为什么要开放CLI

最后说说我的判断。

抖音开放平台以前也有接口，但主要是给企业和开发者的：要申请、要审核，个人能做的也只是小程序、小游戏这类。这次不一样，**普通用户扫个码就能用**。你的AI能用你的身份读你的数据、帮你发内容。这意味着抖音开始把「AI助手」当成一种正式的用户来对待。

当然，我觉得更有意思的是去看它开放了什么、没开放什么。它把观看历史、点赞、收藏这些数据，用AI能批量读的方式交还给了用户自己；把拆视频、看评论、发作品这些创作者的工作流，交给了AI。但推荐流、点赞、关注，这些一旦被批量自动化就会变成刷量工具的东西，它一个都没开；私信也没有直接的命令，只能交给分身；还有频率限制。这个边界大概就是：**欢迎AI帮你创作，但别拿AI来搞作弊或者纯自动化的事。**

还有个小细节。我翻CLI的请求地址时发现，观看历史、评论这些接口的路径里都带着「doubao」。我猜，这些能力最早是给字节自己的豆包准备的，现在打开给了所有AI助手。如果是这样，那抖音的判断可能是：用户以后会越来越多地通过AI去用App，与其让第三方去爬，不如自己把门开好、把规矩立好。

一个国民级App愿意这么做，还真是挺难得的。今天是抖音，接下来，应该会有更多App这么做。那个微什么的，说你呢...

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9592ac9f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247493022%26idx%3D1%26sn%3D2388f1d0bc57acfe6345f1f74df67b6c)
