---
title: 文章归档
layout: default
permalink: /archive/
description: 赵达的个人博客全部文章归档，按年份整理：AI、AI Agent 与编程工具的每日实战分析。
---

<div class="page-head">
  <h1>文章归档</h1>
  <p class="sub">共 {{ site.posts.size }} 篇 · 每日更新 · <a href="/tags/">按标签浏览</a> · <a href="/feed.xml">RSS 订阅</a></p>
</div>

{% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in posts_by_year %}
<section class="archive-year" aria-labelledby="year-{{ year.name }}">
  <h2 id="year-{{ year.name }}">{{ year.name }} 年</h2>
  <p class="count">{{ year.items.size }} 篇</p>
  <ol class="archive-list">
    {% for post in year.items %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%m 月 %d 日' }}</time>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
  </ol>
</section>
{% endfor %}

{% include ad.html %}
