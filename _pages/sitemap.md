---
layout: archive
title: Sitemap
permalink: /sitemap/
author_profile: false
---

<ul>
  <li><a href="/">About Jason D. Ralston</a></li>
  {% for item in site.data.navigation.main %}
    <li><a href="{{ item.url }}">{{ item.title }}</a></li>
  {% endfor %}
</ul>

<h2>Research</h2>
<ul>
  {% for paper in site.publications reversed %}
    {% unless paper.status == "wip" %}
      <li><a href="{{ paper.url }}">{{ paper.title | escape }}</a></li>
    {% endunless %}
  {% endfor %}
</ul>

<h2>Teaching</h2>
<ul>
  {% for course in site.teaching reversed %}
    <li><a href="{{ course.url }}">{{ course.title | escape }}</a></li>
  {% endfor %}
</ul>
