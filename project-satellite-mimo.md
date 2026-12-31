---
layout: none
permalink: /projects/satellite-mimo/
slug_id: "satellite-mimo"
title: "卫星飞过头顶时，天线怎样跟上它？"
project_name: "大规模MIMO卫星移动通信技术及试验系统研发"
category_name: "卫星通信"
fund: "省重大专项"
period: "2025–2027"
role: "骨干科研人员"
updated_on: "2026-12-31"
---
{% capture article %}
在高速列车上透过车窗看远处的灯，视线要一直跟着灯转。对地面终端来说，低轨卫星也在快速移动。天线既要跟上它，还要尽量少接收其他方向的干扰。

## 难在哪里？

假设一排天线收到同一颗卫星的信号，靠近卫星一侧的天线会先收到一点。卫星位置变了，先后顺序和时间差也随之改变。若仍按原来的时间差叠加，信号可能互相抵消。

## 从哪里入手？

电子波束成形通过调节各路信号的相位，让来自目标方向的波形尽量对齐。试验系统可以用已知方向的测试信号，比较目标方向与实际接收最强方向，也可以观察从一个波束切换到另一个波束时通信是否中断。



## 这项研究有什么用？

这些测试有助于判断车载、船载等移动终端在持续运动时能否保持连接，并帮助定位天线指向与信号处理环节的问题。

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
