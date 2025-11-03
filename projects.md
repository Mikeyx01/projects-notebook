---
layout: default
title: Projects
permalink: /projects/
---

# Projects
<div class="grid">
{% for p in site.projects %}
  <a class="card" href="{{ p.url }}"><strong>{{ p.title }}</strong></a>
{% endfor %}
</div>
