---
title: "点一遍鼠标就能做成自动化技能，豆包工作这个用法有点吓人"
source: "AI寒武纪"
category: "人工智能"
score: 72
published: "2026-10-29T07:17:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519882&idx=1&sn=743cf6671efc736e39daaa58eaf09ced"
tags: ["豆包工作", "浏览器录屏", "自动化技能"]
---

# 点一遍鼠标就能做成自动化技能，豆包工作这个用法有点吓人

作者实测豆包工作新增的浏览器录屏与回放能力，通过录制点击操作自动生成网页抓取自动化技能。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519882&idx=1&sn=743cf6671efc736e39daaa58eaf09ced)

## 内容

原创 心兰 2026-10-29 07:17 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=672c1e85&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkJjlNiczXgKoBgvMibG8dciaeLqkFWLGRT9roVpCIv9Mq7E02VXtj5a4SXNiaibiayDpjfAENB9sZwLU2a7Rq7tLnBeLvqErzf4Zgia5FzSo84bL04%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9a61b93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKohpLTaa5FHq2Hv9eWQ3ozaTZKXIWtEHKGol4D8aGJe03EpGNSt9gJoBXcaVwGZlzuibgKzST07s7zolMnBQsmkOlibBsSmgePdg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

前三篇我和大家聊了在豆包工作里几个好用的垂直深度玩法，包括动效视频、无限画布与PPT联动和多Agent工作流。

