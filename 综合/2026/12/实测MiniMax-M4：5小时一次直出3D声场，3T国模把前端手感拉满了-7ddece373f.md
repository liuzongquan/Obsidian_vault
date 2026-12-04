---
title: "实测MiniMax-M4：5小时一次直出3D声场，3T国模把前端手感拉满了"
source: "夕小瑶科技说"
category: "综合"
score: 80
published: "2026-12-04T10:50:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247624012&idx=1&sn=e2cb65bc1620508ddbcd88bfdda4a1a6"
tags: ["MiniMax-M4", "3T", "前端实测"]
---

# 实测MiniMax-M4：5小时一次直出3D声场，3T国模把前端手感拉满了

KOL实测MiniMax-M4，称其前端与泛Coding接近海外顶尖，5小时一次直出3D声场模拟。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIwNzc2NTk0NQ==&mid=2247624012&idx=1&sn=e2cb65bc1620508ddbcd88bfdda4a1a6)

## 内容

原创 夕小瑶编辑部 2026-12-04 10:50 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f986bc3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOoEI9ocpOprCFyxlMT2ctKyUTbAticYdrZlg1OVf0JkKhGibibibwrzFjTPAGqFOcrR3eSCGxm63MFzh6admuFlUbqFwBpA4yDxmc%2F0%3Fwx_fmt%3Djpeg)

家人们，MiniMax刚刚把新一代旗舰基座**MiniMax-M4**端出来了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b58d0e59&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOIVicWWnUbX5YVcPQrHbY7l7FTkYNuXTV7Fy4yDYWAAAoZqrIqicgdEbucVKkiaDuSHHgW7sSXeLaoUBVkMVXTK5kZW98UsiciaOrM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

这是一个**3万亿参数（3T）量级的开源大模型**，同时也是目前**唯一支持大规模强化学习（RL）的3T级高上限开源底座**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0d9e295&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHNLPQxvHRd34HDz5o1H6uMcBicBZUum8HMAWzOlYgz2J0Z9kb64ajHDOnliaGdvGia9SibBIoVAiaEH7YJvgXPOBUG5yagy6eAyZ1mQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

整体能力冲上**国产SOTA**，正面对齐**GPT-6.2、Claude Opus5.5**等海外Frontier顶尖模型；

放在眼下的时间节点看，这个成绩真挺提气的。

最近大半年，海外GPT-6.2和Opus5.5轮番刷屏，另一头高端算力芯片受限、海外收紧反蒸馏限制的消息也没断过。圈里不少人都在嘀咕，不靠蒸馏、硬件又受限，国产大模型跟海外第一梯队的身位会不会被重新拉开。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7729c31d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOLzEmiboW6hbic3NlLzeT7EPu5OnE3bp8a71SeG5icibiaGWtmDElBH7APyCibTicXqqfMeGoTBxAxlg8akicHiaQrDVwlXEpxhmE9fXxE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

拿到内测权限后，我第一时间把**MiniMax-M4**接进**MiniMax Code**，直接拿四道跨度很大的**前端与三维工程**真题试了试水。

一圈跑下来，最深的感受就两点：

一是**前端和「泛Coding」追上了海外顶尖水准**。

二是**3T超大底座居然跑出了Flash级的速度与成本体感，**有点「头等舱的体验，经济舱的价格」的意思。

下面跟大家分享下我实测的四道真题。

## ◈一、长程Agent与三维物理建模

### ◽连跑5小时一次直出：给房子做套「3D噪音排查模拟器」

住过临街房或塔楼的人大概都深有体会，半夜躺在床上，耳边总有一阵挥之不去的「嗡嗡」低频声，可贴着墙到处听，又分不清到底是楼上、电梯井还是外墙空调传过来的，想做隔音都怕白花冤枉钱。

第一道题我就拿这个生活痛点考考M4：

用大白话让它搭一套仿真房子，把声音在屋里怎么穿墙反弹可视化算出来，**帮住户揪出噪音元凶。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=18edf3e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHPUFQm2OEBYb73ogIOh25es7y7gUXaBU8NzV5ngwCLtw7BibSicv6r6n2ibLebvOqNbu8QicWw26leN9F1E7Fedodb6NfbP7MZq7h8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MiniMax Code实测面板·连跑5小时17分钟、吞吐1.6亿+Token一次直出

