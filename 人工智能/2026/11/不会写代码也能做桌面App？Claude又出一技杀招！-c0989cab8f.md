---
title: "不会写代码也能做桌面App？Claude又出一技杀招！"
source: "花叔"
category: "人工智能"
score: 78
published: "2026-11-25T12:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492912&idx=1&sn=93a07c5b021e4c12db4de2be2b40421e"
tags: ["Claude", "Artifact", "桌面App"]
---

# 不会写代码也能做桌面App？Claude又出一技杀招！

Claude支持将artifact一键安装为Mac/Windows独立应用，无需打包签名或配置API key。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg2OTA1OTAxNA==&mid=2247492912&idx=1&sn=93a07c5b021e4c12db4de2be2b40421e)

## 内容

原创 花叔 2026-11-25 12:46 澳大利亚

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=578b48fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FaNEfzwzDSW9Deel44IrSPoialoNBUPxyRKWIOs7BmRRibHINTTQUbrVO1biauavvZw7icZT3kqLKvpBYBEjUMqu37SWrnYbA0evYMh6zao5U5AE%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=010e5107&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibNBRVMFSXocVD1eJ8yY0QdouQITNLMqxGXe7DAzvxGzLTYG1jo73UtVfQarSOCArmwibYa44yztdTVPicYiawcUibNLvaYtva3C6A%2F640%3Fwx_fmt%3Dpng)

今天凌晨，Claude做了个不大不小的更新：**他们把做桌面版app的门槛也打下来了！！**

更具体点来说的是，这个功能就是在Claude里做出来的artifact，现在可以装成Mac和Windows上的App了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fab3c390&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSW9RGzcc0mbjgBESyXK42NLviaXfejnG54xibFel4H1pRL5Dy0NicSDiaibia1BD26w1YrENTkC1tUEQpM6bRqq9hGdvgEmxEbUwesjDc%2F640%3Ffrom%3Dappmsg)

我仔细看了看相关的帮助文档和发布文章，给你们整理了一下它到底能干什么、意味着什么。

## 一、artifact装成App，到底是什么意思

artifact就是你在Claude聊天里让它做出来的那个东西，可能是一个网页、一个小工具，或者一张能交互的图表，平时它就直接展示在聊天窗口右边。

这次的变化是，在Claude Desktop里打开这个artifact，点标题菜单或者Share里的「Install as app」，确认一下，它就变成了一个独立的App：有自己的图标，有自己的窗口，Mac上放在家目录Applications下面的Claude Apps文件夹里，可以右键「Keep in Dock」钉在Dock上，用Spotlight也搜得到；Windows上在开始菜单和桌面快捷方式里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98ebc288&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FaNEfzwzDSWibTQQFcK0LEK0IgIJRy5ogWicAbGbvsibVzibSs9Cx95DWibHbG28BfLf7U77GGzbNKbibPjfyKj1pv8sROo37gkwdF0dR5UhzzvjDA%2F640%3Fwx_fmt%3Dgif)

虽然写代码这件事我们早就可以让claude code、codex等代劳了。但其实开发桌面app还有些额外的门槛的，比如打包、签名，或者你要做一个带AI功能的小工具的话，还得自己想想办法接app，搞服务端。

但是Claude 上了这个能力之后，其实就等于，你平时给自己做个非常个性化的app工具的话，你完全可以不用打包，不用签名，用的是你自己的Claude账号，所以也不用API key，不用另外登录。

说起来，打包这件事我是真的被折磨过，最早我在2023年用ChatGPT做豆瓣读书的Chrome插件，往Chrome应用商店传的时候一直提示根目录缺文件，后来发现是我把整个文件夹打了包，应该进到文件夹里面再打包，最后还是把压缩包丢给ChatGPT的code interpreter才解决。

还有个细节，装好的App和原来的artifact是同一个东西（可以理解为一个线上的app），你或者其他有编辑权限的人在聊天里把artifact改了，App也跟着变，不用重新装。

## 二、那...到底能干些啥

发布文里列了几个Anthropic公司内部员工做的演示App：Linnet是一个带图层的图片编辑器，Phosphor是一个看起来像电影布景里的文件管理器，Sift可以设文件夹规则、让Claude帮你整理文件，Tern是一个旁边坐着Claude帮你解释命令的终端，Vitals是一个住在菜单栏里看电脑性能的小工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b217fd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FaNEfzwzDSW8oKIPibCwQQxX7vo9fdZKUPR4FzI6icmHYyNzFkM7pufOhEBXXg0yegqRNNyOIopmGlWdkoicp3icQqChf8Kv0f8dcFRTxzibNHVNs%2F640%3Ffrom%3Dappmsg)

Felix Rieseberg（@felixrieseberg，12.3万粉）差不多同一时间也发了一条，原话是「No coding skills needed!」，不需要编程技能，后面附了他自己做的一组演示合集。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34d686dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWiclXJzLJ0J1BPolDr2pejBmOxt0u1XJic0UAysFV3kYWLjPbc8icYicia3xtD58IlB0qVIibyiaerP9PCL0mN4RIyX0qBlC76M7EgSH0%2F640%3Ffrom%3Dappmsg)

