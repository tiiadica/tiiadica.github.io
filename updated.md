---
layout: page
title: Updated
permalink: /categories/updated/
---

<p>This applies to articles that have been updated since publishing.</p>
<ul>
{% for post in site.categories.updated %}
  <li>
    <a href="{{ post.url }}">{{ post.title }}</a>
    <span class="post-date">{{ post.date | date: "%Y-%m-%d" }}</span>
  </li>
{% endfor %}
</ul>
