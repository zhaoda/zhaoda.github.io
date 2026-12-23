---
title: 文章归档
layout: default
permalink: /archive/
description: 赵达的个人博客全部文章归档，按年份整理：AI、AI Agent 与编程工具的每日实战分析。
---

<div class="section-head">
  <span class="section-ghost" aria-hidden="true">ARCHIVE</span>
  <h1 class="section-title">文章归档</h1>
  <a href="/tags/">按标签浏览 →</a>
</div>
<p class="post-meta" style="margin-bottom:2.5rem">共 {{ site.posts.size }} 篇 · 每日更新 · <a href="/feed.xml">RSS 订阅</a></p>

{% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in posts_by_year %}
<section class="archive-year" aria-labelledby="year-{{ year.name }}">
  <h2 id="year-{{ year.name }}">{{ year.name }}<span>{{ year.items.size }} 篇</span></h2>
  <ol class="archive-list">
    {% for post in year.items %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%m-%d' }}</time>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
  </ol>
</section>
{% endfor %}

{% include ad.html %}
