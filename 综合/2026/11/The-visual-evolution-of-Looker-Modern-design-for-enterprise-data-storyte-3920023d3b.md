---
title: "The visual evolution of Looker: Modern design for enterprise data storytelling"
source: "Google Cloud Blog"
category: "综合"
score: 62
published: "2026-11-18T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/business-intelligence/modern-data-visualizations-and-custom-charts-in-looker/"
tags: ["Looker", "数据可视化", "KPI图表"]
---

# The visual evolution of Looker: Modern design for enterprise data storytelling

Looker发布视觉层重大更新，新增KPI图、子弹图、仪表盘与紧凑数字等图表类型。

[阅读原文](https://cloud.google.com/blog/products/business-intelligence/modern-data-visualizations-and-custom-charts-in-looker/)

## 内容

Over the past year, we’ve focused on making [Looker](http://cloud.google.com/looker) easier to use for every business user. We started by redesigning the exploration experience with [drag-and-drop workspaces](https://cloud.google.com/blog/products/business-intelligence/looker-explore-ai-and-interface-updates), streamlined field pickers, and conversational analytics to make it easier to start from a blank canvas.

The next step is elevating how your data is seen and interpreted.

This November, we are rolling out a major update for Looker’s visual language that brings new native chart types and dashboard controls to your dashboards, Explores, and feeds into your generative [Data Apps](https://cloud.google.com/blog/products/business-intelligence/introducing-looker-data-apps). Everything runs on [Looker's governed semantic foundation and context from Knowledge Catalog](https://cloud.google.com/blog/products/business-intelligence/lookml-metadata-indexing-in-knowledge-catalog-is-now-ga). Here's what's new:

### **See the state of the business at a glance**

* **KPI visualizations:** Display core metrics with explicit period-over-period delta indicators, percentage trends, and directional status at a glance.

![1 - KPI Visualization in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_-_KPI_Visualization_in_Looker.max-1000x1000.png)

Displaying core business metrics and period-over-period trends with a KPI visualization.

* **Bullet charts and gauges:** Stack actual performance against targets, quotas, and qualitative threshold bands in space-efficient layouts.

![2 - Radial Gauge Chart in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_-_Radial_Gauge_Chart_in_Looker.max-1000x1000.png)

Tracking actual performance against targets with a Radial gauge chart.

* **Compact numbers:** Automatically render high-volume numbers into clean, human-readable formats ($2.4M instead of $2,400,000) that stay readable across any screen size.

### **Showcase the data behind the numbers**

* **Sankey diagrams:** Map multi-stage conversion funnels, user drop-offs, budget allocations, and material flows with native Sankey diagrams.

![3 - Native Sankey Diagram in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/3_-_Native_Sankey_Diagram_in_Looker.max-1000x1000.png)

Mapping multi-stage conversion flows with a native Sankey diagram.

* **Hierarchical tables:** Drill into multi-level, nested data trees (such as category rollups or departmental cost centers) within a single structured tabular view.

![4 - Hierarchical Table in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/4_-_Hierarchical_Table_in_Looker.max-1000x1000.png)

Drilling into multi-level nested data within a Hierarchical table.

* **Histograms:** Plot frequency distributions and spot data skew and outliers across numeric variables without writing table calculations.

![5 - Histogram Chart in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/5_-_Histogram_Chart_in_Looker.max-1000x1000.png)

Plotting frequency distributions and outliers across numeric variables with a Histogram.

* **Network charts:** Visualize interdependencies, entity relationships, and interconnected graph nodes to uncover clusters and bottlenecks.

![6 - Network Chart in Looker](https://storage.googleapis.com/gweb-cloudblog-publish/images/6_-_Network_Chart_in_Looker.max-1000x1000.png)

Visualizing entity relationships, clusters, and bottlenecks with a Network chart.

### **Modernized dashboards and in-context controls**

Keep stakeholders engaged with a boardroom-ready design and faster, more focused interactivity:

* **A modernized dashboard:** More modern typography, refined spacing, cleaner table padding, and upgraded palettes give every dashboard a contemporary, polished look right out of the box.
* **Filters on visualizations (Preview):** Apply and adjust filters directly on individual dashboard tiles, so viewers can isolate specific cuts of data without reloading the entire page.

![7 - Modernized Looker Dashboard with Tile-Level Filters](https://storage.googleapis.com/gweb-cloudblog-publish/original_images/7_-_Modernized_Looker_Dashboard_with_Tile-Level_Filters.gif)

Applying and adjusting chart-level filters directly on a modernized Looker dashboard tile.

### **Agent-assisted custom visualizations**

Several of the new charts in this release started as custom visualization plugins in the [Looker Marketplace](https://marketplace.looker.com/marketplace/directory?Type=visualizations). Because they are now supported natively in Looker, we are retiring the associated plugins from the Marketplace. Existing dashboards that use those Marketplace plugins will continue to work.

While Looker’s large native library covers most everyday analytics, every industry has specialized visualization requirements. A chipmaker may need to plot defect density across a silicon wafer map, a logistics team may want to overlay warehouse floor plans onto live shipping metrics, and a finance team might ask for a multi-step variance bridge that follows internal accounting rules. These cases come up often. Previously, building one of these custom charts against Looker's [Visualization API](https://github.com/looker-open-source/custom_visualizations_v2) meant either writing JavaScript yourself or waiting for a front-end developer to help. Looker's agentic BI changes that.

To support these domain-specific builds, we are launching a new custom visualization skill in the open-source [looker-skills repository](https://github.com/looker-open-source/looker-skills). This skill lets you use your AI coding agent of choice, such as Antigravity, Claude or Codex, to develop, test, iterate, and deploy your own custom visualizations. Describe the chart in natural language, and the agent writes the code against Looker's Visualization API. You can refine the design conversationally until the chart looks right, and then have the agent deploy it for you.

![8 - Custom Visualizations Generated with Looker Skill](https://storage.googleapis.com/gweb-cloudblog-publish/images/8_-_Custom_Visualizations_Generated_with_L.max-1000x1000.png)

Sunburst, KPI radar, and calendar heatmap charts generated with the Looker custom visualization skill.

Nobody on your team needs to know JavaScript. Still, if you prefer a specific JavaScript library, you can ask for D3, Vega-Lite, ECharts, Chart.js, or React, or have the agent draw the chart from scratch in SVG. Whatever approach you pick, the chart receives the underlying data from your LookML model and inherits native drill menus, cross-filtering, and dashboard controls alongside your standard tiles.

This same visual system and agent-driven workflow also powers [Looker Data Apps](https://cloud.google.com/blog/products/business-intelligence/introducing-looker-data-apps) ( in preview). When your use case grows beyond a single custom chart tile into a multi-step operational workflow, you can use your AI agent to assemble a full data app that shares Looker's modernized typography, palettes, and governed LookML metrics. Whether you’re adding a bespoke chart to an existing dashboard or building a standalone application, every view stays consistent and grounded in the same semantic model.

### **Getting started**

1. Explore the new native visualizations and modernized dashboard controls in your Looker environment today, or visit the [Looker documentation](https://cloud.google.com/looker/docs/creating-visualizations-and-graphs) to learn more.
2. Try the custom visualization skill in your own Looker project by visiting the open-source [looker-skills repository](https://github.com/looker-open-source/looker-skills) on GitHub.
