---
layout: default
title: Log
permalink: /log/
---

# Log
<ul class="list">
{% assign entries = site.log | sort: "date" | reverse %}
{% for item in entries %}
<li class="card">
  <div class="muted">{{ item.date | date: "%b %d, %Y" }}</div>
  <a href="{{ item.url }}"><strong>{{ item.title }}</strong></a>
  {{ item.content }}
</li>
{% endfor %}
</ul>
