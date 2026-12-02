---
title: "共浏览不必再靠截图点页面：Shopify 工程团队在店面和结账页落地 WebMCP，结账评测快 2.7 倍、便宜 58%，下单须由买家确认 @ShopifyEng \n \n8 月份 Shopify 把 ..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 76
published: "2026-12-02T10:20:44+08:00"
link: "https://x.com/shao__meng/status/2127951065450762440"
tags: ["WebMCP", "Shopify", "结账快2.7倍"]
---

# 共浏览不必再靠截图点页面：Shopify 工程团队在店面和结账页落地 WebMCP，结账评测快 2.7 倍、便宜 58%，下单须由买家确认 @ShopifyEng 
 
8 月份 Shopify 把 ...

Shopify 在店面与结账页落地 WebMCP，结账任务快 2.7 倍、成本低 58%。

[阅读原文](https://x.com/shao__meng/status/2127951065450762440)

## 内容

共浏览不必再靠截图点页面：Shopify 工程团队在店面和结账页落地 WebMCP，结账评测快 2.7 倍、便宜 58%，下单须由买家确认 [@ShopifyEng](https://x.com/ShopifyEng)   
   
8 月份 Shopify 把 WebMCP 工具推到所有 Liquid 店面，随后也覆盖了最新的 Hydrogen 店面。9 月又加上结账页支持：Agent 可以在共浏览模式下带着买家走完结账，订单须由买家本人确认。Shopify 网页平台工程师 Yoav Weiss 写了这篇规模部署回顾。他同时担任 W3C Web Performance 工作组和 Web Incubator Community Group 的联合主席，也是 Chromium 的 Blink API owner。  
  
# 共浏览为什么需要页面注册工具  
  
Agent 和网站打交道，主要有三种方式。  
1. 服务端：Agent 直接用 HTTP 调用商家接口，MCP 服务器是典型例子。  
2. 嵌入：Agent 把商家体验嵌进自己的界面，例如 Embedded Checkout Protocol。  
3. 共浏览：Agent 和人在真实浏览器会话里、在真实站点上一起工作。可以是本机或云端浏览器，也可以先在后台做完大部分，需要人时再打断。  
  
Shopify 三种都支持，还特别看重共浏览，好让商家维持与用户的关系，并保住品牌。过去共浏览往往要先看截图、再分析 DOM 或无障碍树，再用脚本去点，又慢又贵，用户还得看着 Agent 摸索为人设计的界面。许多结账要求成交前拿到明确同意，这条路缺少结构化约定。WebMCP 让页面注册带描述和输入、输出 schema 的工具，Agent 直接发现并调用，拿到结构化结果，以及何时需要升级给用户。  
  
结账评测里，10 项任务分布在 2 个测试店铺上，每种方法各跑 6 次，合计 60 次尝试。WebMCP 平均每次 10.3 秒，浏览器自动化为 27.4 秒，快 2.7 倍；费用按 OpenAI 标价相对比较，WebMCP 为后者的 42%，便宜 58%；成功率 60/60 对 56/60。双方使用同一模型 GPT-6 Sol，以及相同提示和起始条件；计时不含页面准备，是否成功按最终结账状态核对。数据来自 Shopify 的 Gil Greenberg，时间为 2026 年 9 月。团队还认为，浏览网页不该只能靠最强模型；工具若有清晰 schema 并能进入训练，用更简单、甚至本地模型的机会也会更大。  
  
# 工具要和界面同步，形状比描述更管用  
  
最初把服务端 MCP 工具搬进浏览器，这条路走不通：Agent 改了购物车，店面界面不会更新，两边状态对不上，用户也就很难接手。后来调用改走 Standard Actions，由平台通知主题刷新界面。ChatGPT 桌面应用的内置浏览器已带上 WebMCP，Chrome 和 Edge 仍处于 Origin Trial；试用令牌登记在 [cdn.shopify.com](http://cdn.shopify.com)，再注入各店面。  
  
工具采用了 UCP（Universal Commerce Protocol）的 schema。这套 schema 已在服务端用过，覆盖查目录、建购物车和较复杂结账，两边切换时可沿用，也有机会进入模型训练。WebMCP 还不是 UCP 的正式传输方式，他们已提交提案。落地工具可搜索商品、管理购物车、查询店铺信息、进入订单页和结账。结账时 Agent 要看清当前内容、能够修改，再完成结账；完成结账被标成 consequentialHint，必须让买家参与决定。  
  
为持续改工具，CI 分成确定性测试和评估测试：后者把用户旅程写成 JSON，检查模型会不会用对的参数调用对的工具，跑在 Chrome 团队的 WebMCP evals 上，目前对着模型而非完整浏览器 Agent。一个反复出现的问题是，部分更简单的 Agent 会多次调用 add\_to\_cart「确认」商品已加入，结果加了不止一次。用 Shopify 的 Ilya Grigorik 所做开源扩展 AgentBoard 分析后发现，加入后若页面跳转，Agent 看不到成功返回，内存记录也会被清掉。他们随后把 add\_to\_cart 换成 UCP 的 create\_cart 和 update\_cart：Agent 必须提交完整的目标购物车状态，并拿到更新后的全部状态；若购物车在工具之外被改过，调用会被拒绝；再调一次也只是空操作。工具形状比反复改描述更管用。至少有些厂商还会把「告诉 Agent 该做什么」的提示当成提示注入。  
  
# 缺口与标准化  
  
测量仍难：自有工具可统计次数和耗时，商家自加的工具更难观测，也看不到任务是否完成、用户是否满意，因此提出了面向 Agent 的真实用户测量方案。要让人明确参与，目前只能靠描述、输出或 consequentialHint，还缺少浏览器可强制确保用户在场的办法。云端浏览器里的 Agent 可用 Web Bot Auth 签名，用户本机则没有安全处存放私钥。他们提到 MoLE，以及区分人类与 Agent 操作的提案。评估也还打不到带 harness 和安全检查的完整 Agent。页面跳转会拆掉已注册工具，慢网络上登记偏晚仍可能让 Agent 搞混，他们希望改登记到生命周期更长的 shared worker。  
  
W3C 正在起草 Agentic Web 工作组章程，Yoav Weiss 是拟议中的联合主席之一。草案覆盖 WebMCP、测量、身份、自动化，以及与这些缺口相对应的 Agent 威胁模型。若获批，工作组最早可能在 2027 年初开始工作。Shopify 商家无需额外操作，平台工具已对买家可用。若要自建工具，建议从用户旅程做成评估，并让工具的形状来引导 Agent。

![Tweet Image](https://pbs.twimg.com/media/HYgAMVbaEAAMWmK.jpg)

💬5🔄0❤️1👀691📊6
