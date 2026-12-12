---
layout: page
title: Preview
permalink: /categories/preview/
---

<p>Kansas City sports game/match previews.</p>
<ul>
{% for post in site.categories.preview %}
  <li>
    <a href="{{ post.url }}">{{ post.title }}</a>
    <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
  </li>
{% endfor %}
</ul>
