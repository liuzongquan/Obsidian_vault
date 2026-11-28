---
title: "刚刚，Anthropic放出两大更新：网页一键变应用，MCP全面升级"
source: "AI寒武纪"
category: "人工智能"
score: 85
published: "2026-11-27T19:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520530&idx=1&sn=d8cfb94f87e4496a2207b9de877fd21a"
tags: ["Anthropic", "Install as app", "MCP升级"]
---

# 刚刚，Anthropic放出两大更新：网页一键变应用，MCP全面升级

Anthropic上线Claude网页工具一键打包为本地桌面应用，并升级MCP协议支持技能传授、长时任务与人工确认。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247520530&idx=1&sn=d8cfb94f87e4496a2207b9de877fd21a)

## 内容

原创 心兰 2026-11-27 19:03 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eeccb4b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKqEFeicU30GnVia4cpjFkicqaZGhfeoevefibyHK1SqicvbjSibmyxhN9yiarM1jOcIg1PlX6cKQhN1I3KmmKia8QvMa2aPkYOicmTkjia9I%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3e528d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKribqBWjd9ia4JrYy4aXCjNQbcXRJNYTlwMKK1VW9SSeg5D52N1DB1qdfD1FbSgoYI49R8bxAGuYENZTBnDASnn42ydSsEFoe3kk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

Anthropic刚刚同时放出了两项核心更新：你平时在Claude里生成的任何网页小工具，现在能一键变成Mac和Windows的电脑本地软件；同时底层的MCP协议全面升级，支持直接向Claude传授成套技能，并放开了后台长时间任务和中途人工确认。

### 网页秒变本地应用，直接接管通知和菜单栏

你随手在对话框里生成的网页、看板或小工具，现在有了一个专门的选项：Install as app。

点击之后，它会变成一个带专属图标的电脑独立窗口软件。

它完全脱离了网页聊天框。

只要你在对话里修改了底层代码，桌面上的软件会自动同步更新。

整个过程不需要你去编译打包，不需要折腾复杂的代码签名，也不需要额外配置API Key。

只要你的电脑登录了Claude账号，它就能直接跑起来，产生的消耗直接计入你的套餐额度。

更关键的是，它开始真正进入你的操作系统环境。

它可以常驻在Mac的顶部菜单栏，或者Windows的右下角系统托盘里。

当有事情需要你处理时，它能直接给你弹系统原生通知。

Anthropic员工自己用这个功能做了一批示范工具：

Linnet，一个带图层功能的完整图像编辑器。

Phosphor，一个电影质感的文件管理器。

Sift，一个能按设定规则自动整理电脑文件夹的工具。

Tern，一个旁边有Claude随时答疑的终端。

Vitals，一个常驻在系统托盘里监控电脑硬件性能的小挂件。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2c03790&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKp7bapJJA3fwEgicU9NXqRQ0nUeIennFeFUNlCOKKkwHduHa6PV1WM9IM7f3FYibVfosRQEl2jXCFHqhzeKLvUwK5GLjkWfFr81U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为了防止外部软件恶意读取电脑，Anthropic把权限严格切成了三级。

第一级是默认权限，功能范围和普通网页浏览器完全一致。

第二级是应用权限，可以申请置顶窗口、监听全局快捷键、发送系统通知。

第三级是完全访问权限，软件可以直接运行外部程序，并且可以在你的电脑里读取、修改甚至删除文件。

完全控制权限只能授权给你自己做的应用，或者企业内部同事做的应用。

由于Anthropic在安装前不会人工审核这些软件，每一次应用修改代码更新后，Claude都会强制弹窗，让你重新确认授权。

目前这项功能已经在所有套餐中开启测试，企业管理员可以控制开关。只要保持联网并登录Claude即可使用。Claude自带的Docs、Slides和Sheets目前暂不支持打包成应用。

### MCP协议大升级

