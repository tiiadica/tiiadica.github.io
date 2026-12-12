---
layout: page
title: Recap
permalink: /categories/recap/
---

<p>Kansas City sports game/match recaps.</p>
<ul>
{% for post in site.categories.recaps %}
  <li>
    <a href="{{ post.url }}">{{ post.title }}</a>
    <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
  </li>
{% endfor %}
</ul>
