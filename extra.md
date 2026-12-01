---
title: Extra
permalink: /extra/
---

<div class="post-list">
  {%- for post in site.posts %}
  <div class="post-card">
    <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    <p class="post-card__date">{{ post.date | date: "%B %d, %Y" }}</p>
    <p class="post-card__excerpt">{{ post.excerpt | strip_html | truncate: 120 }}</p>
  </div>
  {%- endfor %}
</div>
