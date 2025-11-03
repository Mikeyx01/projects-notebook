---
layout: default
title: Home
---

# Welcome
Short updates go in **Log**; keep **Projects** up to date.

## Latest updates
<ul class="list">
{% assign latest = site.log | sort: "date" | reverse | slice: 0, 5 %}
{% for item in latest %}
<li class="card">
  <div class="muted">{{ item.date | date: "%b %d, %Y" }}</div>
  <a href="{{ item.url }}"><strong>{{ item.title }}</strong></a>
  {{ item.content }}
</li>
{% endfor %}
</ul>

## Projects
<div class="grid">
{% for p in site.projects %}
  <a class="card" href="{{ p.url }}">
    <strong>{{ p.title }}</strong>
    {% if p.summary %}<p class="muted">{{ p.summary }}</p>{% endif %}
  </a>
{% endfor %}
</div>
