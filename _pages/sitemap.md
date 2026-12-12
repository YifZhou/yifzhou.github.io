---
layout: single
title: "Sitemap"
permalink: /sitemap/
author_profile: false
hide_page_title: true
share: false
comments: false
description: "Browse Yifan Zhou’s research, Deep Dive articles, people, news, teaching, publications, and CV."
---

{% include base_path %}

<div class="editorial-page">
  <header class="page-intro">
    <h1>Sitemap</h1>
  </header>
  <h2>Pages</h2>
  <ul>
    <li><a href="{{ base_path }}/">Home</a></li>
    {% for link in site.data.navigation.main %}
      <li><a href="{{ base_path }}{{ link.url }}">{{ link.title | escape }}</a></li>
    {% endfor %}
  </ul>
  <h2>Research themes</h2>
  <ul>
    {% for theme in site.research %}
      <li><a href="{{ base_path }}{{ theme.url }}">{{ theme.title | escape }}</a></li>
    {% endfor %}
  </ul>
  <h2>Deep Dive articles</h2>
  <ul>
    {% assign stories = site.deep_dives | sort: "paper_order" | reverse %}
    {% for story in stories %}
      <li><a href="{{ base_path }}{{ story.url }}">{{ story.title | escape }}</a></li>
    {% endfor %}
  </ul>
  <p><a href="{{ base_path }}/sitemap.xml">XML sitemap</a></p>
</div>
