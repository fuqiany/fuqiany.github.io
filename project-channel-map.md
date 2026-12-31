---
layout: none
permalink: /projects/channel-map/
slug_id: "channel-map"
title: "知道你在哪里，就能猜到哪里的信号好吗？"
project_name: "大维信道长时信息与位置映射关系的实测评估"
category_name: "无线测量"
fund: "东南大学–华为无线通信联合实验室"
period: "2023–2024"
role: "骨干参与"
updated_on: "2026-12-31"
---
{% capture article %}
在同一栋楼里，从窗边走到走廊，手机信号可能突然变弱。假如明天再走一遍，信号变化还会一样吗？这正是理解位置与无线环境关系的起点。

## 难在哪里？

墙体和街道通常保持不变，车辆与行人却在移动。前者影响电波长期从哪些方向传来，后者可能让瞬间的信号强度大幅波动。仅凭某一次的“信号格数”，很难看出长期规律。

## 从哪里入手？

项目开展了外场数据采集和分析。可以把同一地点的多次观测放在一起，观察信号通常集中在哪些方向，再与附近位置比较。检验位置能否用于预测时，还要留出未参与建立映射的测量点做对照。



## 这项研究有什么用？

如果同一地点的长期特征足够稳定，基站就有机会先搜索更可能有效的方向，再通过实时测量确认，从而减少不必要的尝试。

{% endcapture %}
{% comment %}
在上方编辑科普正文。新增小标题用两个井号加空格，图片用 ![说明](图片网址)，段落之间留空行。
下方两组中，每行一条已确认归属且允许公开的成果，格式为 - [标题](https://...) 。没有条目时该组自动隐藏。
{% endcomment %}
{% capture papers %}

{% endcapture %}
{% capture patents %}

{% endcapture %}
{% assign papers = papers | strip %}{% assign patents = patents | strip %}
<!doctype html>
<html lang="zh-CN"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>{{ page.title | escape }} · 杨付乾</title>
<link rel="stylesheet" href="/science.css"><script defer src="/science.js"></script></head>
<body><header><a class="logo" href="/">Fuqian Yang</a><nav><a href="/">个人主页</a><a href="/projects/">全部项目</a></nav></header>
<main data-id="{{ page.slug_id }}">
<div class="eyebrow">项目科普　/　{{ page.category_name | escape }}</div>
<h1>{{ page.title | escape }}</h1>
<section class="meta"><strong>{{ page.project_name | escape }}</strong><div>{{ page.fund | escape }}{% if page.period != "" %}　·　{{ page.period }}{% endif %}{% if page.role != "" %}　·　杨付乾（{{ page.role }}）{% endif %}</div></section>

<article>{{ article | markdownify }}</article>
{% if papers != "" %}<section class="outputs"><h2>项目论文</h2>{{ papers | markdownify }}</section>{% endif %}
{% if patents != "" %}<section class="outputs"><h2>项目专利</h2>{{ patents | markdownify }}</section>{% endif %}
<footer><div><a href="/projects/">← 全部项目</a>　<a href="https://github.com/fuqiany/fuqiany.github.io/edit/main/{{ page.path }}">在线编辑 ↗</a><p>更新于 {{ page.updated_on }} · <button id="copy">复制链接</button></p><small>使用有仓库写入权限的 GitHub 账号编辑</small></div><div id="qr"></div></footer>
</main></body></html>
