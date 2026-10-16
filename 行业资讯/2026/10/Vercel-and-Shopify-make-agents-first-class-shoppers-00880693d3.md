---
title: "Vercel and Shopify make agents first-class shoppers"
source: "Vercel News"
category: "行业资讯"
score: 76
published: "2026-10-16T15:00:00+08:00"
link: "https://vercel.com/blog/vercel-and-shopify-make-agents-first-class-shoppers"
tags: ["Vercel Shop", "Universal Commerce Protocol", "Agent购物"]
---

# Vercel and Shopify make agents first-class shoppers

Vercel与Shopify推出面向Agent的开源店面模板Vercel Shop，支持UCP与MCP让Agent直接搜索商品并建购物车。

[阅读原文](https://vercel.com/blog/vercel-and-shopify-make-agents-first-class-shoppers)

## 内容

Agents already shop on the web, but they often use pages and tools originally built for people and search engines. Building a better shopping experience for agents means treating them as first-class shoppers, with product information they can read directly and tools designed for agents to shop.

Today, [Vercel Shop](https://vercel.shop), our open source [Next.js](https://nextjs.org) storefront template for [Shopify](https://www.shopify.com), is generally available. Teams can launch storefronts optimized for how people, search engines, and agents interact with them.

Vercel Shop is built on [Shopify’s Hydrogen SDK](https://shopify.dev/docs/api/hydrogen). The SDK gives teams access to the store’s product catalog, cart and order management, payments, and checkout to build custom storefronts. Earlier this year, [Vercel and Shopify announced plans to rebuild Hydrogen](https://vercel.com/blog/vercel-and-shopify-are-rebuilding-hydrogen) to work across JavaScript frameworks. Today, the rebuilt SDK is generally available.

## Give agents the information and tools they need

Vercel Shop makes product pages available as [machine-readable content](https://vercel.shop/docs/anatomy/aeo-geo), including price, availability, and options. The same product URL can serve a visual page to people or product information that agents can read without interpreting the page’s layout. The template also includes structured data embedded in pages and sitemaps to help search and answer engines discover and understand the products.

Shopify co-developed the [Universal Commerce Protocol](https://ucp.dev) (UCP), which gives agents a standard way to search a store’s catalog, read product details, check availability, build a cart, and get a checkout link. Vercel Shop makes these capabilities discoverable at the merchant’s own domain, so agents can use MCP to search products and build carts without navigating the site.

## Customize the experience for all customers

Vercel Shop brings the store’s product catalog, cart, and checkout together with a Next.js storefront, product information and shopping tools for agents, and a shopping assistant powered by [eve](https://vercel.com/eve). The storefront and assistant live in the same codebase, so teams can customize the store’s design and how the assistant helps shoppers.

[Skills included in the template](https://vercel.shop/docs/getting-started/extending-with-agents) guide coding agents through setup, customization, and template updates. Teams can create an experience where shoppers browse product pages or ask the assistant to find products and add them to their cart. Both share the same cart, so shoppers keep what they’ve added as they move between experiences.

## Storefronts built with Shopify and Vercel

Today, we launched our merch store at [vercel.store](https://vercel.store/) with limited-edition drops. It’s built on Vercel Shop. The store’s shopping agent helps shoppers find products, add them to their cart, and continue to checkout.

Shopify, Next.js, and Vercel already power storefronts for brands including AG1, Bombas, and PAIGE. When PAIGE [re-architected its ecommerce platform](https://vercel.com/customers/how-paige-grew-revenue-by-22-with-shopify-next-js-and-vercel), it saw a 22% increase in revenue and a 76% increase in conversion over Black Friday and Cyber Monday, with no downtime.

## Get started with Vercel Shop

Create a storefront:

Get started with [Vercel Shop](https://vercel.shop/). Check the [documentation](https://vercel.shop/docs) to connect your Shopify store and configure the storefront.

[Read more](https://vercel.com/blog/vercel-and-shopify-make-agents-first-class-shoppers)