挂上自动执行后我一行代码没改，M4自己连续干了5小时17分19秒，跑了364次请求、吞吐超1.6亿Token（缓存命中99%，速度稳在94～100token/s），一次就把整套系统完整交了出来。

这5个多小时里，它自己下载了64件真实家具模型，把整套户型切成**355万个6厘米见方的小格子**，从零写出三维声波模拟引擎，还自己写了**84项物理测试**挨个验算。

打开声音先看20秒实录：

演示视频：毛坯到精装对比→声波穿墙衰减→加装减振垫降噪（建议开声音对比）

拉近看西侧外墙，空调外机的100Hz低频震动正顺着墙体往主卧里灌，**床头噪音升到了40.0dB(A)**，已经超过了夜间37dB(A)的睡眠标准。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1bfd876&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F0hd8MxUumHNjZS8SKuAAFiaGnPLSQQy58GyaGw4RFq0ZMH71K40EL6vf6QrR0jZgcBZqh3JCicFYzCGJn6XWJjsJvwO1N9Vhnc6wKFtAHDjn8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

外机视角·100Hz低频声波穿墙灌入主卧，床头实测40.0dB(A)

切到全屋俯视图看得更直观：紫黄色的噪音高热区正好罩在主卧床头；旁边柱状图也把账算明白了，**空调外机一项就占了39.9dB(A)**，电梯和马路车流反而只是小头。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f91ce056&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F0hd8MxUumHNUlMB1pQkt5h1wibVhD3dcq7ytRia0a752f8T4mGVDypmv9PKicFKEXhicZlwmOTJOaTsZ8ny70xkdgJ2qFVvR8FXk9SmrUv9icOvo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

全屋人耳高度声压分布·热点集中在主卧床头，各声源占比一目了然

它还做了一个「顺藤摸瓜」的反向追查功能：把床头听到的噪音倒放回去，让声波顺着来路往回找，**亮黄色光斑穿过墙体，直接锁死在了西外墙的空调外机上**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b51c922b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F0hd8MxUumHOjqf693yHe2dOMmD6SMh14P456YwcFstEr7f2oXQhW9IpgvL4HgA7foFmYvqx8xj18t5MziacmwG7u1fpaswamibxiaz2GjMFw0s%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

声波反向追查动图·顺着传播路径倒推，精准锁死西外墙外机

定格画面里，系统直接标出了**外机所在的准确三维位置(0.3,1.3,7.0)**，不用凭感觉瞎猜就钉死了源头。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b91215e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHMIyBPbCIc0naib3DwlibaDkrfvd2TzB3DYeqjSIFLkaNq6hkwdqNrKAa16J7CF5Lmibc70tqib09w8xnv6zZ8mrPaFJYTNPVqd6QY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

全景定位结果·自动标出噪音源头在外墙上的准确坐标

找到病根就能直接在网页里试改方案：点一下「外机减振垫」，弹簧垫片垫进外机底下隔断震动，**床头噪音当场从红字40.0dB(A)降到了绿字28.2dB(A)**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94a3b72f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHN9ibItqdpEvBsuOLiaqekZKU8xbFsBfrFEDUNsGIUrHGF3OTO4icdHuf5EmKItqlIqMeUYrJD2zUA9X1JGiaFXRwhM20LJLMFeXAc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

加装减振垫模拟·切断墙体传声后，床头噪音从40.0降到28.2dB(A)

**放在一起对比改造前后**：装上减振垫就能压到世卫组织建议的30dB(A)以下；哪怕不施工、只把床往里挪开0.6米避开声波叠加区，也能降到36.4dB(A)。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e8713c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHPAbibD4zwqIREfLdTcdHV5oEiam4LsVlX9fYMXzKzh8IicoSPMyR72iaNNMCxRiaWaT4g6vFlfzssXNJFoOxkL3JjUOWibQFpwNLXIs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

同视角改造前后对比·改造前40.0dB(A) vs 加装减振垫后28.2dB(A)

