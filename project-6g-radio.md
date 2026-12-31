---
layout: none
permalink: /projects/6g-radio/
slug_id: "6g-radio"
title: "用更高的频率传数据，为什么还要重新设计硬件？"
project_name: "演进中的移动通信技术——6G高频无线系统与关键器件"
category_name: "高频无线"
fund: "国家实验室项目"
period: "2021–2023"
role: "参与"
updated_on: "2026-12-31"
---
{% capture article %}
下载一段视频，能同时使用的频带越宽，通常越有机会在短时间内传递更多数据。探索更高的无线频段，一个重要原因就是寻找更宽的可用频带。

## 难在哪里？

频率升高后，波长变短。相同长度的走线误差可能造成更大的相位偏差。放大器、连接线和天线的工作特性也随频率改变。某个器件在一个频点表现好，并不意味着它在整段频带内都表现好。

## 从哪里入手？

可以在一段频带中依次发送已知波形，检查接收到的波形被放大或削弱了多少、各路信号是否仍然同步，再考察这些差异是否影响数据解码。这把单个器件的指标和整套系统的表现联系起来。



## 这项研究有什么用？

这类研究帮助判断高速无线链路的瓶颈究竟来自可用频带、硬件失真还是信号处理，为后续系统设计提供依据。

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
