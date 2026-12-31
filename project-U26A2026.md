---
layout: none
permalink: /projects/U26A2026/
slug_id: "U26A2026"
title: "隔着地平线，多座城市能共用一个无线频道吗？"
project_name: "大规模 MIMO 天波超视距通信理论与技术研究"
category_name: "短波天波"
fund: "区域创新发展联合基金重点支持项目 · U26A2026"
period: "2027–2030"
role: "课题负责人"
updated_on: "2026-12-31"
---
{% capture article %}
在海上，船只驶出岸站的视线后，部分短波仍能经电离层折回地面。假设两艘船同时用同一频率发消息，岸站听到的会是两段信号的叠加。怎样才能把它们分开？

## 难在哪里？

同一艘船发出的电波可能沿几条路径到达，每条路径的方向、强弱和延迟都会变。两艘船即使相距很远，电波也可能从相近方向到达。地图上的距离并不能直接告诉我们信号是否容易分辨。

## 从哪里入手？

可以把每根天线收到的信号看成一次从不同位置进行的观察。比较各根天线记录的强弱和波形错位，就能描述一条链路的空间特征。研究要回答的是，这些特征能保持多久，哪些用户适合同时传输，以及何时需要重新测量。



## 这项研究有什么用？

如果能在条件合适时让多名用户共享频道，又在条件变差时及时调整，就有望更充分地利用远距离通信中有限的频谱。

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
<aside>项目计划于 2027 年启动。本页介绍拟研究的问题。</aside>
<article>{{ article | markdownify }}</article>
{% if papers != "" %}<section class="outputs"><h2>项目论文</h2>{{ papers | markdownify }}</section>{% endif %}
{% if patents != "" %}<section class="outputs"><h2>项目专利</h2>{{ patents | markdownify }}</section>{% endif %}
<footer><div><a href="/projects/">← 全部项目</a>　<a href="https://github.com/fuqiany/fuqiany.github.io/edit/main/{{ page.path }}">在线编辑 ↗</a><p>更新于 {{ page.updated_on }} · <button id="copy">复制链接</button></p><small>使用有仓库写入权限的 GitHub 账号编辑</small></div><div id="qr"></div></footer>
</main></body></html>