**全程没人中途救场，自己连干5个多小时就把一套能查病因、能试方案的模拟器跑通了。**

看完了硬核物理计算，第二关换个路子，测测它在真实地理场景和画面审美上的还原功力。

## ◈二、真实地理数据与3D场景还原

### ◽诹访湖：用公开测绘数据还原《你的名字。》取景地

这一关我让M4用公开测绘数据，在浏览器里一比一还原日本长野县的「诹访湖」——也就是动画《你的名字。》里糸守湖的现实原型。

模型把日本国土地理院的水深高程、**0.5m～1m精度的激光雷达地形**和**沿岸两座城市的真实3D建筑数据**拼在一起，做了「白天」「黄昏（分身之时）」「彗星之夜」三套光影。23秒的完整漫游实录长这样：

演示视频：诹访湖3D漫游实录（高空鸟瞰→立石公园分身之时→湖岸波光→彗星之夜）

把视角切到海拔928米的立石公园观景台，**跟摄影师实拍的夕阳放在一起比对**：远处山脊起伏、湖湾弧度和岸边街区几乎分毫不差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3e38e7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHMuUqmIYUe6U7PuznyR3zTP92F2xxrj0nMZtLOfICPjlgcUXFJhpJZ59yiboEf6HlFeUic2RKxIX1xfsjIgIuEHicqo468zA18j38%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

立石公园同视角对比·左为摄影师实拍夕阳，右为网页3D实时渲染

**切到夜景模式再和实拍照片对照**，岸边建筑顺着山脚亮起万家灯火，夜空里的青绿色彗星映在湖面上，动画里的氛围感一下就出来了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7adebdd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOJ7iby6oCeLiaYcahRiaEOLjEzpLn28JIVhVv9icTNSaOCSjBITp3tpdj7zuzWyjEqeJrVO3U7vXHKA35CLaqz5g4vu5kPiaJDbFP8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

诹访湖夜景同视角对比·左为摄影师实拍夜景，右为网页城市灯火与彗星渲染

把镜头压低贴近水面，夕阳碎金般的高光自然过渡成夜色里的彗星倒影，**昼夜切换顺滑，没有生硬的画面跳变**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=41cc4691&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHNqzNwflpJNOiaAKHnYZZrMqySbpVPjib3WxNmXAyDZx6slBoTK0OTKO0IibwbnWybBpyZt3AUGCrw6VPyJxb9WW9zvr2ZwKibSwCg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

湖岸低视角昼夜切换·实时水面波光与天空色彩过渡

打开控制面板，左边能一键切换观景点、支持360°环视和键盘走动，右边还能随时拖动太阳角度看不同时辰的光线变化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62ad32e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHPBeo0fUGYiaQgWft6wJOP2kMEjM1AWS5ic1MhEhQJLGB5wlveHsZJpkEewmLVLiaPRlzrd20wHbOhb0ydJZ8OlibyoSVz8jzLAquA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

完整操作界面·支持多机位切换、360°环视与太阳角度调节

**有真实测绘数据垫底，M4把山湖地形和电影感色调还原得很到位。**那如果把现成的图片、数据和音频全撤掉，让它纯靠写代码从零创作呢？

## ◈三、代码直出视频与纯代码审美

### ◽《手搓：词元时代，一笔一笔》

第三关我不给任何图片、贴图和音频素材，专门测测M4这代重点打磨的**Code to Video（代码直出视频）**与纯代码审美。

模型自己挑了「手搓」「词元」「不烧心」等年度热词当主题，写了**2912行**代码，从头算出宣纸纹理、76秒古琴配乐和1080p水墨动画，还顺手打包成一个**8.36MB**双击就能玩的交互网页。

打开网页卷首，「手搓」竖排大字配红印章稳稳立在右边，淡墨远山配一叶孤舟，**第一眼就有古画宣纸那味儿了**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8304811d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHNCMRIz4UNjk8g1bibiaZOWeREtayYuI6fnExkjbtLX8tf1u06y2mWPHR21OHUm1PHiadDFA2sNbIYlgvy5Kl7GmicxoPeicPKfsFo4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