[不用剪辑软件，我让豆包工作写代码跑通了动效视频工作流](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519514&idx=1&sn=23385b635a9e94bc9f9cb05570b1897c&scene=21#wechat_redirect)

[刚刚，豆包工作更新了无限画布，我测出了一套完整的工作流打法](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519603&idx=1&sn=3c7a2e7ab1e17032eab09891de0fa92b&scene=21#wechat_redirect)

[蹬得太猛了！我用一句话，在豆包工作里跑通全网爆款选题库](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519745&idx=1&sn=6d6d5faf6da445363b4340d4f1b89484&scene=21#wechat_redirect)

后台有位做采购的朋友问我：那些看起来很炫的场景，对传统行业有什么用？

比如，

查政策文件，找行业标准，下载招标规范。

普通人每天在里面反复搜索、点选、跳转、下载附件，机械操作耗费大量时间。

程序员写自动化脚本，也经常被里面的表单嵌套、弹窗拦截折腾到头疼。

今天接着测第四套非常好用玩法，用的是豆包工作最新的“浏览器录屏与回放”能力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27a35134&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKqDoXBScuo2dXgffZd2KKqIHomyvh4yczIJsqNSgGCU7w8wnhrvyJ4xOeIV1snuVIicAM4cwDbhWyYWDvaoibPg9BKiaQibgibjDRq4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我选了一个常用场景：去采购网，自动化抓取最新的政策文件与行业采购标准PDF。

### 第一次踩坑：必须在专用自动化标签里演示

打开豆包电脑端，新建工作任务，唤起浏览器录屏功能。

其实很简单，直接调用浏览器录屏与回放skill 启动录制

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=008bc69b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKocDP5bOuA1YEZcgC4IY6MMia56SbhBQWQoHYS141iadJVMyuNMicOs9a3hO15eVYia5THNV4j4VfENZpAbZxDUszL8lbR3MsccEt0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这里我犯了第一个错误。

我直接在自己平时的浏览器里打开了采购网，噼里啪啦点了一通，然后告诉它“完成”。

实际上是在豆工作内置的浏览器操作，浏览器窗口会自己弹出来

豆包工作直接提醒我：录制只记录那个带蓝色标识的「自动化」标签页。

普通网页窗口它是不会窥探的，必须在它专用的隔离环境里操作。

找到正确的蓝色标签页后，我重新演示了一遍：

在地址栏输入采购网网址。

选择政策法规栏目。

在搜索框输入“服务器”，点击搜索。

点开第一条搜索结果。

在详情页找到PDF附件，点击下载。

整个过程没有任何技术操作，就是普通用户的点按浏览。

按照豆包工作的提示操作就行

接下来豆包会分析你刚刚的演示操作，制作成一个自动化的skill，全程基本不用管，只需要做一些选择就行。

### 自动化的关键：底层排错

原本我以为，它无非就是把我的点击坐标记录下来，机械回放一遍。

接下来的二十多分钟，豆包工作在后台疯狂滚动的排错日志，直接看呆了我。

采购网这类老牌网站，底层前端代码很脆弱。

系统在把我的操作转成代码时，连续踩了几个硬骨头，但它全靠自己修完了：

第一个坑：表单定位失败。

网站的搜索表单是个无尺寸容器，布局高度塌陷为0。自动化程序以为元素不存在。

豆包工作自己探查DOM结构，把定位锚点改成了内部真实可见的输入框。

第二个坑：新标签页拦截。

搜索结果默认用新窗口打开，常规自动化脚本很容易在这里丢失目标。

它自动捕获了新标签的生命周期，实现了多标签页穿透追踪。

第三个坑：PDF下载通道异常。

页面内嵌了老旧的PDF查看器，点击下载按钮走的是浏览器扩展层，标准下载监听根本抓不到文件。

豆包工作在后台直接放弃了模拟点击，改用底层代码向网页同源发起请求，直接提取数据流下载。

第四个坑：协议冲突。

详情页是http协议，查看器是https协议，触发了拦截。

它自动改用更稳妥的下载方式。

第五个坑：外部网关504超时。

测试期间，服务器偶发了一次504超时错误。

它没有直接报错崩溃，而是自动给脚本注入了“网关错误有界重试”机制，等待40秒后重新拉取。

从选择器修正、内存泄露控制、协议对齐，到异常重试。

它自己写代码、自己运行测试、自己排查报错、自己重构逻辑。

最后一口气跑通了端到端验证，下载下来的《通用服务器采购需求标准》PDF文件，15页

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=063517d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FkJjlNiczXgKoYazNeHnBblzUzqMbbTicUicgAvaqJnwEiayoaqjyFxeOKtmlAd2vEa63udTficAFdEJEAyGGAHYCHavOkwbIZz1NNEM4kq4dnB5I%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

### 沉淀为固定资产：打包成专属Skill

全流程验证通过后，豆包工作并没有把这一段代码扔在临时对话里。

它做了一次系统封装。

它把这套复杂的抓取逻辑，打包成了一个标准的独立技能包：ccgp-policy-pdf。

并且自动把它安装到了我本地的专属技能库中。

现在，这套能力成了我电脑里的固定资产。

后续我再需要查任何行业政策标准，根本不需要打开浏览器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cfb5762a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKrySQujQJh3f2DY9IhO57F2l3Xic1FZGLQibV6pntDb3PGM3Q0ibgnsFbicVJhae4ad05CJGuRyPkyoCgF08EeHjxZhB02JnhNfDu8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

直接在豆包工作里输入一句话：

“用 /ccgp-policy-pdf 检索 操作系统 并下载 PDF。”

它就会在后台自动完成搜索、穿透、容错重试和静默下载。

如果你搜的词没有结果，它会明确反馈未检索到，不会中断崩溃。

### 为什么这个功能有价值

测试之前，我和很多人一样有疑问：做这个有什么用？谁会天天去这个网站？

跑完整套流程后，我理解了它的底层逻辑。

我们日常面对的业务系统，大多是这类体验不佳的平台：

公司内部搭建了十几年的老OA。

各地的税务申报与开票系统。

行业监管与资质审核平台。

这些系统没有开放API，界面繁琐，充满了各种兼容性问题。

以前要实现自动化，企业要雇专业的IT人员写RPA脚本，一旦网页结构变动，维护成本极高。

豆包工作的浏览器录屏与回放，把这件事情降维了。

业务人员只需要按照平时的习惯在屏幕上点一遍。

底层Agent负责在黑暗中把所有恶心的技术细节、异常拦截、协议冲突全部抹平。

然后交给你一个一键可用的技能。

最后再提一下福利：

网页搜索『豆包工作』下载电脑端，新用户领 30 天免费体验套餐；老用户每日签到领额度，签到 30 天福利额度很高。

大家可以拿自己日常最头疼的固定网页去测试一下，会有意想不到的收获。

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=58be71f5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247519882%26idx%3D1%26sn%3D743cf6671efc736e39daaa58eaf09ced)
