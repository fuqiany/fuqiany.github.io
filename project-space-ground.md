---
layout: none
permalink: /projects/space-ground/
slug_id: "space-ground"
title: "从城市驶向远海，通信网络怎样接力？"
project_name: "天地融合大规模无线移动通信"
category_name: "天地融合"
fund: "自立项目"
period: "2019–2020"
role: "参与"
updated_on: "2026-12-31"
---
{% capture article %}
在城市中，手机通常与附近基站通信。离开海岸后，地面基站逐渐难以覆盖，卫星链路就有机会填补空白。怎样让通信在两种网络之间顺畅接力？

## 难在哪里？

地面和卫星链路的传播距离、相对运动速度和覆盖范围不同。同一段数据沿两条链路发送，可能在不同时间到达。只比较眼前的信号强度，可能选中一条很快就会变差的链路。

## 从哪里入手？

可以沿一段移动路线比较三件事：各条链路能持续覆盖多久、数据往返需要多长时间、切换时会不会丢失数据。再结合业务需求判断何时保留原连接，何时切换。



## 这项研究有什么用？

把不同网络的覆盖优势结合起来，有望改善偏远地区和长途移动过程中的通信连续性。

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