卷首开屏实拍·宣纸肌理、朱印题字与词元长河上的孤舟

先看这段**1分16秒的1080p完整原片**：伴着代码合成的古琴声，毛笔在纸上一笔笔落墨晕染，最后镜头拉远收拢成整幅长卷。

演示视频：1分16秒1080p完整成片（代码逐笔落墨晕染+合成古琴配乐）

切到交互网页往左拖，**鼠标划过河面会荡开一圈圈水墨涟漪**，水里漂着的「中式DNA觉醒」「不烧心」等热词跟着水波散开又聚拢。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a4f6fda&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2F0hd8MxUumHMx3KkD7iaric2qXLXWXr8NianMDWbw9YibzKibZJZrYoP8vbDlxBZQLB4ZCrEKjPwao16tJG6iar6lNZGrMNqpTGTlqsFFZfRUPRON0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

词元长河交互·鼠标划水荡开涟漪，河面文字随波流动

**滚轮放大到4.3倍看树梢细节**，毛笔干擦出的飞白、散落的墨点和红柿子质感，全是代码一行行算出来的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0db813f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHOQSAas2l7Yyd3oAxkhic9iauI5VOSxjL3HNqsvQWzcBIbYRuZicuPZw21bhfXCClqm4nnbqpZJrJAcS5RpB0mINSzVR1cnkokdCI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

4.3倍微距细节·代码生成的毛笔飞白、散墨与红柿子

**点几下卷尾的枯树枝还能亲手「种柿子」**：枝头多长出3颗留给过冬候鸟的红柿子，三只飞鸟顺势落上枝头，还会响起一声清脆的琴音。

点击枯枝种红柿·柿子从9颗涨到12颗并引来候鸟落枝

拉到卷尾收口，题跋与「不烧心」印章排布规整，**整张8640×2400的大画卷在电脑和手机上都能稳跑60帧**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29de825b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F0hd8MxUumHNH5r2A8oPXSKrjSsibYDib6jz9SH589fDUpcx7qAZdmA8dL7MxkovFWnVMDJ9a8yyn32Sh9K6dUVFK8vu1vM63CztShiccicmTyic8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

卷尾题跋与「不烧心」印章定格

**不沾一点现成素材，光靠代码就把水墨意境和互动细节全做出来了。**艺术创作过关了，最后再拿日常真正在用的内容网站考考它的实用工程功底。

## ◈四、真实业务数据与3D前端工程

### ◽「夕小瑶科技说」交互式3D星图官网

最后一关直接上真实业务数据：我把「夕小瑶科技说」攒下的**1248篇**历史文章和**1468万+**阅读统计打包交给M4，让它重做一座既好看、又能真查真读的3D官网。

模型用Three.js搭了一颗主视觉「解码星球」，把上千篇文章索引、字体和多线路容灾全塞进了同一个**4.86MB**的单页文件里。先看从首页到打开文章的完整录屏：

演示视频：3D官网全流程实录（首屏星球→四轨星图→实时检索→阅读抽屉）

首页右边是**1800个小方块拼成的立体星球**，鼠标拖动或者戳一下，表面就会荡开一圈光波。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=64e2694f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F0hd8MxUumHMF2qU5n02kQpfw0zj0XibEWWnWfqlt4rb772qZvrGiboBPZTrTMUQwLsm9C3rPCTiae3OeZhAiah4bWZ7stJ9q7J0w1GMgug9KWibg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

首页3D解码星球·支持拖拽旋转与点击光波反馈

往下滚进深色星图区，1248篇文章按栏目排成四圈星轨；**在搜索框敲入「DeepSeek」，列表秒级筛出69篇**，对应的星点也会同步亮起。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1e0a58cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F0hd8MxUumHMTic239NKSEAcktkaxFHqw4H5S2983MGgF4QvYkmQNiaYQAiaicMv6UcgiajQ8UxRVTDick4e3gWRNWA4Xx2I5og7FqDKA77maWQ5ZE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

四轨3D文章星图·输入关键词实时筛选并联动高亮