帮助文档里给了不少入门版的例子，比如做一个住在菜单栏里的番茄钟，做一个每小时提醒我起来拉伸的小Mac App，做一个把文件夹里的照片按日期重命名的Windows App。

我2024年9月录过一期Cursor教学视频，让AI按图片里的文字批量重命名本地图片，当时特意没预演，从0开始录。中间还是遇到了不少问题的，而且做完的工具还是个python脚本，后面想要复用其实挺麻烦的，但是现在如果这变成一个可以装在桌面上的app的话，那事情确实就简单多了。

你很多个性化的需求，都可以让Claude来帮你做，只有一个人的桌面工具，似乎也变得值得做了，SAAS行业看见这个肯定挺不高兴的。

## 三、以及，你可能关心的权限问题

权限一共分三层，你可以根据你的需求给不同app赋予不同的权限：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c4c40ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSW9Sc98JQy4bicvuLvUTtg3Kd5mYnUruuuvQDamzhQFWa7nvJeY9X7yWiaGLP10uS8ibicZpmDFTYvo2raaicjdicryouJKNF3FsnGHqk%2F640%3Ffrom%3Dappmsg)

默认那层，它只能做浏览器里能做的事，你就把他完全当成一个网页，电脑上的图标理解为快捷方式就好了。

第二层是四项App权限，发通知、全局快捷键（你在用别的软件时它也能响应）、悬浮在其他窗口上面（还能读到鼠标在屏幕上的位置）、菜单栏或托盘图标，每一项都单独问你允许不允许。

第三层是「完全访问这台电脑」，可以跑程序，读、改、删你的文件，而且不再逐次询问。帮助文档在这一项上加了一段警告：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb888918&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FaNEfzwzDSWibGicTPDfsCuHk4AibdLXDkaJ5Ie7I9yY6Pd13yoXGcTZnzTKcdqhGJMqRb6Wn63XaFPF4RqNx6zGYAias71ssN9L1jjABGJFdlZk%2F640%3Ffrom%3Dappmsg)

几个规则我摘出来：

* 「允许」只对当前这个版本有效，App有任何更新，哪怕是你自己改的，Claude都会重新问一遍；
* Anthropic不会在你安装之前审核这些App；
* App如果从别的网站加载代码，那部分代码可能变了也不会重新问你；
* 个人版（Free、Pro、Max、Ultra）里，完全访问只能给你自己做的App开，别人分享给你的App一般申请不了这一档；
* Team版功能默认开着，但完全访问默认关，要管理员打开；Enterprise版整个功能默认关。

所以默认权限下，它只能做浏览器里能做的事。完全访问一开，就是能跑任何程序、读改删你的文件，没有明确需要就别开，自己做的App建议也先从默认权限用起。

## 四、几个限制

* 现在是beta，在灰度，需要Claude Desktop 6.28899.0或更高版本，没看到这个选项就先更新；
* 只有Mac和Windows，Linux、网页版、手机上都没有；
* 打开App要联网，并且登录着Claude；
* 做App和App向Claude发的请求，都算进你套餐的用量；
* Docs、Slides、Sheets这类用模板做的artifact，还有旧版artifact，装不了。

还有一个挺有意思的小限制：Mac上Claude用computer use操作电脑的时候，能看到你装好的这些App，但没法点它们、往里面打字。

## 五、另外一些进展

同一天早些时候，这个账号还发了一条MCP两周年的帖子，说要把Skills over MCP和Tasks带进Claude，也就是MCP服务器除了工具，也能带着skill一起发布，按需加载。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cda2bc01&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FaNEfzwzDSWic8yyjrA91ribDBicF6icQGxlicDqELoKm64tIQ8tg6sb1npic64wIm6tUucqu49bJTFwia8fKgFA0gW2RUcc6re6RDZ7S7BHeSblazI%2F640%3Ffrom%3Dappmsg)

再往前一天，它刚发了Claude Ship，让Claude审PR、修PR，还能按规则批准PR。

所以，虽然看来Claude有好几个员工离职去OpenAI了，但是他们做事的进展似乎一点没忙下来，感觉他们用Agent去执行产品迭代的速度也是一直在加快。虽然我们有一万种理由不喜欢Anthropic这家公司，但是以现在Claude模型的能力和他们产品的变化来说，这又是个你不得不关注，压根忽略不了的公司。

如果你也在用Claude桌面端，可以先更新一下看看有没有这个选项，做个小东西装上试试。觉得有用的话，点个赞、转给身边也想自己做工具的朋友吧～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=09fe5b1d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg2OTA1OTAxNA%3D%3D%26mid%3D2247492912%26idx%3D1%26sn%3D93a07c5b021e4c12db4de2be2b40421e)
