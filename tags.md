---
title: 标签
layout: default
permalink: /tags/
description: 按主题标签浏览赵达的个人博客文章：AI、Agent、编程工具、企业软件等。
---

<div class="page-head">
  <h1>标签</h1>
  <p class="sub">共 {{ site.tags.size }} 个主题 · <a href="/archive/">按年份归档</a></p>
</div>

{% assign tag_sizes = "" | split: "" %}
{% for tag in site.tags %}
  {% assign entry = tag[1].size | plus: 1000 | append: "|" | append: tag[0] %}
  {% assign tag_sizes = tag_sizes | push: entry %}
{% endfor %}
{% assign tag_sizes = tag_sizes | sort | reverse %}

<nav class="tag-index" aria-label="标签索引">
  {% for entry in tag_sizes %}
    {% assign parts = entry | split: "|" %}
    {% assign tag_name = parts[1] %}
    <a href="#{{ tag_name | cgi_escape }}">{{ tag_name }}<sup>{{ site.tags[tag_name].size }}</sup></a>
  {% endfor %}
</nav>

{% for entry in tag_sizes %}
  {% assign parts = entry | split: "|" %}
  {% assign tag_name = parts[1] %}
<section class="tag-section" id="{{ tag_name }}">
  <h2>{{ tag_name }}</h2>
  <p class="count">{{ site.tags[tag_name].size }} 篇</p>
  <ol class="archive-list">
    {% for post in site.tags[tag_name] %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%Y 年 %m 月 %d 日' }}</time>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endfor %}
  </ol>
</section>
{% endfor %}

{% include ad.html %}