在桌面软件之外，MCP协议迎来了上线两周年以来的最大一次功能扩充。目前这项协议的SDK月下载量已经突破7亿次，生态内积累了超过1万个连接器。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd4880b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKrQvib96wqibP9HIPLF2XdyZf8h57CWJzFw4LTRa84o86cw9dfHgM99XgXOCb0IB5C9yjJxePvD8RnYicicVpJbibKfPQpBNHg7Iw4g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第一项更新是技能传输功能进入公测。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13050236&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKoXW6IWE51icJYAkpOicZKByLklplBbah8qGUtkKah9zfdU8whOGjcnT9W7EyKa02KxjYN6SAicia9wBjLeco9VrUCdA1FCEbBog0k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以往外部服务器只能给Claude提供工具接口，告诉AI自己能调什么API，但没办法教会AI具体的业务步骤。

现在服务器可以直接把整套工作流和专业技能打包塞给Claude。

这些技能只有在真正需要的时候才会动态调入，平时完全不占上下文空间。

服务器端更新了技能，用户端不需要任何安装操作就能自动同步。

Shopify正在用这个功能教Claude全流程设计和修改商户网店。

HubSpot用它引导新客户完成系统配置。

Atlassian用它调用深层的组织上下文做复杂分析。

Carta即将上线通过上传文档起草和发放股权。

这项能力目前面向Pro、Max和Ultra套餐默认开放，Team套餐由管理员开启后可用，Enterprise套餐随后跟进。

第二项更新是长任务后台托管，这项功能已经正式可用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea65b6d0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkJjlNiczXgKpUyHiaX7ic5nfyLuIGdOibqdy21Um3fhsOwic0XbvHebZ1ibZB1ez1o3WyFPibRNEUMBibcEU0HTzESFjagUia4CPUtY0Elickv983zOu8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

过去Claude调用外部工具，必须在原地干等结果返回，才能继续往下走。

现在上线的Tasks功能，允许Claude把耗时很长的大工程，甚至一整个智能体工作流，全部丢给外部服务器在后台去跑。

Claude把任务甩出去之后，自己可以继续响应用户的其他需求。等后台全部跑完了，Claude再把结果取回来。

ZoomInfo已经用它来跑深度的企业和联系人调研，原本需要用户来回输入好几轮提示词，现在后台一次性默默做完。

第三项更新是中途交互确认，同样已经正式可用。

当AI在执行任务中途，遇到了需要花钱或者删除数据的关键节点，外部服务器可以随时暂停流程。

系统会弹出一个表单或者链接，让用户当场审批确认。用户确认完毕后，系统在刚才停下的地方接着跑。

Supabase在创建付费项目和执行破坏性SQL前，会通过这个机制向用户确认成本和风险。

Railway在删除服务前会停下来弹窗询问。

GitHub在删除代码仓库前，强制要求用户手动输入仓库名称确认。

第四项更新是文件直接传输，即将在近期上线。

Claude之后可以直接把PDF、数据表格和图片原封不动甩给外部服务器，这些文件内容不再需要硬挤进对话上下文窗口，帮用户省下了大笔Token。

为了支撑这些功能，MCP底层也做了重构。

通过引入工具按需检索机制，在挂载大量服务器的场景下，上下文占用直接砍掉了85%以上。

协议全面转向无状态设计，并加入了企业级单点统一授权扩展，还推出了支持在Claude侧边栏或全屏运行完整界面的MCP Apps扩展。

从这一次更新可以看出清晰的脉络：

你在对话框里写出的工具，正在被一键固化为桌面上的原生软件。

外部的服务器，也正在从单纯听指令调接口，变成能主动接管耗时任务、懂专业业务步骤、遇事向你请示的完整工作节点。

参考

<https://claude.com/resources/articles/skills-over-mcp-tasks-and-more>

<https://claude.com/resources/articles/install-as-app>

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：心兰

————————————————————————————————————————————————————————————————————————————————版权所有，未经授权不得以任何形式转载及使用，违者必究。———————————————————————————————————————————————————————————————————

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=03e9caa4&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247520530%26idx%3D1%26sn%3Dd8cfb94f87e4496a2207b9de877fd21a)