再往下滑到数据看板，**原本抢眼的3D星球会自动淡出退场**，干干净净把阅读榜单和34个月的发文柱状图露出来，一点不挡字。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6690333&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHOHHF8lgjyaV017DZ8JLGcCRaHf2awGnIiarBcnT96AoSwcbThlDzeYlGoqKiceOwb4pPanudjIvcszgCb5sGPjzVWBwqUGFdfN0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

数据洞察看板·背景星球自动淡出，图表清爽不挡字

**切到手机竖屏也排得整整齐齐**，没有左右错位超界；就算断网加载不出3D脚本，页面也会自动切回清爽的普通排版，不会白屏报错。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b96aed2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHMPia0QPlgVBCVqK12XQXys2nIlfdFeuV8SVEVAbmcyPtsic1yuD2C1Io0iaVVHEibeWjVCXLdOvaGAicWoiae9LWo74TvtYvKZAlSKA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

手机竖屏效果·排版规整无超界，保留完整3D交互

**四道题一路测下来，从5小时死磕三维噪音模拟、真地形还原，到零素材水墨动画和千篇级3D官网，M4交付的完成度确实让人刮目相看。**

## ◈五、算力受限下的破局：3万亿参数怎么跑出百字每秒

回头看第一关那张连跑5小时17分钟的面板，右下角那组数字其实挺耐人寻味的：**1.6亿+Token、缓存命中99%、生成速度100token/s**。

一颗3万亿参数（3T）体量的庞然大物，是怎么在高端进口芯片和显存受限的条件下，追平GPT-6.2，还能跑出Flash小模型般的手速的？

MiniMax这次技术报告的标题直接道出了核心思路：《Scaling Intelligence under Compute Constraints》（在算力约束下扩展智能）。

今天想把大模型训到全球顶尖水平，光靠预训练或蒸馏早就不够看了，真正拼的是**在3T大底座上做超大规模的强化学习（RL）和长链路试错。**

但大规模RL是个极度吃算力的吞吐黑洞，最卡脖子的就是芯片解码速度和显存（HBM）容量，MiniMax直接从架构和软硬协同上下手：

* **靠自研架构把国产芯片跑出高吞吐：**M4用自研稀疏注意力机制**MSA2**

  配合前瞻索引（indexer lookahead）大幅压缩长文本计算量、拉高并行度；训练上则先跨不同集群和芯片分布式训练多个行业专家模型，再通过MOPD策略合进同一个模型里。
* **做成全球首个不强依赖HBM显存容量的3T大模型：**到了动辄上亿Token上下文的Agent时代，显存往往比算力更先见底。MiniMax把**MSA2、MFlashKV与MInfer**

  推理系统打通，直接用**高速固态硬盘（SSD）分担一部分HBM显存的活儿**来存运行时缓存。

用国产芯片配常规SSD，**一点没牺牲3T大底座的智商**，反而把推理速度和调用成本双双打了下来；而国产芯片本身具备大规模扩产的条件，高吞吐又能反过来喂饱下一轮更大规模的强化学习，让模型越练越聪明。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c22f4624&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F0hd8MxUumHPXWdrCbP68SiaGq98ZB2VAibXqAaGOl4nia2ILrQUmYksZqdxuUgQZNz3HN8OB73YylgvD4UxpGrC2GnBuJjPw458FSaPjkr2f7M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

落到实际使用上，普通开发者能拿经济舱的花费，天天跑头等舱水准的顶尖模型（除了前端开发，它在复杂Excel表格公式核对回读、金融深度分析等日常工作里也很顺手）。

过去总有人担心，高端算力断供加上海外反蒸馏限制，会不会把中国大模型的上限锁死。

看看M4在国产算力上跑出的100token/s手速，再看看它连干5小时一次拿下的三维声场工程——**外部卡得越紧，逼出来的底层架构创新反而越硬气。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9545437e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5fknb41ib9qEyDKnkjcT4bd38ljNdEGscMzUYibunoJ8KWC3aUv6EUpdes1rbU2Kp7TQXqFwMicLuciaz9q7tiaI3UQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0689f713&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIwNzc2NTk0NQ%3D%3D%26mid%3D2247624012%26idx%3D1%26sn%3De2cb65bc1620508ddbcd88bfdda4a1a6)
