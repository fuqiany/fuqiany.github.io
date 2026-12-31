---
layout: none
permalink: /projects/BK20192002/
slug_id: "BK20192002"
title: "卫星高速移动，接收机如何认出原来的频率？"
project_name: "天地融合卫星移动通信技术基础"
category_name: "卫星通信"
fund: "江苏省前沿引领技术基础研究专项 · BK20192002"
period: ""
role: ""
updated_on: "2026-12-31"
---
{% capture article %}
救护车驶近时，警笛听起来更尖，远离时则变低。卫星和地面终端之间的相对运动，也会让接收机听到的无线电频率发生偏移，这就是多普勒效应。

## 难在哪里？

卫星经过上空时，沿视线方向的速度不断变化，频率偏移也随之变化。接收机即使在开始时找对了频率，过一会儿也可能需要重新调整。

## 从哪里入手？

一种思路是先依据运动信息估计频率变化，再用收到的参考信号检查还剩多少偏差。比较不同运动状态下的剩余误差，可以理解接收机需要多快更新一次估计。



## 这项研究有什么用？

掌握移动链路中的频率和时间变化规律，是研究卫星网络如何与地面移动通信系统协同工作的基础。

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
