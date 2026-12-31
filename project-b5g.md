---
layout: none
permalink: /projects/b5g/
slug_id: "b5g"
title: "体育场里上万人同时发视频，基站怎么分配资源？"
project_name: "B5G/6G移动通信系统与关键技术"
category_name: "移动通信"
fund: "自立项目"
period: "2021–2023"
role: "参与"
updated_on: "2026-12-31"
---
{% capture article %}
比赛结束的瞬间，很多观众同时上传视频。即使每部手机都能收到很强的信号，上传仍可能变慢，因为同一座基站能分配的时间和频率有限。

## 难在哪里？

要让更多人同时通信，基站可以利用天线阵列分辨来自不同位置的信号。但两个用户的电波有时会沿相近的路径到达，勉强让他们共用频道，反而会增加重传。

## 从哪里入手？

可以比较两种安排：让用户轮流发，或者让空间特征不同的用户同时发。比较时既看全场传了多少数据，也看最慢的用户等了多久。测量和计算本身占用的时间也要算进去。



## 这项研究有什么用？

这样的研究帮助设计面向拥挤场所的移动网络，在传输效率、等待时间和公平性之间作出更合适的取舍。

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
